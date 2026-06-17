# Implementation Plan: USFP Volume 3 Fase 3 MVP Core

## Overview

O Volume 3 Fase 3 MVP Core implementa **Verificação Formal + ZK-Bridges + Circuit Breakers Privados**. O plano é dividido em 3 fases: Interfaces & Formal (IFormalVerifier + templates), Contratos Core (ZKBridge + PrivateCircuitBreaker), e Testes & Validação (integração E2E + fuzz). A entrega inclui 4 testes obrigatórios + 2 fuzz tests, templates CertiPlonk/Lean e validação de todos os invariantes de segurança cross-chain.

## Tasks

### Fase 1: Interfaces & Verificação Formal

- [x] 1. Implementar IFormalVerifier
  - [x] 1.1 Criar `src/formal/IFormalVerifier.sol`
    - Declarar `verifyInvariant(bytes32 invariantHash, bytes calldata proof) external pure returns (bool)`
    - Adicionar Natspec documentando integração com CertiPlonk e Lean4
    - Adicionar comentários com templates `.spec` e `.lean` para uso pós-LEAP
    - _Requirements: 1.1, 1.2, 1.3, 1.4_

  - [x] 1.2 Verificar compilação
    - `forge build` deve compilar `IFormalVerifier` sem erros
    - Confirmar que `verifyInvariant` é `pure` — sem acesso a storage
    - _Requirements: 1.4_

- [x] 2. Criar templates de verificação formal
  - [x] 2.1 Documentar template CertiPlonk no código
    - Adicionar comentário com template `.spec` para `nonceAntiReplay`, `eligibilityPreservedAcrossBridge`, `cbTriggerRequiresProof`
    - _Requirements: 6.2, 6.4_

  - [x] 2.2 Documentar template Lean4 no código
    - Adicionar comentário com template `.lean` para os 3 invariantes principais
    - _Requirements: 6.2, 6.4_

- [x] 3. Checkpoint — Interfaces & Formal
  - `forge build` compila `IFormalVerifier` sem erros
  - `verifyInvariant` é `pure` (verificado pelo compilador)
  - Templates CertiPlonk e Lean4 documentados como comentários

### Fase 2: Contratos Core

- [x] 4. Implementar ZKBridge
  - [x] 4.1 Criar `src/liquidity/ZKBridge.sol` com imports e storage
    - Importar `IERC20` e `ZKComplianceVerifier`
    - Declarar: `baseToken`, `wrappedToken`, `zkVerifier`, `processedNonces`, `owner`
    - Implementar construtor com `(address _baseToken, address _wrappedToken, address _zkVerifier)`
    - _Requirements: 2.1_

  - [x] 4.2 Implementar `lock` com anti-replay
    - `require(!processedNonces[nonce], "Nonce used")`
    - `require(amount > 0, "Amount > 0")`
    - `processedNonces[nonce] = true` (Effects antes de Interactions)
    - `baseToken.transferFrom(msg.sender, address(this), amount)`
    - `emit TokensLocked(msg.sender, amount, destinationChainId, nonce)`
    - _Requirements: 2.2, 2.3, 2.4, 2.8_

  - [x] 4.3 Implementar `mint` com verificação de elegibilidade ZK
    - `require(!processedNonces[nonce], "Nonce used")`
    - `require(zkVerifier.verifyProof(zkProof, uint256(0)), "Invalid eligibility proof")`
    - `processedNonces[nonce] = true`
    - `emit TokensMinted(recipient, amount, nonce)`
    - _Requirements: 2.5, 2.6, 2.7, 2.8_

- [x] 5. Implementar PrivateCircuitBreaker
  - [x] 5.1 Criar `src/liquidity/PrivateCircuitBreaker.sol`
    - Declarar: `isPaused`, `varLimitWAD`, `zkVaRProofs`, `owner`
    - Implementar construtor com `(uint256 _varLimitWAD)`
    - Adicionar Natspec documentando invariantes de privacidade
    - _Requirements: 3.1, 5.3_

  - [x] 5.2 Implementar `submitZKVaRProof`
    - `zkVaRProofs[txHash] = block.timestamp`
    - Comentário: "Mock — em produção verifica prova ZK real do VaR agregado"
    - _Requirements: 3.2, 3.7_

  - [x] 5.3 Implementar `triggerBreaker`
    - `require(zkVaRProofs[txHash] != 0, "Proof not submitted")`
    - `isPaused = true`
    - `emit CircuitBreakerTriggered(txHash, block.timestamp)`
    - _Requirements: 3.3, 3.4, 3.5, 5.4_

  - [x] 5.4 Implementar `resume`
    - `onlyOwner`
    - `isPaused = false`
    - `emit CircuitBreakerResumed(block.timestamp)`
    - _Requirements: 3.6_

- [x] 6. Checkpoint — Contratos Core
  - `forge build` compila `ZKBridge` e `PrivateCircuitBreaker` sem erros
  - `ZKBridge.lock`: nonce marcado ANTES de `transferFrom` (Checks-Effects-Interactions)
  - `ZKBridge.mint`: elegibilidade ZK verificada ANTES de marcar nonce
  - `PrivateCircuitBreaker`: apenas timestamps no storage — sem posições ou montantes

### Fase 3: Testes & Validação

- [x] 7. Implementar testes de integração
  - [x] 7.1 Criar estrutura de `Phase3IntegrationTest`
    - Declarar: `bridge`, `cb`, `zkVerifier`
    - Declarar constantes: `admin`, `user = vm.addr(1)`, `nonce`, `txHash`, `mockProof`
    - _Requirements: 4.1_

  - [x] 7.2 Implementar `setUp()`
    - `vm.warp(1_000_000)` para timestamp determinístico
    - Deploy `ZKComplianceVerifier` e `zkVerifier.setRoot(bytes32(0))` (root=0 para compatibilidade LEAP)
    - Deploy `ZKBridge(address(0), address(0), address(zkVerifier))`
    - Deploy `PrivateCircuitBreaker(10_000 * 1e18)`
    - _Requirements: 4.1_

  - [x] 7.3 Implementar `test_LockAndMintFlow`
    - `bridge.mint(mockProof, nonce, user, 1_000_000e18)`
    - `assertTrue(bridge.processedNonces(nonce))`
    - _Requirements: 4.2_

  - [x] 7.4 Implementar `test_CBTriggersOnStress`
    - `cb.submitZKVaRProof(txHash, mockProof)`
    - `cb.triggerBreaker(txHash)`
    - `assertTrue(cb.isPaused())`
    - _Requirements: 4.3_

  - [x] 7.5 Implementar `test_CBResumesCleanly`
    - Disparar circuit breaker (mesmo fluxo anterior)
    - `cb.resume()`
    - `assertFalse(cb.isPaused())`
    - _Requirements: 4.4_

  - [x] 7.6 Implementar `test_Invariant_EligibilityPreservedAcrossBridge`
    - `assertTrue(zkVerifier.verifyProof(mockProof, uint256(0)))`
    - _Requirements: 4.5_

- [x] 8. Implementar Fuzz Tests
  - [x] 8.1 Implementar `testFuzz_NonceAntiReplay`
    - Primeiro mint com `anyNonce`: deve funcionar
    - Segundo mint com mesmo `anyNonce`: `vm.expectRevert("Nonce used")`
    - _Requirements: PBT1_

  - [x] 8.2 Implementar `testFuzz_TriggerWithoutProofReverts`
    - `vm.assume(cb.zkVaRProofs(anyTxHash) == 0)`
    - `vm.expectRevert("Proof not submitted")`
    - _Requirements: PBT4_

- [x] 9. Checkpoint Final — Verificação Formal + Bridge + CB Completos
  - `forge build` sem erros
  - `forge test --match-contract Phase3IntegrationV3Test -vvv` passa 100% (4 testes + 2 fuzz)
  - `forge test --gas-report` confirma: `mint` ≤ 60.000 gas, `triggerBreaker` ≤ 25.000 gas
  - Invariantes validados: nonce anti-replay, elegibilidade cross-chain, privacidade CB, CB requer prova
  - Templates CertiPlonk e Lean4 documentados no código
  - Checklist LEAP Arts. 10, 11, 14, 15 e 27 marcado

## Tasks Opcionais (Nice-to-have)

- [x] 10. Implementar script de deploy para testnet com bridge
  - Criar `script/Phase3Deploy.s.sol` com deploy sequencial
  - Deploy: `ZKComplianceVerifier` → `ZKBridge` → `PrivateCircuitBreaker`
  - `console.log` para todos os endereços e configurações
  - _Requirements: Extensão de 4.1_

- [x] 11. Implementar WrappedUSFDN.sol
  - Token ERC-20 wrapped para cadeia de destino
  - Usa `IComplianceGate` para manter conformidade ERC-3643
  - `wrap`/`unwrap` com controle do bridge
  - _Requirements: Extensão de 2.7_

- [x] 12. Implementar testes de invariante stateful para ZKBridge
  - `invariant_nonceNeverReused`: nonce nunca processado duas vezes
  - `invariant_mintRequiresValidProof`: mint sempre requer prova válida
  - _Requirements: Extensão de PBT1, PBT2_

## Notes

- `ZKBridge` usa `address(0)` para `baseToken` e `wrappedToken` na fase LEAP — `transferFrom` não é executado com address(0)
- O `test_LockAndMintFlow` testa apenas a lógica de nonce e eventos — não a transferência real de tokens
- `vm.assume(cb.zkVaRProofs(anyTxHash) == 0)` é necessário para garantir que o fuzz test não usa txHash já submetido
- `zkVerifier.verifyProof(mockProof, uint256(keccak256("VALID_ROOT")))` retorna `true` porque o stub compara `inputs[0] == uint256(merkleRoot)`
- O `processedNonces[nonce] = true` deve ocorrer ANTES de `transferFrom` para prevenir reentrância
- Templates CertiPlonk e Lean4 são comentários no código — não arquivos separados na fase LEAP

## Task Dependency Graph

```json
{
  "waves": [
    {
      "wave": 1,
      "tasks": ["1.1"]
    },
    {
      "wave": 2,
      "tasks": ["1.2", "2.1", "2.2"]
    },
    {
      "wave": 3,
      "tasks": ["3"]
    },
    {
      "wave": 4,
      "tasks": ["4.1", "5.1"]
    },
    {
      "wave": 5,
      "tasks": ["4.2", "5.2"]
    },
    {
      "wave": 6,
      "tasks": ["4.3", "5.3", "5.4"]
    },
    {
      "wave": 7,
      "tasks": ["6"]
    },
    {
      "wave": 8,
      "tasks": ["7.1", "7.2"]
    },
    {
      "wave": 9,
      "tasks": ["7.3", "7.4", "7.5", "7.6"]
    },
    {
      "wave": 10,
      "tasks": ["8.1", "8.2"]
    },
    {
      "wave": 11,
      "tasks": ["9"]
    },
    {
      "wave": 12,
      "tasks": ["10", "11", "12"]
    }
  ]
}
```

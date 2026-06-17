# Implementation Plan: USFP Volume 3 Fase 2 MVP Core

## Overview

O Volume 3 Fase 2 MVP Core implementa a **camada de sigilo institucional** com quatro contratos: `IZKPrivacyVerifier`, `ZKRLAMM`, `ViewKeysModule` e `PRMLite`. O plano é dividido em 3 fases: Interfaces & Stubs (IZKPrivacyVerifier + PrivacyVerifierStub), Contratos Core (ZKRLAMM + ViewKeysModule + PRMLite), e Testes & Validação (integração + fuzz). A entrega inclui 5 testes obrigatórios + 2 fuzz tests e validação de todos os invariantes de privacidade.

## Tasks

### Fase 1: Interfaces & Stubs

- [x] 1. Implementar IZKPrivacyVerifier
  - [x] 1.1 Criar `src/liquidity/IZKPrivacyVerifier.sol`
    - Declarar `verifyRangeProof(bytes calldata proof, bytes32 commitment) external view returns (bool)`
    - Declarar `verifyBlindTransfer(bytes calldata proof, bytes32 senderCommit, bytes32 recipientCommit) external view returns (bool)`
    - Adicionar Natspec `@notice` documentando compatibilidade com Pedersen commitments e range proofs reais
    - _Requirements: 1.1, 1.2_

  - [x] 1.2 Verificar compilação da interface
    - `forge build` deve compilar `IZKPrivacyVerifier` sem erros
    - Confirmar que a interface não tem implementação
    - _Requirements: 1.4_

- [x] 2. Implementar PrivacyVerifierStub (para testes)
  - [x] 2.1 Criar stub em `test/integration/Phase2Integration.t.sol`
    - Implementar `IZKPrivacyVerifier` com `bytes32 public validCommit`
    - `verifyRangeProof`: retornar `commitment == validCommit`
    - `verifyBlindTransfer`: retornar `senderCommit == validCommit`
    - _Requirements: 6.1, 6.2, 6.3_

- [x] 3. Checkpoint — Interfaces & Stubs
  - `forge build` compila `IZKPrivacyVerifier` sem erros
  - Stub implementa interface corretamente (verificado pelo compilador)
  - Lógica determinística: `validCommit → true`, qualquer outro → `false`

### Fase 2: Contratos Core

- [x] 4. Implementar ZKRLAMM
  - [x] 4.1 Criar `src/liquidity/ZKRLAMM.sol` com imports e storage
    - Importar `IZKPrivacyVerifier` e `IComplianceGate`
    - Declarar: `privacyVerifier`, `complianceGate`, `reserveA`, `reserveB`, `feeBps = 30`, `owner`
    - Implementar construtor com `(address _privacyVerifier, address _complianceGate, uint256 _reserveA, uint256 _reserveB, address _owner)`
    - _Requirements: 2.1_

  - [x] 4.2 Implementar `swap` — Checks (compliance + range proof)
    - `require(complianceGate.isEligible(eligibleSigner), "Signer ineligible")`
    - `require(privacyVerifier.verifyRangeProof(rangeProof, senderCommit), "Invalid range proof")`
    - _Requirements: 2.2, 2.3, 2.4_

  - [x] 4.3 Implementar `swap` — CPMM math + slippage
    - `amountIn = 10_000 * 1e18` (mock para fase LEAP)
    - Calcular `fee`, `amountInAfterFee`, `newReserveA`, `newReserveB`, `amountOut`
    - `require(amountOut >= minAmountOut, "Slippage exceeded 1%")`
    - `require(amountOut < reserveB, "Insufficient liquidity")`
    - _Requirements: 2.6_

  - [x] 4.4 Implementar `swap` — Effects + evento privado
    - Atualizar `reserveA` e `reserveB` após todas as verificações
    - `emit Swap(senderCommit, recipientCommit, amountOut, fee)` — apenas `bytes32`
    - _Requirements: 2.5, 2.8_

  - [x] 4.5 Implementar `updateVerifier`
    - `function updateVerifier(address _newVerifier) external onlyOwner`
    - Atualizar `privacyVerifier = IZKPrivacyVerifier(_newVerifier)`
    - _Requirements: 2.7_

- [x] 5. Implementar ViewKeysModule
  - [x] 5.1 Criar `src/liquidity/ViewKeysModule.sol`
    - Declarar `mapping(uint8 => bytes32) public tierKeys` e `mapping(bytes32 => bool) public isKeyActive`
    - Implementar construtor com `owner = msg.sender`
    - _Requirements: 3.7_

  - [x] 5.2 Implementar `registerTierKey`
    - `require(tier == 1 || tier == 2, "Invalid tier")`
    - `tierKeys[tier] = keyHash; isKeyActive[keyHash] = true`
    - _Requirements: 3.1, 3.2_

  - [x] 5.3 Implementar `accessAggregatedData` e `requestJudicialDecryption`
    - `accessAggregatedData`: `require(keyHash == tierKeys[1], "Tier 1 key required"); return true`
    - `requestJudicialDecryption`: `require(keyHash == tierKeys[2], "Tier 2 judicial key required"); return txHash != bytes32(0)`
    - _Requirements: 3.3, 3.4, 3.5, 3.6_

- [x] 6. Implementar PRMLite
  - [x] 6.1 Criar `src/regtech/PRMLite.sol`
    - Declarar struct `Log` com `txHash`, `timestamp`, `eligible`, `volume`
    - Declarar `Log[] public complianceLogs` e `uint256 public aggregatedVolume`
    - _Requirements: 4.2_

  - [x] 6.2 Implementar `logTransaction`
    - `onlyOwner`
    - `complianceLogs.push(Log(_txHash, block.timestamp, _eligible, _volume))`
    - `aggregatedVolume += _volume`
    - _Requirements: 4.1, 4.4, 4.6_

  - [x] 6.3 Implementar `getMetrics`
    - `return (complianceLogs.length, aggregatedVolume)`
    - Confirmar que não expõe dados individuais — apenas agregados
    - _Requirements: 4.3, 4.5_

- [x] 7. Checkpoint — Contratos Core
  - `forge build` compila todos os 4 contratos sem erros
  - `ZKRLAMM` usa `IZKPrivacyVerifier` — nunca tipo concreto
  - Ordem de verificações em `swap`: compliance → range proof → cálculo → slippage → state
  - `ViewKeysModule` armazena apenas hashes — nunca chaves em texto claro
  - `PRMLite` é append-only — sem update/delete

### Fase 3: Testes & Validação

- [x] 8. Implementar testes de integração
  - [x] 8.1 Criar estrutura de `Phase2IntegrationTest`
    - Declarar variáveis: `amm`, `viewKeys`, `prm`, `compliance`, `privacyStub`
    - Declarar constantes: `eligible = vm.addr(1)`, `validCommit`, `invalidCommit`, `mockProof`
    - _Requirements: 5.1_

  - [x] 8.2 Implementar `setUp()`
    - `vm.warp(1_000_000)` para timestamp determinístico
    - Deploy `ComplianceGateMock` e `compliance.setEligible(eligible, true)`
    - Deploy `PrivacyVerifierStub(validCommit)`
    - Deploy `ZKRLAMM(privacyStub, compliance, RESERVE, RESERVE)`
    - Deploy `ViewKeysModule` e registrar Tier 1 e Tier 2 keys
    - Deploy `PRMLite`
    - _Requirements: 5.1_

  - [x] 8.3 Implementar testes de View Keys
    - `test_Tier1AccessSuccess`: `assertTrue(viewKeys.accessAggregatedData(tier1Key))`
    - `test_Tier2JudicialDecryption`: `assertTrue(viewKeys.requestJudicialDecryption(tier2Key, txHash))`
    - _Requirements: 5.2, 5.3_

  - [x] 8.4 Implementar testes de ZKRLAMM
    - `test_RevertInvalidProof`: `vm.expectRevert("Invalid range proof")` com `invalidCommit`
    - `test_SlippageProtection`: `vm.expectRevert("Slippage exceeded 1%")` com `minAmountOut = 999_999e18`
    - _Requirements: 5.4, 5.5_

  - [x] 8.5 Implementar `test_Invariant_PrivacyPreserved`
    - `prm.logTransaction(...)` duas vezes
    - `assertEq(count, 2)` e `assertEq(vol, soma_esperada)`
    - _Requirements: 5.6_

- [x] 9. Implementar Fuzz Tests
  - [x] 9.1 Implementar `testFuzz_Tier1RevertForWrongKey`
    - `vm.assume(wrongKey != keccak256("TIER1_REGULATOR"))`
    - `vm.expectRevert("Tier 1 key required")`
    - _Requirements: PBT3_

  - [x] 9.2 Implementar `testFuzz_PRMLiteAggregation`
    - `bound(vol1, 0, 1e30)` e `bound(vol2, 0, 1e30 - vol1)`
    - Verificar `count == 2` e `total == vol1 + vol2`
    - _Requirements: PBT4_

- [x] 10. Checkpoint Final — Sigilo Institucional Completo
  - `forge build` sem erros
  - `forge test --match-contract Phase2IntegrationTest -vvv` passa 100% (5 testes + 2 fuzz)
  - `forge test --gas-report` confirma: `swap` ≤ 120.000 gas, `accessAggregatedData` ≤ 3.000 gas
  - Invariantes validados: privacidade de eventos, compliance pré-swap, range proof pré-state, hierarquia de view keys, PRMLite apenas agregados
  - Checklist LEAP Arts. 10, 11, 14 e 27 marcado

## Tasks Opcionais (Nice-to-have)

- [x] 11. Implementar PedersenVerifierStub com lógica mais realista
  - [x] 11.1 Criar `src/liquidity/PedersenVerifierStub.sol` com hash-based commitments
    - Função `commit(value, blinding) → bytes32` simulando Pedersen.Commit
    - Mapping de commitment → (value, blinding) para verificação
    - _Requirements: Extensão de 6.1_
  - [x] 11.2 Implementar `verifyRangeProof` com validação de range real
    - Verifica se value ∈ [0, MAX_RANGE_VALUE] (1M USFDN)
    - Aceita proof como placeholder (compatível com interface)
    - _Requirements: Extensão de 6.1_
  - [x] 11.3 Implementar `verifyBlindTransfer` com conservação de saldo simulada
    - senderCommit == recipientCommit simula propriedade algébrica Pedersen
    - Documentada rota de migração para verificador BN254 real
    - _Requirements: Extensão de 6.1_

- [x] 12. Implementar API read-only para PRMLite (off-chain)
  - [x] 12.1 Criar `backend/src/services/prmlite-reader.ts`
    - Script TypeScript usando ethers.js para ler `getMetrics()` via JSON-RPC
    - Lê `PRMLITE_ADDRESS` e `ETHEREUM_RPC_URL` do `.env`
    - _Requirements: Extensão de 4.3_
  - [x] 12.2 Exportar métricas em JSON para reports/
    - Gera `reports/prmlite-metrics.json` com count, volume, chainId, timestamp
    - Formato compatível com Prometheus/Grafana
    - _Requirements: Extensão de 4.3_

- [x] 13. Implementar testes de invariante stateful para ZKRLAMM
  - [x] 13.1 Criar `test/invariant/ZKRLAMMInvariants.t.sol` com handler pattern
    - Handler: `swapWithEligible`, `swapWithInvalidProof`, `withdrawAllLiquidity`
    - Target do Foundry configurado via `targetContract(address(handler))`
    - _Requirements: Extensão de PBT2_
  - [x] 13.2 Implementar `invariant_reservesNeverZero`
    - `assertGt(reserveA, 0)` e `assertGt(reserveB, 0)`
    - Garante que CPMM nunca zera as reservas
    - _Requirements: Extensão de PBT2_
  - [x] 13.3 Implementar `invariant_productConstantUpperBound`
    - `kCurrent >= kInitial` — constante de produto nunca diminui abaixo do inicial (fees aumentam k)
    - _Requirements: Extensão de PBT2_

## Notes

- `PrivacyVerifierStub` deve estar no arquivo de teste — nunca em `src/`
- O `amountIn = 10_000 * 1e18` é mock para fase LEAP — em produção derivado do commitment via prover off-chain
- `vm.assume(wrongKey != keccak256("TIER1_REGULATOR"))` é obrigatório no fuzz test para evitar falsos positivos
- `bound(vol2, 0, 1e30 - vol1)` previne overflow na soma dos volumes
- O evento `Swap` usa `bytes32 indexed` para remetente/destinatário — nunca `address`
- `PRMLite.complianceLogs` é público mas requer índice explícito — `getMetrics()` é a interface pública de agregados
- `updateVerifier` permite migração do stub para o verificador Pedersen real sem redeploy do `ZKRLAMM`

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
      "tasks": ["1.2", "2.1"]
    },
    {
      "wave": 3,
      "tasks": ["3"]
    },
    {
      "wave": 4,
      "tasks": ["4.1", "5.1", "6.1"]
    },
    {
      "wave": 5,
      "tasks": ["4.2", "5.2", "6.2"]
    },
    {
      "wave": 6,
      "tasks": ["4.3", "5.3", "6.3"]
    },
    {
      "wave": 7,
      "tasks": ["4.4", "4.5"]
    },
    {
      "wave": 8,
      "tasks": ["7"]
    },
    {
      "wave": 9,
      "tasks": ["8.1", "8.2"]
    },
    {
      "wave": 10,
      "tasks": ["8.3", "8.4", "8.5"]
    },
    {
      "wave": 11,
      "tasks": ["9.1", "9.2"]
    },
    {
      "wave": 12,
      "tasks": ["10"]
    },
    {
      "wave": 13,
      "tasks": ["11.1", "12.1", "13.1"]
    },
    {
      "wave": 14,
      "tasks": ["11.2", "11.3", "12.2", "13.2", "13.3"]
    }
  ]
}
```

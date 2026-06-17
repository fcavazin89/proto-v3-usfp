# Requirements Document - USFP Volume 3 Fase 1 MVP Core

## Introduction

O Volume 3 da Fase 1 MVP Core do USFP implementa o **ZK-Compliance Core** — a substituição de whitelists centralizadas por verificação criptográfica de elegibilidade via provas zero-knowledge. Esta fase estabelece a base de identidade descentralizada do ciclo LEAP de 120 dias (Dias 1–30), integrando circuitos `Circom`/`Halo2` com Foundry para validação on-chain via `snarkjs` + `fflonk`/`groth16`.

O design garante que nenhum dado pessoal (PII) é exposto on-chain — apenas hashes de credenciais e provas de inclusão em árvore Merkle de identidades verificadas. O `ZKComplianceVerifier` é um stub intercambiável com o verificador real exportado pelo `snarkjs`, sem alterar contratos dependentes.

### Objetivos da Fase 1 — Volume 3

**Objetivos de Engenharia:**
- Implementar circuito base de elegibilidade `eligibility.circom` com prova de inclusão em árvore Merkle (profundidade 16)
- Implementar `ZKComplianceVerifier.sol` como stub substituível por verificador `groth16`/`fflonk` real
- Definir e validar invariantes de privacidade: `zeroPIIOnChain`, `proofVerificationGas ≤ 3.500`, `reversão100%SemProva`
- Entregar suite de testes com 4 casos cobrindo sucesso, reversão, gas e invariante de privacidade

**Objetivos Técnicos:**
- Circuito compilado com otimização `-O2` via `circom --O2`
- Prova ZK gerada e verificada on-chain com sucesso
- Gas de verificação ≤ 3.500 (limite LEAP)
- Ambiente: Anvil local + prover off-chain simulado para iteração rápida

### Restrições Técnicas

- Solidity ^0.8.20 com checked arithmetic nativo
- Foundry como toolchain principal (`forge`, `cast`, `anvil`)
- `circom 2.1.0` para compilação de circuitos
- `snarkjs` para geração de provas e exportação de verificadores Solidity
- `ffi = true` no `foundry.toml` para integração com prover off-chain
- Gas de verificação ≤ 3.500 — limite crítico LEAP
- Zero PII on-chain — apenas hashes e raízes Merkle

---

## Glossary

- **ZK-SNARK**: Zero-Knowledge Succinct Non-Interactive Argument of Knowledge — prova criptográfica sem revelar dados
- **Circom**: Linguagem de descrição de circuitos aritméticos para ZK-SNARKs
- **Halo2**: Sistema de provas ZK recursivo sem trusted setup (alternativa ao Groth16)
- **Groth16**: Sistema de provas ZK com trusted setup — menor prova, verificação mais barata
- **fflonk**: Variante do PLONK com verificação mais eficiente em gás
- **snarkjs**: Biblioteca JavaScript para geração de provas e exportação de verificadores Solidity
- **Merkle Tree**: Estrutura de dados com hash raiz que permite provas de inclusão eficientes
- **Merkle Proof**: Prova criptográfica de que um elemento pertence a uma árvore Merkle
- **Poseidon Hash**: Função hash ZK-friendly otimizada para circuitos aritméticos
- **PII**: Personally Identifiable Information — dados pessoais identificáveis
- **zeroPIIOnChain**: Invariante que garante que nenhum dado pessoal é armazenado on-chain
- **identitySecret**: Segredo do usuário que gera o hash de identidade no circuito
- **merkleRoot**: Raiz da árvore Merkle de identidades verificadas — único dado público on-chain
- **publicInputs**: Entradas públicas da prova ZK (apenas a raiz Merkle)
- **W3C VC**: Verifiable Credentials — padrão W3C para credenciais verificáveis (mockado neste ciclo)
- **GKR**: Goldwasser-Kalai-Rothblum — protocolo de prova interativo eficiente
- **ffi**: Foreign Function Interface — permite chamar binários externos no Foundry
- **stub**: Implementação placeholder que simula o comportamento do componente real

---

## Requirements

### Requirement 1: Circuito de Elegibilidade Circom

**User Story:** Como o sistema de compliance ZK, quero um circuito `eligibility.circom` que prove inclusão de identidade em árvore Merkle sem revelar o segredo, para que a elegibilidade seja verificável on-chain sem expor PII.

#### Acceptance Criteria

1. WHEN `eligibility.circom` é compilado com `circom --O2`, THE compiler SHALL gerar `eligibility.r1cs`, `eligibility.wasm` e `eligibility.sym` sem erros
2. THE circuito SHALL ter template `EligibilityCheck(depth)` com sinais: `input root`, `input pathElements[depth]`, `input pathIndices[depth]`, `input identitySecret`, `output isValid`
3. WHEN `identitySecret` é fornecido, THE circuito SHALL calcular `leafIdentityHash = poseidon(identitySecret)` e verificar inclusão via `MerkleProofChecker`
4. WHEN o hash da identidade pertence à raiz Merkle, THE circuito SHALL produzir `isValid = 1`
5. WHEN o hash da identidade NÃO pertence à raiz Merkle, THE circuito SHALL produzir `isValid = 0`
6. THE `component main` SHALL ser `EligibilityCheck(16)` — profundidade 16 suporta até 65.536 identidades
7. THE circuito SHALL usar `circomlib/circuits/merkleproof.circom` para a lógica de prova Merkle

### Requirement 2: ZKComplianceVerifier.sol — Stub Intercambiável

**User Story:** Como um arquiteto de contratos, quero um `ZKComplianceVerifier` stub que simula verificação ZK com a mesma interface do verificador real, para que os contratos dependentes não precisem ser alterados na migração para o verificador `groth16`/`fflonk` real.

#### Acceptance Criteria

1. WHEN `ZKComplianceVerifier` é deployado, THE contract SHALL implementar `IZKCompliance` com funções: `verifyProof(bytes calldata proof, uint256[1] calldata publicInputs) external view returns (bool)` e `setRoot(bytes32 _merkleRoot) external`
2. WHEN `setRoot(bytes32 _root)` é chamado pelo owner, THE function SHALL atualizar `merkleRoot` e ser a única forma de modificar a raiz
3. WHEN `verifyProof(proof, inputs)` é chamado, THE stub SHALL retornar `true` se `inputs[0] == uint256(merkleRoot)` — simulando prova válida
4. WHEN `isEligible(bytes calldata proof, bytes32 root)` é chamado, THE function SHALL chamar `verifyProof` internamente e retornar o resultado
5. THE `IZKCompliance` interface SHALL ser a única dependência de contratos externos — nunca o tipo concreto `ZKComplianceVerifier`
6. THE stub SHALL ter comentário Natspec: `@dev Substituível pelo verificador fflonk/groth16 gerado pelo snarkjs sem alterar contratos dependentes`
7. WHEN não-owner chama `setRoot`, THE function SHALL reverter com `"Unauthorized"`

### Requirement 3: Invariantes de Privacidade

**User Story:** Como um auditor de privacidade, quero invariantes formalmente documentados e testados, para que a garantia de zero PII on-chain seja verificável e auditável.

#### Acceptance Criteria

1. THE invariante `zeroPIIOnChain` SHALL garantir que apenas `merkleRoot` (hash público) é armazenado on-chain — nenhum dado pessoal, nome, CPF ou endereço
2. THE invariante `proofVerificationGas ≤ 3.500` SHALL garantir que `verifyProof` consome ≤ 3.500 gas em qualquer chamada válida
3. THE invariante `reversão100%SemProva` SHALL garantir que `isEligible` retorna `false` (ou reverte) para qualquer prova/root inválidos
4. EACH invariante SHALL ter comentário Natspec documentando a propriedade formal
5. THE invariantes SHALL ser verificados por testes dedicados na suite `ZKComplianceTest.t.sol`

### Requirement 4: Suite de Testes ZK

**User Story:** Como um engenheiro de qualidade, quero uma suite de testes cobrindo todos os caminhos críticos do `ZKComplianceVerifier`, para que os invariantes de privacidade sejam validados automaticamente.

#### Acceptance Criteria

1. `test_ProofVerificationSuccess`: WHEN `isEligible(mockProof, root)` é chamado com root correto, THE test SHALL `assertTrue` o resultado
2. `test_RevertWithoutProof`: WHEN `isEligible(mockProof, wrongRoot)` é chamado com root incorreto, THE test SHALL `assertFalse` o resultado — invariante `reversão100%SemProva`
3. `test_GasVerificationLimit`: WHEN `isEligible` é chamado, THE test SHALL medir gas e `assertLt(gasUsed, 3500)` — invariante `proofVerificationGas ≤ 3.500`
4. `test_Invariant_ZeroPIIOnChain`: THE test SHALL verificar que apenas `merkleRoot` (hash público) está no storage — nenhum PII
5. WHEN `forge test --match-contract ZKComplianceTest` é executado, THE suite SHALL passar 100%
6. WHEN `forge test --gas-report` é executado, THE report SHALL confirmar gas de `isEligible` ≤ 3.500

### Requirement 5: Configuração Foundry para ZK

**User Story:** Como um desenvolvedor, quero um `foundry.toml` configurado para integração ZK, para que `forge build`, `forge test` e `ffi` funcionem corretamente.

#### Acceptance Criteria

1. THE `foundry.toml` SHALL ter `ffi = true` para permitir chamadas a binários externos (prover off-chain)
2. THE `foundry.toml` SHALL ter `optimizer_runs = 2000` para otimização máxima do verificador
3. THE `foundry.toml` SHALL ter `gas_reports = ["ZKComplianceVerifier"]` para relatório de gás focado
4. THE `foundry.toml` SHALL ter `[fuzz] runs = 256` para testes de fuzzing
5. WHEN `forge build` é executado, THE build SHALL compilar sem erros

### Requirement 6: Pipeline CI/CD para ZK

**User Story:** Como um engenheiro de DevOps, quero um pipeline CI/CD que valide circuitos e contratos automaticamente, para que cada push seja verificado.

#### Acceptance Criteria

1. THE `.github/workflows/ci.yml` SHALL ter jobs: `lint` (forge fmt), `build` (forge build), `test-zk` (forge test --match-contract ZKComplianceTest)
2. WHEN `forge test --match-contract ZKComplianceTest --gas-report` é executado no CI, THE job SHALL falhar se gas de verificação > 3.500
3. THE CI SHALL usar `actions/cache` para dependências Foundry
4. THE CI SHALL executar em `ubuntu-latest` com `foundry-rs/foundry-toolchain@v1`

### Requirement 7: Script de Deploy ZK Local

**User Story:** Como um desenvolvedor, quero um script de deploy do `ZKComplianceVerifier` em Anvil local, para que eu possa validar a integração ZK em <5 minutos.

#### Acceptance Criteria

1. WHEN `forge script script/DeployZK.s.sol --broadcast --rpc-url http://localhost:8545` é executado, THE script SHALL deployar `ZKComplianceVerifier` e chamar `setRoot` com uma raiz de teste
2. THE script SHALL exibir endereço do contrato e raiz configurada via `console.log`
3. WHEN `cast call <ADDRESS> "isEligible(bytes,bytes32)" 0xDEADBEEF <ROOT>` é executado, THE call SHALL retornar `true` para a raiz correta

---

## Property-Based Testing Acceptance Criteria

### PBT1: Invariante zeroPIIOnChain

**Property:** Nenhum dado pessoal deve ser armazenado ou emitido on-chain — apenas hashes e raízes Merkle.

**Formal Definition:**
```
FOR ALL operations on ZKComplianceVerifier:
  storage(contract) contains only {merkleRoot: bytes32, owner: address}
  AND no events emit PII fields
```

**Rationale:** Garante conformidade com LGPD e o princípio fundamental de privacidade ZK.

**Test Strategy:** Inspeção de storage slots + verificação de eventos emitidos.

---

### PBT2: Invariante proofVerificationGas ≤ 3.500

**Property:** Para qualquer chamada a `verifyProof` ou `isEligible`, o consumo de gás deve ser ≤ 3.500.

**Formal Definition:**
```
FOR ALL (proof, root) inputs:
  gasUsed(isEligible(proof, root)) <= 3500
```

**Rationale:** Garante viabilidade econômica da verificação ZK on-chain. Limite crítico LEAP.

**Test Strategy:** Medição de `gasleft()` antes e depois da chamada em múltiplos cenários.

---

### PBT3: Invariante reversão100%SemProva

**Property:** Para qualquer root incorreto, `isEligible` deve retornar `false`.

**Formal Definition:**
```
FOR ALL (proof, wrongRoot) where wrongRoot != merkleRoot:
  isEligible(proof, wrongRoot) == false
```

**Rationale:** Garante que não há bypass da verificação ZK. Detecta bugs de comparação.

**Test Strategy:** Fuzz test com roots aleatórios diferentes do root configurado.

---

### PBT4: Idempotência de setRoot

**Property:** Chamar `setRoot(root)` múltiplas vezes com o mesmo valor deve ter o mesmo efeito que chamar uma única vez.

**Formal Definition:**
```
FOR ALL root:
  setRoot(root); setRoot(root) ≡ setRoot(root)
  merkleRoot == root após qualquer número de chamadas
```

**Rationale:** Garante que operações de atualização de raiz são idempotentes.

**Test Strategy:** Fuzz test chamando `setRoot` múltiplas vezes e verificando estado final.

---

## Non-Functional Requirements

### Performance

- **Gas `verifyProof`**: ≤ 3.500 gas (limite crítico LEAP)
- **Gas `setRoot`**: ≤ 30.000 gas (SSTORE único)
- **Tempo de compilação do circuito**: `circom --O2` em <60 segundos
- **Tempo de geração de prova**: prover off-chain simulado em <5 segundos
- **Tempo de testes**: `forge test --match-contract ZKComplianceTest` em <10 segundos

### Security

- **Zero PII On-Chain**: Apenas `merkleRoot` e `owner` no storage — nenhum dado pessoal
- **Stub Intercambiável**: `IZKCompliance` como única dependência — migração ZK sem redeploy
- **onlyOwner em setRoot**: Apenas o owner pode modificar a raiz Merkle
- **Poseidon Hash**: Função hash ZK-friendly — resistente a ataques de pré-imagem

### Privacy

- **Identidade Privada**: `identitySecret` nunca sai do circuito — apenas o hash é usado
- **Prova Sucinta**: A prova não revela qual identidade está sendo verificada
- **Raiz Pública**: Apenas a raiz Merkle é pública — as identidades individuais são privadas

### Testing & Quality

- **Cobertura**: ≥ 85% para `ZKComplianceVerifier.sol`
- **4 Testes Obrigatórios**: sucesso, reversão, gas, invariante PII
- **Gas Report**: `forge test --gas-report` confirma ≤ 3.500 gas
- **CI Verde**: Todos os jobs passam em push/PR

---

## Mapeamento LEAP — Arts. 10 e 11

| Entregável LEAP | Implementação | Validação |
|---|---|---|
| Repositório ZK com circuitos compilados (-O2) | `circuits/eligibility.circom` + `foundry.toml` | `circom --O2 eligibility.circom` sem erros |
| Testes passando com invariantes de privacidade | `ZKComplianceTest.t.sol` (4 testes) | `forge test --match-contract ZKComplianceTest` 100% |
| Gas de verificação ≤ 3.500 | `ZKComplianceVerifier.verifyProof` stub | `test_GasVerificationLimit` + gas report |
| Relatório preliminar exportado para GAP | `forge test --gas-report` | Artifact do CI |
| Ambiente Anvil + prover off-chain simulado | `DeployZK.s.sol` + `ffi = true` | Deploy local em <5 min |

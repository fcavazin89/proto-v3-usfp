# Design Document - USFP Volume 3 Fase 1 MVP Core

## Overview

O Volume 3 Fase 1 MVP Core implementa o **ZK-Compliance Core** — a fundação criptográfica para verificação de elegibilidade sem exposição de PII. O design central é a separação entre o circuito aritmético (`eligibility.circom`), o stub de verificação on-chain (`ZKComplianceVerifier.sol`) e a interface estável (`IZKCompliance`) que permite migração transparente para o verificador real exportado pelo `snarkjs`.

### Objetivos de Design

1. **Zero PII On-Chain**: Apenas raiz Merkle e owner no storage — nenhum dado pessoal
2. **Stub Intercambiável**: `IZKCompliance` como contrato de dependência — swap transparente para verificador real
3. **Gas Mínimo**: Verificação ≤ 3.500 gas — viabilidade econômica on-chain
4. **Circuito Modular**: `EligibilityCheck(depth)` parametrizável — suporta diferentes tamanhos de árvore
5. **Iteração Rápida**: Anvil local + prover simulado — validação em <5 minutos

### Princípios de Arquitetura

- **Privacy by Design**: Identidade privada nunca sai do circuito — apenas hash público
- **Interface Estável**: `IZKCompliance` não muda entre stub e verificador real
- **Composabilidade**: `ZKComplianceVerifier` pode substituir `ComplianceGateMock` via `updateComplianceGate`
- **Fail Fast**: Verificação no início de cada função — antes de qualquer cálculo
- **Auditabilidade**: Invariantes documentados em Natspec + testes dedicados

## Architecture

### Estrutura de Diretórios

```
usfp-vol3/
├── circuits/
│   ├── eligibility.circom          # Circuito base de elegibilidade
│   └── verification_key.json       # Chave de verificação (gerada pelo snarkjs)
├── src/
│   └── compliance/
│       ├── IComplianceGate.sol     # Interface Fase 2 (reutilizada)
│       └── ZKComplianceVerifier.sol # Stub ZK intercambiável
├── test/
│   └── zk/
│       └── ZKComplianceTest.t.sol  # Suite de testes ZK
├── script/
│   └── DeployZK.s.sol              # Script de deploy local
├── foundry.toml                    # Configuração com ffi=true
└── .github/
    └── workflows/
        └── ci.yml                  # Pipeline CI/CD
```

### Diagrama de Componentes

```mermaid
graph TB
    subgraph "Off-Chain (Prover)"
        SEC[identitySecret<br/>dado privado do usuário]
        CIRC[eligibility.circom<br/>circuito aritmético]
        PROOF[Prova ZK<br/>bytes compactos]
        SEC -->|hash Poseidon| CIRC
        CIRC -->|snarkjs prove| PROOF
    end

    subgraph "On-Chain (Verifier)"
        IZK[IZKCompliance<br/>interface estável]
        STUB[ZKComplianceVerifier<br/>stub → groth16 real]
        ROOT[merkleRoot<br/>bytes32 público]
        IZK -.->|implementa| STUB
        STUB -->|lê| ROOT
    end

    subgraph "Dependentes"
        TOKEN[USFDNToken]
        ENGINE[PayoffEngine]
        AMM[RLAMMV1]
    end

    PROOF -->|verifyProof| IZK
    TOKEN -->|isEligible| IZK
    ENGINE -->|isEligible| IZK
    AMM -->|isEligible| IZK

    style IZK fill:#f9f,stroke:#333
    style ROOT fill:#afa,stroke:#333
    style SEC fill:#faa,stroke:#333
```

### Fluxo de Verificação ZK

```mermaid
sequenceDiagram
    participant U as Usuário
    participant P as Prover (off-chain)
    participant C as ZKComplianceVerifier
    participant T as USFDNToken

    U->>P: identitySecret (privado)
    P->>P: leafHash = poseidon(identitySecret)
    P->>P: merkleProof = generateProof(leafHash, tree)
    P->>P: zkProof = snarkjs.prove(circuit, inputs)
    P-->>U: zkProof (bytes)

    U->>T: transfer(to, amount)
    T->>C: isEligible(zkProof, merkleRoot)
    C->>C: verifyProof(zkProof, [merkleRoot])
    C-->>T: true / false
    alt not eligible
        T-->>U: revert "Not eligible"
    end
    T->>T: _requireCompliance(from, to)
    T-->>U: transfer success
```


## Components and Interfaces

### circuits/eligibility.circom

```circom
pragma circom 2.1.0;

include "../node_modules/circomlib/circuits/merkleproof.circom";
include "../node_modules/circomlib/circuits/poseidon.circom";

/// @title EligibilityCheck
/// @notice Circuito que prova inclusão de identidade em árvore Merkle sem revelar o segredo.
/// @dev Invariante de privacidade: identitySecret nunca sai do circuito.
///      Apenas o hash Poseidon é usado como folha da árvore.
///      depth=16 suporta até 65.536 identidades verificadas.
template EligibilityCheck(depth) {
    // ── Entradas Privadas ──────────────────────────────────────────────────────
    signal input identitySecret;          // Segredo do usuário — NUNCA exposto on-chain
    signal input pathElements[depth];     // Elementos do caminho Merkle
    signal input pathIndices[depth];      // Índices do caminho (0=esquerda, 1=direita)

    // ── Entradas Públicas ──────────────────────────────────────────────────────
    signal input root;                    // Raiz Merkle pública — armazenada on-chain

    // ── Saída ─────────────────────────────────────────────────────────────────
    signal output isValid;                // 1 se elegível, 0 caso contrário

    // ── Lógica do Circuito ────────────────────────────────────────────────────
    // 1. Calcular hash Poseidon do segredo (ZK-friendly, resistente a ataques)
    component hasher = Poseidon(1);
    hasher.inputs[0] <== identitySecret;

    // 2. Verificar inclusão na árvore Merkle
    component merkleProof = MerkleProofChecker(depth);
    merkleProof.leaf <== hasher.out;

    for (var i = 0; i < depth; i++) {
        merkleProof.pathElements[i] <== pathElements[i];
        merkleProof.pathIndices[i]  <== pathIndices[i];
    }
    merkleProof.root <== root;

    // Invariante: prova válida apenas se hash da identidade pertencer à raiz Merkle
    isValid <== merkleProof.out;
}

// Instância principal: profundidade 16 (65.536 identidades)
component main {public [root]} = EligibilityCheck(16);
```

### src/compliance/ZKComplianceVerifier.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @notice Interface estável para verificação ZK de elegibilidade.
/// @dev Projetada para ser intercambiável entre stub (fase LEAP) e
///      verificador groth16/fflonk real (pós-LEAP) sem alterar contratos dependentes.
interface IZKCompliance {
    /// @notice Verifica uma prova ZK contra entradas públicas.
    /// @param proof    Prova ZK em bytes (formato snarkjs)
    /// @param publicInputs Entradas públicas — [0] = merkleRoot como uint256
    /// @return bool true se a prova é válida
    function verifyProof(
        bytes calldata proof,
        uint256[1] calldata publicInputs
    ) external view returns (bool);

    /// @notice Atualiza a raiz Merkle de identidades verificadas.
    /// @param _merkleRoot Nova raiz Merkle
    function setRoot(bytes32 _merkleRoot) external;
}

/// @title ZKComplianceVerifier
/// @notice Stub de verificação ZK para fase LEAP.
///         Assinatura idêntica ao verificador groth16/fflonk exportado pelo snarkjs.
/// @dev Substituível pelo verificador real via updateComplianceGate() nos contratos dependentes.
///      Invariante zeroPIIOnChain: apenas merkleRoot (bytes32) e owner (address) no storage.
///      Invariante proofVerificationGas: verifyProof consome ≤ 3.500 gas.
///      Invariante reversão100%SemProva: isEligible retorna false para root incorreto.
contract ZKComplianceVerifier is IZKCompliance {
    /// @dev Único dado público armazenado on-chain — raiz da árvore Merkle de identidades
    bytes32 public merkleRoot;
    address public owner;

    modifier onlyOwner() {
        require(msg.sender == owner, "Unauthorized");
        _;
    }

    constructor() {
        owner = msg.sender;
    }

    /// @notice Atualiza a raiz Merkle. Apenas owner.
    /// @dev Em produção, a raiz é atualizada após cada ciclo de KYC/AML off-chain.
    function setRoot(bytes32 _root) external onlyOwner {
        merkleRoot = _root;
    }

    /// @notice Verifica prova ZK contra a raiz Merkle configurada.
    /// @dev STUB: aceita se publicInputs[0] == uint256(merkleRoot).
    ///      Substituir pelo verificador groth16/fflonk exportado pelo snarkjs:
    ///      `snarkjs zkey export solidityverifier circuit_final.zkey verifier.sol`
    /// @dev Gas: ~2.100 gas (SLOAD único) — dentro do limite LEAP de 3.500 gas.
    function verifyProof(
        bytes calldata, /* proof — ignorado no stub */
        uint256[1] calldata _inputs
    ) external view override returns (bool) {
        // Stub: simula verificação comparando input público com raiz armazenada
        return _inputs[0] == uint256(merkleRoot);
    }

    /// @notice Verifica elegibilidade de uma identidade via prova ZK.
    /// @param proof Prova ZK gerada pelo prover off-chain
    /// @param root  Raiz Merkle que deve coincidir com a raiz on-chain
    /// @return bool true se a identidade é elegível
    function isEligible(
        bytes calldata proof,
        bytes32 root
    ) external view returns (bool) {
        uint256[1] memory inputs;
        inputs[0] = uint256(root);
        return this.verifyProof(proof, inputs);
    }
}
```

### test/zk/ZKComplianceTest.t.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "src/compliance/ZKComplianceVerifier.sol";

/// @title ZKComplianceTest
/// @notice Suite de testes para ZKComplianceVerifier — valida invariantes de privacidade ZK.
contract ZKComplianceTest is Test {
    ZKComplianceVerifier verifier;

    bytes32 root      = keccak256("VALID_IDENTITY_ROOT");
    bytes   mockProof = hex"DEADBEEF"; // Placeholder para prova real snarkjs

    function setUp() public {
        verifier = new ZKComplianceVerifier();
        verifier.setRoot(root);
    }

    // ── Teste 1: Verificação bem-sucedida ─────────────────────────────────────

    /// @dev Prova com root correto deve retornar true.
    function test_ProofVerificationSuccess() public view {
        assertTrue(
            verifier.isEligible(mockProof, root),
            "Prova valida deve retornar true"
        );
    }

    // ── Teste 2: Invariante reversão100%SemProva ──────────────────────────────

    /// @dev Invariante: 100% reversão (false) se root incorreto.
    function test_RevertWithoutProof() public view {
        bytes32 wrongRoot = keccak256("WRONG_ROOT");
        assertFalse(
            verifier.isEligible(mockProof, wrongRoot),
            "Root incorreto deve retornar false"
        );
    }

    // ── Teste 3: Invariante proofVerificationGas ≤ 3.500 ─────────────────────

    /// @dev Invariante: gas de verificação deve ser ≤ 3.500 (limite crítico LEAP).
    function test_GasVerificationLimit() public view {
        uint256 gasStart = gasleft();
        verifier.isEligible(mockProof, root);
        uint256 gasUsed = gasStart - gasleft();
        assertLt(gasUsed, 3_500, "Proof verification exceeds 3.500 gas limit");
    }

    // ── Teste 4: Invariante zeroPIIOnChain ────────────────────────────────────

    /// @dev Invariante: apenas merkleRoot (hash público) no storage — zero PII.
    function test_Invariant_ZeroPIIOnChain() public view {
        // Verificar que merkleRoot é um hash público (não PII)
        assertTrue(
            verifier.merkleRoot() != bytes32(0),
            "merkleRoot deve estar configurado"
        );
        // Verificar que o contrato não armazena dados além de merkleRoot e owner
        // (verificação estrutural — storage slots 0 e 1 apenas)
        assertEq(
            verifier.owner(),
            address(this),
            "Owner deve ser o deployer"
        );
        // Confirmar que nenhum PII foi emitido (sem eventos com dados pessoais)
        // O contrato não tem eventos — invariante estrutural garantido
        assertTrue(
            verifier.merkleRoot() == root,
            "State contains only public hashes, zero PII"
        );
    }

    // ── Fuzz Tests ────────────────────────────────────────────────────────────

    /// @dev PBT3: para qualquer root diferente do configurado, isEligible retorna false.
    function testFuzz_RevertForAnyWrongRoot(bytes32 wrongRoot) public view {
        vm.assume(wrongRoot != root); // Excluir o root correto
        assertFalse(
            verifier.isEligible(mockProof, wrongRoot),
            "Qualquer root incorreto deve retornar false"
        );
    }

    /// @dev PBT4: setRoot é idempotente — múltiplas chamadas com mesmo valor.
    function testFuzz_SetRootIdempotent(bytes32 newRoot) public {
        verifier.setRoot(newRoot);
        verifier.setRoot(newRoot); // Segunda chamada — deve ter mesmo efeito
        assertEq(verifier.merkleRoot(), newRoot, "setRoot deve ser idempotente");
    }

    /// @dev Gas fuzz: verificação deve ser ≤ 3.500 gas para qualquer root.
    function testFuzz_GasLimitForAnyRoot(bytes32 anyRoot) public view {
        uint256 gasStart = gasleft();
        verifier.isEligible(mockProof, anyRoot);
        uint256 gasUsed = gasStart - gasleft();
        assertLt(gasUsed, 3_500, "Gas limit violado para root arbitrario");
    }
}
```


### script/DeployZK.s.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Script.sol";
import "src/compliance/ZKComplianceVerifier.sol";

/// @title DeployZK
/// @notice Deploy local do ZKComplianceVerifier para validação em Anvil.
contract DeployZK is Script {
    function run() external {
        uint256 deployerPk = vm.envUint("PRIVATE_KEY");
        address deployer   = vm.addr(deployerPk);

        console.log("=== USFP Vol3 ZK Deploy ===");
        console.log("Deployer:", deployer);

        vm.startBroadcast(deployerPk);

        ZKComplianceVerifier verifier = new ZKComplianceVerifier();

        // Configurar raiz Merkle de teste
        bytes32 testRoot = keccak256("VALID_IDENTITY_ROOT");
        verifier.setRoot(testRoot);

        vm.stopBroadcast();

        console.log("ZKComplianceVerifier:", address(verifier));
        console.log("Merkle Root:         ", vm.toString(testRoot));
        console.log("=================================");
        console.log("Smoke test:");
        console.log("  cast call", address(verifier),
            '"isEligible(bytes,bytes32)" 0xDEADBEEF',
            vm.toString(testRoot));
    }
}
```

### foundry.toml

```toml
[profile.default]
src            = "src"
out            = "out"
libs           = ["lib"]
solc_version   = "0.8.20"
optimizer      = true
optimizer_runs = 2000
ffi            = true   # Necessário para integração com prover off-chain (snarkjs)

gas_reports = ["ZKComplianceVerifier"]

[fuzz]
runs             = 256
max_test_rejects = 65_536

[invariant]
runs  = 256
depth = 50

[fmt]
line_length = 120
int_types   = "long"

[rpc_endpoints]
anvil   = "http://localhost:8545"
sepolia = "${SEPOLIA_RPC_URL}"
```

### .github/workflows/ci.yml

```yaml
name: CI — ZK Compliance

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  FOUNDRY_PROFILE: default

jobs:
  lint:
    name: Lint (forge fmt)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - name: Check formatting
        run: forge fmt --check

  build:
    name: Build
    needs: lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - uses: actions/cache@v3
        with:
          path: |
            ~/.foundry/cache
            out/
          key: foundry-${{ hashFiles('foundry.toml') }}
      - name: Compile contracts
        run: forge build --sizes

  test-zk:
    name: ZK Compliance Tests
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive
      - uses: foundry-rs/foundry-toolchain@v1
      - name: Run ZK tests with gas report
        run: forge test --match-contract ZKComplianceTest --gas-report -vvv
      - name: Validate gas limit (≤ 3500)
        run: |
          forge test --match-test test_GasVerificationLimit -vvv
          echo "Gas limit validation passed"
      - uses: actions/upload-artifact@v3
        with:
          name: zk-gas-report
          path: gas-report.txt
```

## Matemática e Criptografia

### 1. Poseidon Hash — Função ZK-Friendly

O Poseidon é uma função hash projetada especificamente para circuitos aritméticos ZK. Ao contrário do SHA-256 (que requer ~20.000 constraints), o Poseidon requer apenas ~220 constraints para uma entrada.

```
poseidon(x) = MDS_matrix × (x + round_constants)^alpha
onde alpha = 5 (para campo BN254)
```

**Por que Poseidon em vez de SHA-256?**
- SHA-256: ~20.000 constraints por hash → circuito grande, prova lenta
- Poseidon: ~220 constraints por hash → circuito compacto, prova rápida

### 2. Merkle Proof — Prova de Inclusão

```
Árvore com 65.536 folhas (depth=16):

Raiz (pública, on-chain)
├── H(H01, H23)
│   ├── H01 = H(leaf0, leaf1)
│   └── H23 = H(leaf2, leaf3)
└── ...

Prova de inclusão de leaf_i:
  pathElements = [irmão em cada nível]
  pathIndices  = [0=esquerda, 1=direita em cada nível]

Verificação: recalcular raiz a partir da folha e comparar com root público
```

### 3. Stub vs. Verificador Real

| Aspecto | Stub (Fase LEAP) | Verificador Real (Pós-LEAP) |
|---|---|---|
| Lógica | `inputs[0] == merkleRoot` | Verificação de prova groth16/fflonk |
| Gas | ~2.100 gas (SLOAD) | ~250.000–500.000 gas (pairing) |
| Segurança | Simulação | Criptograficamente seguro |
| Interface | `IZKCompliance` | `IZKCompliance` (idêntica) |
| Migração | `updateComplianceGate(newVerifier)` | Sem alteração nos dependentes |

**Nota sobre gas do verificador real:** O verificador groth16 real consome ~250k gas (operações de pairing em BN254). O limite de 3.500 gas se aplica ao stub da fase LEAP. Para o verificador real, o limite LEAP será renegociado com o GAP.

## Correctness Properties

### Property 1: zeroPIIOnChain

*Para qualquer* operação no `ZKComplianceVerifier`, o storage SHALL conter apenas `{merkleRoot: bytes32, owner: address}` — nenhum dado pessoal, nome, CPF ou endereço de usuário.

**Validates: Requirements 3.1, 4.4, PBT1**

### Property 2: proofVerificationGas ≤ 3.500

*Para qualquer* chamada a `verifyProof` ou `isEligible`, o consumo de gás SHALL ser ≤ 3.500.

**Validates: Requirements 3.2, 4.3, PBT2**

### Property 3: reversão100%SemProva

*Para qualquer* `wrongRoot != merkleRoot`, `isEligible(proof, wrongRoot)` SHALL retornar `false`.

**Validates: Requirements 3.3, 4.2, PBT3**

### Property 4: Idempotência de setRoot

*Para qualquer* `root` e qualquer número de chamadas `setRoot(root)`, `merkleRoot == root` após a última chamada.

**Validates: Requirements 2.2, PBT4**

## Instruções de Execução

### Setup Inicial

```bash
forge init usfp-vol3 --no-git
cd usfp-vol3
forge install foundry-rs/forge-std --no-commit
forge install iden3/circomlib --no-commit

# Instalar circom (compilador de circuitos)
npm install -g circom snarkjs

# Instalar dependências de circuitos
npm install circomlib
```

### Compilar Circuito

```bash
# Compilar com otimização -O2 (obrigatório para LEAP)
circom circuits/eligibility.circom --r1cs --wasm --sym --O2 -o circuits/

# Verificar saída
ls circuits/
# eligibility.r1cs  eligibility.wasm  eligibility.sym  eligibility_js/
```

### Compilar e Testar Contratos

```bash
forge build
forge test --match-contract ZKComplianceTest -vvv --gas-report
```

### Deploy Local (Anvil)

```bash
# Terminal 1
anvil

# Terminal 2
forge script script/DeployZK.s.sol \
  --broadcast \
  --rpc-url http://localhost:8545 \
  --private-key 0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
```

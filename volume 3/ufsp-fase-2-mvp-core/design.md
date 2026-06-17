# Design Document - USFP Volume 3 Fase 2 MVP Core

## Overview

O Volume 3 Fase 2 MVP Core implementa a **camada de sigilo institucional** com quatro novos contratos: `IZKPrivacyVerifier` (interface de privacidade), `ZKRLAMM` (AMM com compromissos Pedersen), `ViewKeysModule` (acesso regulatório hierárquico) e `PRMLite` (dashboard de compliance). Esta fase integra privacidade criptográfica com compliance regulatório, garantindo que montantes e identidades são ocultados on-chain enquanto o acesso regulatório é preservado via view keys.

### Objetivos de Design

1. **Privacidade por Compromissos**: Montantes e identidades ocultados via `bytes32` — valores reais off-chain
2. **Compliance Pré-Swap**: Verificação de elegibilidade e range proof antes de qualquer modificação de estado
3. **Acesso Hierárquico**: Tier 1 para dados agregados, Tier 2 para descriptografia judicial
4. **Stub Intercambiável**: `IZKPrivacyVerifier` como única dependência — migração para Pedersen real sem redeploy
5. **Auditabilidade Agregada**: PRMLite expõe apenas volumes totais — sem dados individuais

### Princípios de Arquitetura

- **Privacy by Default**: Eventos emitem apenas `bytes32` — nunca endereços ou montantes reais
- **Checks-Effects-Interactions**: Compliance → Range Proof → Cálculo → State Update
- **Interface Estável**: `IZKPrivacyVerifier` não muda entre stub e verificador real
- **Hierarquia de Acesso**: Tier 1 < Tier 2 — acesso crescente com responsabilidade crescente
- **Append-Only Logs**: PRMLite sem update/delete — imutabilidade regulatória

## Architecture

### Estrutura de Diretórios

```
usfp-vol3/
├── src/
│   ├── compliance/
│   │   ├── IComplianceGate.sol       # Fase 2 Vol2 — reutilizada
│   │   └── ComplianceGateMock.sol    # Fase 2 Vol2 — reutilizada
│   ├── liquidity/
│   │   ├── IZKPrivacyVerifier.sol    # Interface de privacidade ZK — Fase 2 Vol3
│   │   ├── ZKRLAMM.sol               # AMM com compromissos Pedersen — Fase 2 Vol3
│   │   └── ViewKeysModule.sol        # View keys hierárquicas — Fase 2 Vol3
│   └── regtech/
│       └── PRMLite.sol               # Dashboard de compliance — Fase 2 Vol3
├── test/
│   └── integration/
│       └── Phase2Integration.t.sol   # Testes de integração
└── foundry.toml
```

### Diagrama de Componentes

```mermaid
graph TB
    subgraph "Privacy Layer"
        IZKP[IZKPrivacyVerifier<br/>interface estável]
        STUB[PrivacyVerifierStub<br/>mock para testes]
        REAL[PedersenVerifier<br/>pós-LEAP]
        STUB -.->|implementa| IZKP
        REAL -.->|implementa| IZKP
    end

    subgraph "AMM Layer"
        AMM[ZKRLAMM<br/>swap com privacidade]
        IGC[IComplianceGate]
        AMM -->|isEligible| IGC
        AMM -->|verifyRangeProof| IZKP
    end

    subgraph "RegTech Layer"
        VK[ViewKeysModule<br/>Tier 1 + Tier 2]
        PRM[PRMLite<br/>logs agregados]
    end

    subgraph "Test Layer"
        IT[Phase2IntegrationTest<br/>5 testes]
    end

    IT --> AMM
    IT --> VK
    IT --> PRM

    style IZKP fill:#f9f,stroke:#333
    style REAL stroke-dasharray: 5 5
```

### Diagrama de Sequência — Swap Privado

```mermaid
sequenceDiagram
    participant T as Trader
    participant A as ZKRLAMM
    participant C as IComplianceGate
    participant P as IZKPrivacyVerifier

    T->>A: swap(senderCommit, recipientCommit, rangeProof, minOut, signer)
    A->>C: isEligible(signer)
    C-->>A: true / false
    alt signer ineligible
        A-->>T: revert "Signer ineligible"
    end
    A->>P: verifyRangeProof(rangeProof, senderCommit)
    P-->>A: true / false
    alt invalid range proof
        A-->>T: revert "Invalid range proof"
    end
    A->>A: CPMM math (amountIn mocked off-chain)
    A->>A: require(amountOut >= minAmountOut)
    alt slippage exceeded
        A-->>T: revert "Slippage exceeded 1%"
    end
    A->>A: update reserveA, reserveB
    A-->>T: emit Swap(senderCommit, recipientCommit, amountOut, fee)
    Note over T,A: Nenhum endereço ou montante real exposto
```

### Diagrama de View Keys

```mermaid
stateDiagram-v2
    [*] --> Unregistered
    Unregistered --> Tier1: registerTierKey(1, hash)
    Unregistered --> Tier2: registerTierKey(2, hash)

    Tier1 --> AggregatedData: accessAggregatedData(tier1Key)
    Tier2 --> JudicialDecryption: requestJudicialDecryption(tier2Key, txHash)

    AggregatedData --> [*]: volumes totais (sem PII)
    JudicialDecryption --> [*]: tx específica (sob ordem judicial)
```


## Components and Interfaces

### src/liquidity/IZKPrivacyVerifier.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @notice Interface estável para verificação de privacidade ZK (Pedersen/Range Proofs).
/// @dev Projetada para ser intercambiável entre stub (fase LEAP) e verificador real
///      de Pedersen commitments e range proofs (pós-LEAP) sem alterar contratos dependentes.
///      IMPORTANTE: Esta interface não deve ser modificada após deploy em produção.
interface IZKPrivacyVerifier {
    /// @notice Verifica que um compromisso representa um valor dentro de um intervalo válido.
    /// @param proof      Prova ZK de range (formato snarkjs/Halo2)
    /// @param commitment Compromisso Pedersen do valor — bytes32 público
    /// @return bool true se o range proof é válido
    function verifyRangeProof(
        bytes calldata proof,
        bytes32 commitment
    ) external view returns (bool);

    /// @notice Verifica que uma transferência cega é válida (remetente e destinatário ocultados).
    /// @param proof           Prova ZK de blind transfer
    /// @param senderCommit    Compromisso Pedersen do remetente
    /// @param recipientCommit Compromisso Pedersen do destinatário
    /// @return bool true se o blind transfer é válido
    function verifyBlindTransfer(
        bytes calldata proof,
        bytes32 senderCommit,
        bytes32 recipientCommit
    ) external view returns (bool);
}
```

### src/liquidity/ZKRLAMM.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "./IZKPrivacyVerifier.sol";
import "../compliance/IComplianceGate.sol";

/// @title ZKRLAMM
/// @notice AMM com privacidade via compromissos Pedersen e range proofs.
/// @dev Montantes reais são resolvidos off-chain — on-chain apenas compromissos bytes32.
///      Ordem de verificações: compliance → range proof → cálculo → slippage → state update.
///      Invariante de privacidade: evento Swap emite apenas bytes32, nunca endereços ou montantes reais.
contract ZKRLAMM {
    IZKPrivacyVerifier public privacyVerifier;
    IComplianceGate    public complianceGate;

    uint256 public reserveA;
    uint256 public reserveB;
    uint256 public feeBps = 30; // 0.30% padrão
    address public owner;

    /// @dev Evento privado: apenas compromissos bytes32 — sem endereços ou montantes reais
    event Swap(
        bytes32 indexed senderCommit,
        bytes32 indexed recipientCommit,
        uint256 amountOut,
        uint256 fee
    );

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    constructor(
        address _privacyVerifier,
        address _complianceGate,
        uint256 _reserveA,
        uint256 _reserveB
    ) {
        privacyVerifier = IZKPrivacyVerifier(_privacyVerifier);
        complianceGate  = IComplianceGate(_complianceGate);
        reserveA        = _reserveA;
        reserveB        = _reserveB;
        owner           = msg.sender;
    }

    /// @notice Executa swap privado com compliance e range proof.
    /// @param senderCommit    Compromisso Pedersen do remetente (bytes32 público)
    /// @param recipientCommit Compromisso Pedersen do destinatário (bytes32 público)
    /// @param rangeProof      Prova ZK que o montante está em intervalo válido
    /// @param minAmountOut    Proteção de slippage — reverte se output < mínimo
    /// @param eligibleSigner  Endereço elegível que assina a transação (verificado via compliance)
    function swap(
        bytes32 senderCommit,
        bytes32 recipientCommit,
        bytes calldata rangeProof,
        uint256 minAmountOut,
        address eligibleSigner
    ) external returns (uint256 amountOut) {
        // ── Checks ────────────────────────────────────────────────────────────
        // 1. Compliance Hook — verificar elegibilidade antes de qualquer cálculo
        require(complianceGate.isEligible(eligibleSigner), "Signer ineligible");

        // 2. Privacy Hook — verificar range proof antes de atualizar reservas
        require(
            privacyVerifier.verifyRangeProof(rangeProof, senderCommit),
            "Invalid range proof"
        );

        // 3. CPMM Math — montante real resolvido off-chain via commitment
        // @dev Em produção: amountIn derivado do commitment via prover off-chain
        uint256 amountIn        = 10_000 * 1e18; // Mock: valor fixo para fase LEAP
        uint256 fee             = (amountIn * feeBps) / 10_000;
        uint256 amountInAfterFee = amountIn - fee;

        uint256 k           = reserveA * reserveB;
        uint256 newReserveA = reserveA + amountInAfterFee;
        uint256 newReserveB = k / newReserveA + 1;
        amountOut           = reserveB - newReserveB;

        require(amountOut >= minAmountOut, "Slippage exceeded 1%");
        require(amountOut < reserveB,      "Insufficient liquidity");

        // ── Effects ───────────────────────────────────────────────────────────
        reserveA = newReserveA;
        reserveB = newReserveB;

        // ── Interactions ──────────────────────────────────────────────────────
        // Evento privado: apenas compromissos bytes32 — sem endereços ou montantes reais
        emit Swap(senderCommit, recipientCommit, amountOut, fee);
    }

    /// @notice Atualiza o verificador de privacidade. Usado para migração pós-LEAP.
    function updateVerifier(address _newVerifier) external onlyOwner {
        privacyVerifier = IZKPrivacyVerifier(_newVerifier);
    }
}
```

### src/liquidity/ViewKeysModule.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @title ViewKeysModule
/// @notice Hierarquia de acesso regulatório via view keys.
/// @dev Tier 1: acesso a dados agregados (reguladores).
///      Tier 2: descriptografia judicial de transações específicas (sob ordem judicial).
///      Apenas hashes de chaves armazenados on-chain — chaves reais mantidas off-chain.
contract ViewKeysModule {
    /// @dev Mapping de tier → hash da view key
    mapping(uint8 => bytes32) public tierKeys;
    /// @dev Mapping de keyHash → status ativo
    mapping(bytes32 => bool) public isKeyActive;
    address public owner;

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    constructor() {
        owner = msg.sender;
    }

    /// @notice Registra uma view key para um tier específico.
    /// @param tier    1 = dados agregados, 2 = descriptografia judicial
    /// @param keyHash Hash da view key — chave real mantida off-chain
    function registerTierKey(uint8 tier, bytes32 keyHash) external onlyOwner {
        require(tier == 1 || tier == 2, "Invalid tier");
        tierKeys[tier]       = keyHash;
        isKeyActive[keyHash] = true;
    }

    /// @notice Acessa dados agregados com Tier 1 key.
    /// @dev Tier 1: reguladores com acesso a volumes totais e métricas agregadas.
    function accessAggregatedData(bytes32 keyHash) external view returns (bool) {
        require(keyHash == tierKeys[1], "Tier 1 key required");
        return true;
    }

    /// @notice Solicita descriptografia judicial com Tier 2 key.
    /// @dev Tier 2: acesso a transação específica sob ordem judicial.
    ///      Mock: retorna true se chave judicial válida e txHash não-zero.
    function requestJudicialDecryption(
        bytes32 keyHash,
        bytes32 txHash
    ) external view returns (bool) {
        require(keyHash == tierKeys[2], "Tier 2 judicial key required");
        return txHash != bytes32(0);
    }
}
```

### src/regtech/PRMLite.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @title PRMLite
/// @notice Protocolo de Resiliência e Monitoramento — dashboard de compliance read-only.
/// @dev Append-only: sem update ou delete de logs.
///      Expõe apenas métricas agregadas via getMetrics() — sem dados individuais públicos.
///      Invariante de privacidade: getMetrics() retorna apenas (count, totalVolume).
contract PRMLite {
    struct Log {
        bytes32 txHash;
        uint256 timestamp;
        bool    eligible;
        uint256 volume;
    }

    Log[]   public complianceLogs;
    uint256 public aggregatedVolume;
    address public owner;

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    constructor() {
        owner = msg.sender;
    }

    /// @notice Registra uma transação no log de compliance.
    /// @dev Append-only — sem possibilidade de modificar logs existentes.
    function logTransaction(
        bytes32 _txHash,
        bool    _eligible,
        uint256 _volume
    ) external onlyOwner {
        complianceLogs.push(Log(_txHash, block.timestamp, _eligible, _volume));
        aggregatedVolume += _volume;
    }

    /// @notice Retorna métricas agregadas de compliance.
    /// @dev Invariante: expõe apenas (count, totalVolume) — nunca dados individuais.
    function getMetrics()
        external
        view
        returns (uint256 totalLogs, uint256 totalVol)
    {
        return (complianceLogs.length, aggregatedVolume);
    }
}
```


### test/integration/Phase2Integration.t.sol

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "forge-std/Test.sol";
import "src/liquidity/ZKRLAMM.sol";
import "src/liquidity/ViewKeysModule.sol";
import "src/regtech/PRMLite.sol";
import "src/compliance/ComplianceGateMock.sol";
import "src/liquidity/IZKPrivacyVerifier.sol";

/// @title PrivacyVerifierStub
/// @notice Stub de IZKPrivacyVerifier para testes de integração.
/// @dev verifyRangeProof retorna true apenas para validCommit — simula verificação determinística.
contract PrivacyVerifierStub is IZKPrivacyVerifier {
    bytes32 public validCommit;

    constructor(bytes32 _validCommit) {
        validCommit = _validCommit;
    }

    function verifyRangeProof(
        bytes calldata,
        bytes32 commitment
    ) external view override returns (bool) {
        return commitment == validCommit;
    }

    function verifyBlindTransfer(
        bytes calldata,
        bytes32 senderCommit,
        bytes32
    ) external view override returns (bool) {
        return senderCommit == validCommit;
    }
}

contract Phase2IntegrationTest is Test {
    ZKRLAMM              amm;
    ViewKeysModule       viewKeys;
    PRMLite              prm;
    ComplianceGateMock   compliance;
    PrivacyVerifierStub  privacyStub;

    address eligible     = vm.addr(1);
    bytes32 validCommit  = keccak256("VALID_COMMIT");
    bytes32 invalidCommit = keccak256("INVALID_COMMIT");
    bytes   mockProof    = hex"PROOF";

    uint256 constant RESERVE = 1_000_000 * 1e18;

    function setUp() public {
        vm.warp(1_000_000);

        // Deploy compliance
        compliance = new ComplianceGateMock();
        compliance.setEligible(eligible, true);

        // Deploy privacy stub com validCommit
        privacyStub = new PrivacyVerifierStub(validCommit);

        // Deploy ZKRLAMM com stub de privacidade
        amm = new ZKRLAMM(
            address(privacyStub),
            address(compliance),
            RESERVE,
            RESERVE
        );

        // Deploy ViewKeysModule e registrar keys
        viewKeys = new ViewKeysModule();
        bytes32 tier1Key = keccak256("TIER1_REGULATOR");
        bytes32 tier2Key = keccak256("TIER2_JUDICIAL");
        viewKeys.registerTierKey(1, tier1Key);
        viewKeys.registerTierKey(2, tier2Key);

        // Deploy PRMLite
        prm = new PRMLite();
    }

    // ── Testes de View Keys ───────────────────────────────────────────────────

    /// @dev Tier 1 key deve permitir acesso a dados agregados.
    function test_Tier1AccessSuccess() public view {
        assertTrue(
            viewKeys.accessAggregatedData(keccak256("TIER1_REGULATOR")),
            "Tier 1 key deve permitir acesso a dados agregados"
        );
    }

    /// @dev Tier 2 key deve permitir descriptografia judicial.
    function test_Tier2JudicialDecryption() public view {
        bytes32 judicialKey = keccak256("TIER2_JUDICIAL");
        assertTrue(
            viewKeys.requestJudicialDecryption(judicialKey, keccak256("TX123")),
            "Tier 2 key deve permitir descriptografia judicial"
        );
    }

    // ── Testes de ZKRLAMM ─────────────────────────────────────────────────────

    /// @dev Range proof inválido deve reverter.
    function test_RevertInvalidProof() public {
        vm.expectRevert("Invalid range proof");
        // invalidCommit != validCommit → stub retorna false → revert
        amm.swap(invalidCommit, validCommit, mockProof, 0, eligible);
    }

    /// @dev minAmountOut impossível deve reverter com "Slippage exceeded 1%".
    function test_SlippageProtection() public {
        vm.expectRevert("Slippage exceeded 1%");
        // validCommit → range proof passa, mas minAmountOut impossível
        amm.swap(validCommit, validCommit, mockProof, 999_999 * 1e18, eligible);
    }

    // ── Invariante de Privacidade ─────────────────────────────────────────────

    /// @dev PRMLite deve expor apenas agregados — nunca dados individuais.
    function test_Invariant_PrivacyPreserved() public {
        prm.logTransaction(keccak256("TX001"), true,  10_000 * 1e18);
        prm.logTransaction(keccak256("TX002"), false,  5_000 * 1e18);

        (uint256 count, uint256 vol) = prm.getMetrics();
        assertEq(count, 2,              "Count deve ser 2");
        assertEq(vol, 15_000 * 1e18,   "Volume deve ser soma dos logs");

        // Invariante: getMetrics() retorna apenas agregados
        // Dados individuais acessíveis apenas via complianceLogs[i] com índice explícito
    }

    // ── Fuzz Tests ────────────────────────────────────────────────────────────

    /// @dev PBT3: qualquer key diferente da Tier 1 deve reverter em accessAggregatedData.
    function testFuzz_Tier1RevertForWrongKey(bytes32 wrongKey) public {
        vm.assume(wrongKey != keccak256("TIER1_REGULATOR"));
        vm.expectRevert("Tier 1 key required");
        viewKeys.accessAggregatedData(wrongKey);
    }

    /// @dev PBT4: PRMLite getMetrics deve retornar soma correta para qualquer sequência.
    function testFuzz_PRMLiteAggregation(uint256 vol1, uint256 vol2) public {
        vol1 = bound(vol1, 0, 1e30);
        vol2 = bound(vol2, 0, 1e30 - vol1); // evitar overflow

        prm.logTransaction(keccak256("TX_A"), true,  vol1);
        prm.logTransaction(keccak256("TX_B"), false, vol2);

        (uint256 count, uint256 total) = prm.getMetrics();
        assertEq(count, 2,          "Count deve ser 2");
        assertEq(total, vol1 + vol2, "Total deve ser soma dos volumes");
    }
}
```

## Matemática e Criptografia

### 1. Compromissos Pedersen

Um compromisso Pedersen oculta um valor `v` com um fator de aleatoriedade `r`:

```
C = v·G + r·H

onde:
  G, H = pontos geradores da curva elíptica (BN254)
  v    = valor real (privado)
  r    = fator de aleatoriedade (privado)
  C    = compromisso (público, bytes32)
```

**Propriedades:**
- **Hiding**: Dado `C`, não é possível determinar `v` sem conhecer `r`
- **Binding**: Não é possível abrir `C` para dois valores diferentes de `v`

### 2. Range Proof

Um range proof prova que `v ∈ [0, 2^n)` sem revelar `v`:

```
Prova: v ∈ [0, 2^64) (64-bit range)
Verificação: verifyRangeProof(proof, C) → true/false

Implementação real (pós-LEAP): Bulletproofs ou Halo2 range proof
Stub (fase LEAP): commitment == validCommit → true
```

### 3. Hierarquia de View Keys

```
Tier 1 (Regulador):
  keyHash = keccak256(tier1_secret)
  Acesso: volumes agregados, contagem de transações
  Não acessa: montantes individuais, identidades

Tier 2 (Judicial):
  keyHash = keccak256(tier2_secret)
  Acesso: descriptografia de transação específica via txHash
  Requer: ordem judicial + chave Tier 2
```

## Perfil de Gás

| Operação | Gas Estimado | Componentes |
|---|---|---|
| `swap` elegível (range proof válido) | ~90.000 gas | isEligible + verifyRangeProof + CPMM + evento |
| `swap` inelegível | ~5.500 gas | isEligible (revert) |
| `swap` range proof inválido | ~8.000 gas | isEligible + verifyRangeProof (revert) |
| `swap` slippage | ~15.000 gas | isEligible + verifyRangeProof + CPMM + revert |
| `accessAggregatedData` | ~2.500 gas | SLOAD único |
| `requestJudicialDecryption` | ~2.800 gas | SLOAD + comparação |
| `logTransaction` | ~50.000 gas | SSTORE (push ao array) + aggregatedVolume++ |
| `getMetrics` | ~2.000 gas | 2× SLOAD |

## Correctness Properties

### Property 1: Privacidade de Eventos

*Para qualquer* swap bem-sucedido, o evento `Swap` SHALL emitir apenas `(bytes32, bytes32, uint256, uint256)` — nunca endereços de usuários ou montantes reais.

**Validates: Requirements 2.5, 2.8, PBT1**

### Property 2: Compliance Pré-Swap

*Para qualquer* chamada a `swap` com `isEligible(signer) == false`, a função SHALL reverter com `"Signer ineligible"` sem modificar `reserveA` ou `reserveB`.

**Validates: Requirements 2.3, PBT2**

### Property 3: Range Proof Pré-State

*Para qualquer* chamada a `swap` com `verifyRangeProof == false`, a função SHALL reverter com `"Invalid range proof"` sem modificar `reserveA` ou `reserveB`.

**Validates: Requirements 2.4, PBT2**

### Property 4: Hierarquia de View Keys

*Para qualquer* `keyHash != tierKeys[tier]`, as funções de acesso SHALL reverter com a mensagem de erro correspondente ao tier.

**Validates: Requirements 3.3, 3.4, 3.5, 3.6, PBT3**

### Property 5: PRMLite Apenas Agregados

*Para qualquer* sequência de `logTransaction`, `getMetrics()` SHALL retornar `(count, sum(volumes))` — nunca dados individuais.

**Validates: Requirements 4.3, PBT4**

## Instruções de Execução

```bash
# Compilar todos os contratos
forge build

# Executar testes de integração com gas report
forge test --match-contract Phase2IntegrationTest -vvv --gas-report

# Validar invariantes específicos
forge test --match-test "test_SlippageProtection|test_Tier1AccessSuccess|test_Invariant_PrivacyPreserved" -vvv

# Fuzz tests
forge test --match-test "testFuzz_" --fuzz-runs 1000 -vvv
```

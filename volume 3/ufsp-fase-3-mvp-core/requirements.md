# Requirements Document - USFP Volume 3 Fase 3 MVP Core

## Introduction

O Volume 3 da Fase 3 MVP Core do USFP implementa **Verificação Formal + ZK-Bridges + Circuit Breakers Privados** — a camada de resiliência e interoperabilidade cross-chain do ciclo LEAP (Dias 61–90). Esta fase prova correção matemática dos circuitos via pipeline CertiPlonk/Lean, habilita interoperabilidade cross-chain com conformidade herdada via `ZKBridge`, e implementa disjuntores automatizados que acionam com base em VaR agregado ZK sem expor posições individuais.

O design garante que a elegibilidade ZK é preservada na cadeia de destino (herança de conformidade ERC-3643), que o circuit breaker aciona automaticamente em estresse simulado sem vazar dados, e que a interface `IFormalVerifier` é um stub substituível pelo pipeline CertiPlonk/Lean real.

### Objetivos da Fase 3 — Volume 3

**Objetivos de Engenharia:**
- Implementar `ZKBridge.sol` com fluxo lock/mint cross-chain e verificação de elegibilidade ZK no mint
- Implementar `PrivateCircuitBreaker.sol` com submissão de provas ZK de VaR e acionamento automático
- Implementar `IFormalVerifier.sol` como interface stub para pipeline CertiPlonk/Lean
- Entregar suite de integração E2E: Emissão → Prova ZK → Swap Confidencial → CB Privado → Auditoria via View Key

**Objetivos Técnicos:**
- Nonces anti-replay no bridge: cada operação lock/mint usa nonce único
- Elegibilidade ZK verificada no mint — herança de conformidade cross-chain
- Circuit breaker aciona via `triggerBreaker(txHash)` após submissão de prova ZK de VaR
- Retomada controlada via `resume()` com `onlyOwner`
- 4 testes de integração cobrindo fluxo completo

### Restrições Técnicas

- Solidity ^0.8.20 com checked arithmetic nativo
- Foundry como toolchain principal
- `IZKCompliance` da Fase 1 Vol3 reutilizada para verificação de elegibilidade no bridge
- Nonces armazenados em `mapping(bytes32 => bool)` — anti-replay obrigatório
- `PrivateCircuitBreaker` não expõe posições individuais — apenas VaR agregado via prova ZK

---

## Glossary

- **ZK-Bridge**: Bridge cross-chain com verificação de elegibilidade ZK no mint — herança de conformidade
- **Lock**: Operação que bloqueia tokens na cadeia de origem antes do mint na cadeia de destino
- **Mint**: Operação que cria tokens wrapped na cadeia de destino após verificação de elegibilidade ZK
- **Nonce**: Identificador único anti-replay para operações de bridge
- **WrappedUSFDN**: Token wrapped na cadeia de destino — mantém conformidade ERC-3643
- **VaR**: Value at Risk — métrica de risco agregada calculada off-chain via ZK
- **PrivateCircuitBreaker**: Disjuntor que aciona com base em VaR ZK sem expor posições individuais
- **zkVaRProof**: Prova ZK de que o VaR agregado excede o limite prudencial
- **varLimitWAD**: Limite de VaR em WAD (1e18) — threshold para acionamento do circuit breaker
- **IFormalVerifier**: Interface stub para pipeline CertiPlonk/Lean de verificação formal
- **CertiPlonk**: Ferramenta de verificação formal para circuitos PLONK
- **Lean**: Assistente de prova matemática — usado para verificar invariantes de circuitos
- **under-constraints**: Bug em circuito ZK onde restrições insuficientes permitem witnesses inválidos
- **witness aliasing**: Bug onde múltiplos witnesses satisfazem o mesmo circuito de forma indevida
- **processedNonces**: Mapping de nonce → bool para prevenir replay attacks no bridge
- **destinationChainId**: Identificador da cadeia de destino no bridge (bytes32)
- **ERC-3643**: Padrão de token com conformidade regulatória — herança preservada no bridge

---

## Requirements

### Requirement 1: IFormalVerifier — Interface de Verificação Formal

**User Story:** Como um engenheiro de verificação formal, quero uma interface `IFormalVerifier` estável para integração com pipeline CertiPlonk/Lean, para que a verificação formal de invariantes seja plugável sem alterar contratos dependentes.

#### Acceptance Criteria

1. WHEN `IFormalVerifier` é definida, THE interface SHALL declarar: `verifyInvariant(bytes32 invariantHash, bytes calldata proof) external pure returns (bool)`
2. THE interface SHALL ter Natspec `@notice` documentando compatibilidade com CertiPlonk e Lean
3. THE interface SHALL estar em `src/formal/IFormalVerifier.sol` com licença MIT e pragma ^0.8.20
4. THE função `verifyInvariant` SHALL ser `pure` — sem acesso a storage, verificação puramente matemática

### Requirement 2: ZKBridge — Bridge Cross-Chain com Conformidade Herdada

**User Story:** Como um investidor institucional, quero fazer bridge de tokens USFDN para outra chain mantendo elegibilidade ZK, para que a conformidade regulatória seja preservada na cadeia de destino sem reprocessar KYC.

#### Acceptance Criteria

1. WHEN `ZKBridge` é deployado com `(address _baseToken, address _wrappedToken, address _zkVerifier)`, THE contract SHALL armazenar todas as dependências e inicializar `processedNonces` vazio
2. WHEN `lock(uint256 amount, bytes32 destinationChainId, bytes32 nonce)` é chamado, THE function SHALL verificar: `!processedNonces[nonce]` e `amount > 0`
3. WHEN o nonce já foi usado, THE `lock` SHALL reverter com `"Nonce used"`
4. WHEN `lock` é bem-sucedido, THE function SHALL marcar `processedNonces[nonce] = true`, transferir tokens via `baseToken.transferFrom` e emitir `TokensLocked(user, amount, destChain, nonce)`
5. WHEN `mint(bytes calldata zkProof, bytes32 nonce, address recipient, uint256 amount)` é chamado, THE function SHALL verificar: `!processedNonces[nonce]` e `zkVerifier.verifyProof(zkProof, uint256(0))`
6. WHEN a prova ZK é inválida, THE `mint` SHALL reverter com `"Invalid eligibility proof"`
7. WHEN `mint` é bem-sucedido, THE function SHALL marcar `processedNonces[nonce] = true` e emitir `TokensMinted(recipient, amount, nonce)`
8. THE nonce anti-replay SHALL prevenir que a mesma operação seja executada duas vezes em qualquer direção (lock ou mint)

### Requirement 3: PrivateCircuitBreaker — Disjuntor com VaR ZK

**User Story:** Como o sistema de gestão de risco, quero um circuit breaker que aciona automaticamente quando o VaR agregado excede o limite prudencial, sem expor posições individuais, para que o sistema seja protegido em estresse de mercado com privacidade preservada.

#### Acceptance Criteria

1. WHEN `PrivateCircuitBreaker` é deployado com `(uint256 _varLimitWAD)`, THE contract SHALL armazenar `varLimitWAD` e inicializar `isPaused = false`
2. WHEN `submitZKVaRProof(bytes32 txHash, bytes calldata proof)` é chamado, THE function SHALL registrar `zkVaRProofs[txHash] = block.timestamp`
3. WHEN `triggerBreaker(bytes32 txHash)` é chamado, THE function SHALL verificar `zkVaRProofs[txHash] != 0` e definir `isPaused = true`
4. WHEN `zkVaRProofs[txHash] == 0` (prova não submetida), THE `triggerBreaker` SHALL reverter com `"Proof not submitted"`
5. WHEN o circuit breaker é acionado, THE function SHALL emitir `CircuitBreakerTriggered(txHash, timestamp)`
6. WHEN `resume()` é chamado pelo owner, THE function SHALL definir `isPaused = false` e emitir `CircuitBreakerResumed(timestamp)`
7. THE `zkVaRProofs` mapping SHALL armazenar apenas timestamps — nunca posições individuais ou montantes

### Requirement 4: Testes de Integração Fase 3

**User Story:** Como um engenheiro de qualidade, quero testes de integração cobrindo o fluxo E2E completo da Fase 3, para que bridge, circuit breaker e verificação formal sejam validados end-to-end.

#### Acceptance Criteria

1. THE `setUp()` SHALL deployar `ZKComplianceVerifier`, `ZKBridge` e `PrivateCircuitBreaker` com configurações determinísticas
2. `test_LockAndMintFlow`: `lock` seguido de `mint` com prova válida deve marcar nonce como processado
3. `test_CBTriggersOnStress`: `submitZKVaRProof` + `triggerBreaker` deve resultar em `isPaused == true`
4. `test_CBResumesCleanly`: após circuit breaker ativo, `resume()` deve resultar em `isPaused == false`
5. `test_Invariant_EligibilityPreservedAcrossBridge`: `zkVerifier.verifyProof` deve retornar `true` para prova válida — invariante de elegibilidade herdada
6. WHEN `forge test --match-contract Phase3IntegrationTest` é executado, THE suite SHALL passar 100%

### Requirement 5: Invariantes de Segurança Cross-Chain

**User Story:** Como um auditor de segurança, quero invariantes formalmente documentados para o bridge e o circuit breaker, para que ataques de replay e vazamento de dados sejam prevenidos.

#### Acceptance Criteria

1. THE invariante `nonceAntiReplay` SHALL garantir que cada nonce é processado no máximo uma vez (lock OU mint)
2. THE invariante `eligibilityPreservedAcrossBridge` SHALL garantir que mint só ocorre com prova ZK válida
3. THE invariante `noPIIInCBStorage` SHALL garantir que `PrivateCircuitBreaker` armazena apenas timestamps — nunca posições ou montantes
4. THE invariante `cbTriggerRequiresProof` SHALL garantir que `triggerBreaker` só funciona após `submitZKVaRProof`
5. EACH invariante SHALL ter comentário Natspec documentando a propriedade formal

### Requirement 6: Pipeline CertiPlonk/Lean (Stub)

**User Story:** Como um engenheiro de verificação formal, quero um stub do pipeline CertiPlonk/Lean configurado, para que a integração com ferramentas de verificação formal seja preparada para o ciclo pós-LEAP.

#### Acceptance Criteria

1. THE `IFormalVerifier` SHALL ser o ponto de integração com CertiPlonk/Lean — stub substituível sem alterar dependentes
2. THE stub SHALL ter comentário documentando como substituir por verificador real: `snarkjs zkey export solidityverifier` ou `lean4 --verify`
3. THE `verifyInvariant(bytes32 invariantHash, bytes calldata proof)` SHALL ser `pure` — sem efeitos colaterais
4. THE repositório SHALL incluir template de especificação `.spec` (CertiPlonk) e `.lean` (Lean4) como comentários no código

---

## Property-Based Testing Acceptance Criteria

### PBT1: Invariante de Nonce Anti-Replay

**Property:** Cada nonce pode ser processado no máximo uma vez — lock ou mint, nunca ambos.

**Formal Definition:**
```
FOR ALL nonce:
  processedNonces[nonce] == true AFTER first use
  lock(nonce) OR mint(nonce) reverts if processedNonces[nonce] == true
```

**Rationale:** Previne ataques de replay onde a mesma operação é executada múltiplas vezes.

**Test Strategy:** Fuzz test tentando reutilizar o mesmo nonce em lock e mint.

---

### PBT2: Invariante de Elegibilidade Cross-Chain

**Property:** Mint só ocorre se a prova ZK de elegibilidade é válida.

**Formal Definition:**
```
FOR ALL (zkProof, nonce, recipient, amount):
  mint succeeds ⟺ zkVerifier.verifyProof(zkProof, 0) == true
```

**Rationale:** Garante que a conformidade regulatória é preservada na cadeia de destino.

**Test Strategy:** Fuzz test com provas aleatórias verificando que mint reverte para provas inválidas.

---

### PBT3: Invariante de Privacidade do Circuit Breaker

**Property:** `PrivateCircuitBreaker` armazena apenas timestamps — nunca posições ou montantes.

**Formal Definition:**
```
FOR ALL txHash:
  zkVaRProofs[txHash] ∈ {0, block.timestamp}
  storage contains only {isPaused, varLimitWAD, owner, zkVaRProofs}
```

**Rationale:** Garante que o circuit breaker não vaza dados de posições individuais.

**Test Strategy:** Inspeção de storage slots após `submitZKVaRProof`.

---

### PBT4: Invariante de Acionamento do Circuit Breaker

**Property:** `triggerBreaker` só funciona após `submitZKVaRProof` para o mesmo txHash.

**Formal Definition:**
```
FOR ALL txHash:
  triggerBreaker(txHash) succeeds ⟺ zkVaRProofs[txHash] != 0
```

**Rationale:** Garante que o circuit breaker não pode ser acionado sem prova ZK prévia.

**Test Strategy:** Fuzz test tentando acionar o breaker sem submeter prova.

---

## Non-Functional Requirements

### Performance

- **Gas `lock`**: ≤ 80.000 gas (transferFrom + SSTORE + evento)
- **Gas `mint`**: ≤ 60.000 gas (verifyProof + SSTORE + evento)
- **Gas `submitZKVaRProof`**: ≤ 30.000 gas (SSTORE único)
- **Gas `triggerBreaker`**: ≤ 25.000 gas (SLOAD + SSTORE + evento)
- **Tempo de testes**: `forge test --match-contract Phase3IntegrationTest` em <15 segundos

### Security

- **Nonce Anti-Replay**: `processedNonces[nonce] = true` antes de qualquer efeito externo
- **Elegibilidade no Mint**: `zkVerifier.verifyProof` verificado antes de emitir `TokensMinted`
- **Privacidade do CB**: Apenas timestamps no storage — sem posições ou montantes
- **onlyOwner em resume**: Apenas o owner pode retomar após circuit breaker

### Compliance LEAP

- **Art. 10/11**: Contratos compilados, testes passando, pipeline formal configurado
- **Art. 14**: Demonstração técnica ao GAP: fluxo lock/mint + acionamento privado de CB
- **Art. 15/27**: Marco de 90 dias com protótipo de interoperabilidade e resiliência validado

---

## Mapeamento LEAP — Arts. 10, 11, 14, 15 e 27

| Entregável LEAP | Implementação | Validação |
|---|---|---|
| Contratos de bridge e CB compilados | `ZKBridge`, `PrivateCircuitBreaker`, `IFormalVerifier` | `forge build` sem erros |
| Pipeline formal configurado | `IFormalVerifier` stub + templates `.spec`/`.lean` | Interface compilada + comentários |
| Testes de integração passando | `Phase3IntegrationTest` (4 testes) | `forge test --match-contract Phase3IntegrationTest` 100% |
| Fluxo lock/mint com elegibilidade ZK | `ZKBridge.lock` + `ZKBridge.mint` com `verifyProof` | `test_LockAndMintFlow` |
| CB aciona em estresse sem leak | `PrivateCircuitBreaker.triggerBreaker` | `test_CBTriggersOnStress` |
| Elegibilidade preservada cross-chain | `zkVerifier.verifyProof` no mint | `test_Invariant_EligibilityPreservedAcrossBridge` |

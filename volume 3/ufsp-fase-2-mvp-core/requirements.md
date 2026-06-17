# Requirements Document - USFP Volume 3 Fase 2 MVP Core

## Introduction

O Volume 3 da Fase 2 MVP Core do USFP implementa o **Sigilo Institucional + PRM-Lite + View Keys Hierárquicas** — a camada de privacidade sobre o AMM e o motor de compliance. Esta fase (Dias 31–60) habilita negociações confidenciais via compromissos de Pedersen e range proofs, implementa acesso regulatório em camadas (Tier 1 / Tier 2) sem vazamento de dados sensíveis, e entrega o PRM-Lite como dashboard de compliance read-only.

O design garante que montantes e identidades nas pools são ocultados via compromissos criptográficos, que view keys hierárquicas permitem acesso regulatório controlado, e que o `IZKPrivacyVerifier` é um stub intercambiável com o verificador real de Pedersen/Range Proofs pós-LEAP.

### Objetivos da Fase 2 — Volume 3

**Objetivos de Engenharia:**
- Implementar `ZKRLAMM.sol` com hooks de compliance + range proof pré-swap
- Implementar `IZKPrivacyVerifier` como interface estável para verificação de privacidade ZK
- Implementar `ViewKeysModule.sol` com hierarquia Tier 1 (dados agregados) e Tier 2 (descriptografia judicial)
- Implementar `PRMLite.sol` como log de compliance read-only com métricas agregadas
- Entregar suite de integração com 5 testes cobrindo todos os caminhos críticos

**Objetivos Técnicos:**
- Compliance hook ativo em `swap` antes de qualquer cálculo
- Range proof verificado antes de atualizar reservas
- Slippage ≤ 1% com proteção de privacidade ativa
- View keys operacionais: Tier 1 para dados agregados, Tier 2 para descriptografia judicial
- PRMLite expõe apenas agregados — nunca dados raw de transações individuais

### Restrições Técnicas

- Solidity ^0.8.20 com checked arithmetic nativo
- Foundry como toolchain principal
- `IZKPrivacyVerifier` como única dependência de privacidade — stub intercambiável
- Montante real resolvido off-chain — on-chain apenas compromissos (`bytes32`)
- PRMLite: append-only, sem update/delete de logs

---

## Glossary

- **Pedersen Commitment**: Compromisso criptográfico que oculta um valor sem revelar seu conteúdo
- **Range Proof**: Prova ZK que demonstra que um valor está em um intervalo sem revelar o valor
- **Blind Transfer**: Transferência onde remetente e destinatário são ocultados via compromissos
- **senderCommit**: Compromisso Pedersen do remetente — `bytes32` público, valor privado
- **recipientCommit**: Compromisso Pedersen do destinatário — `bytes32` público, valor privado
- **View Key**: Chave criptográfica que permite descriptografar dados de transações específicas
- **Tier 1**: Nível de acesso para dados agregados — reguladores com acesso a volumes totais
- **Tier 2**: Nível de acesso judicial — descriptografia de transações específicas sob ordem judicial
- **PRM-Lite**: Protocolo de Resiliência e Monitoramento — dashboard de compliance read-only
- **IZKPrivacyVerifier**: Interface estável para verificação de range proofs e blind transfers
- **ZKRLAMM**: ZK Rate-Limited AMM — AMM com privacidade via compromissos Pedersen
- **aggregatedVolume**: Volume total de transações — único dado exposto pelo PRMLite
- **complianceLogs**: Array append-only de logs de compliance no PRMLite
- **keyHash**: Hash da view key — armazenado on-chain para verificação sem expor a chave
- **tierKeys**: Mapping de tier → keyHash no ViewKeysModule
- **updateVerifier**: Função para migrar do stub para o verificador ZK real

---

## Requirements

### Requirement 1: IZKPrivacyVerifier — Interface Estável

**User Story:** Como um arquiteto de contratos, quero uma interface `IZKPrivacyVerifier` estável para verificação de privacidade ZK, para que o stub e o verificador real de Pedersen/Range Proofs sejam intercambiáveis sem alterar contratos dependentes.

#### Acceptance Criteria

1. WHEN `IZKPrivacyVerifier` é definida, THE interface SHALL declarar: `verifyRangeProof(bytes calldata proof, bytes32 commitment) external view returns (bool)` e `verifyBlindTransfer(bytes calldata proof, bytes32 senderCommit, bytes32 recipientCommit) external view returns (bool)`
2. THE interface SHALL ter Natspec `@notice` documentando compatibilidade com Pedersen commitments e range proofs reais
3. WHEN `ZKRLAMM` referencia verificação de privacidade, THE contract SHALL usar apenas `IZKPrivacyVerifier` — nunca o tipo concreto
4. THE interface SHALL estar em `src/liquidity/IZKPrivacyVerifier.sol` com licença MIT e pragma ^0.8.20

### Requirement 2: ZKRLAMM — AMM com Privacidade

**User Story:** Como um trader institucional, quero executar swaps com montantes e identidades ocultados via compromissos Pedersen, para que negociações confidenciais sejam possíveis sem expor dados sensíveis on-chain.

#### Acceptance Criteria

1. WHEN `ZKRLAMM` é deployado com `(address _privacyVerifier, address _complianceGate, uint256 _reserveA, uint256 _reserveB)`, THE contract SHALL armazenar todas as dependências e definir `feeBps = 30`
2. WHEN `swap(senderCommit, recipientCommit, rangeProof, minAmountOut, eligibleSigner)` é chamado, THE function SHALL verificar em sequência: `complianceGate.isEligible(eligibleSigner)`, `privacyVerifier.verifyRangeProof(rangeProof, senderCommit)`
3. WHEN `isEligible(eligibleSigner) == false`, THE swap SHALL reverter com `"Signer ineligible"` antes de qualquer cálculo
4. WHEN `verifyRangeProof` retorna `false`, THE swap SHALL reverter com `"Invalid range proof"` antes de atualizar reservas
5. WHEN o swap é bem-sucedido, THE function SHALL emitir `Swap(senderCommit, recipientCommit, amountOut, fee)` — sem expor montante real ou identidade
6. WHEN `amountOut < minAmountOut`, THE swap SHALL reverter com `"Slippage exceeded 1%"`
7. WHEN `updateVerifier(address _newVerifier)` é chamado pelo owner, THE function SHALL atualizar `privacyVerifier` para migração pós-LEAP
8. THE evento `Swap` SHALL usar `bytes32` para remetente e destinatário — nunca `address` diretamente

### Requirement 3: ViewKeysModule — Hierarquia de Acesso

**User Story:** Como uma autoridade regulatória, quero view keys hierárquicas que permitem acesso a dados agregados (Tier 1) ou descriptografia judicial (Tier 2), para que o acesso regulatório seja controlado sem expor dados desnecessários.

#### Acceptance Criteria

1. WHEN `registerTierKey(uint8 tier, bytes32 keyHash)` é chamado pelo owner, THE function SHALL validar `tier == 1 || tier == 2` e armazenar `tierKeys[tier] = keyHash` e `isKeyActive[keyHash] = true`
2. WHEN `tier` é diferente de 1 ou 2, THE function SHALL reverter com `"Invalid tier"`
3. WHEN `accessAggregatedData(bytes32 keyHash)` é chamado com `keyHash == tierKeys[1]`, THE function SHALL retornar `true` — acesso a dados agregados
4. WHEN `accessAggregatedData` é chamado com keyHash incorreto, THE function SHALL reverter com `"Tier 1 key required"`
5. WHEN `requestJudicialDecryption(bytes32 keyHash, bytes32 txHash)` é chamado com `keyHash == tierKeys[2]` e `txHash != bytes32(0)`, THE function SHALL retornar `true`
6. WHEN `requestJudicialDecryption` é chamado com keyHash incorreto, THE function SHALL reverter com `"Tier 2 judicial key required"`
7. THE `ViewKeysModule` SHALL armazenar apenas hashes de chaves — nunca as chaves em texto claro

### Requirement 4: PRMLite — Dashboard de Compliance Read-Only

**User Story:** Como um auditor regulatório, quero um dashboard de compliance que expõe apenas métricas agregadas, para que o monitoramento seja possível sem expor dados individuais de transações.

#### Acceptance Criteria

1. WHEN `logTransaction(bytes32 _txHash, bool _eligible, uint256 _volume)` é chamado pelo owner, THE function SHALL adicionar um `Log` ao array `complianceLogs` e incrementar `aggregatedVolume`
2. THE struct `Log` SHALL conter: `bytes32 txHash`, `uint256 timestamp`, `bool eligible`, `uint256 volume`
3. WHEN `getMetrics()` é chamado, THE function SHALL retornar `(uint256 totalLogs, uint256 totalVol)` — apenas agregados
4. THE `complianceLogs` SHALL ser append-only — sem função de update ou delete
5. THE `PRMLite` SHALL expor apenas `getMetrics()` para leitura pública — `complianceLogs` é público mas requer índice
6. WHEN `logTransaction` é chamado por não-owner, THE function SHALL reverter com `"Not owner"`

### Requirement 5: Testes de Integração Fase 2

**User Story:** Como um engenheiro de qualidade, quero testes de integração cobrindo todos os caminhos críticos da camada de privacidade, para que o sistema seja validado end-to-end antes do deploy.

#### Acceptance Criteria

1. THE `setUp()` SHALL deployar `ComplianceGateMock`, `ViewKeysModule`, `PRMLite` e `ZKRLAMM` com configurações determinísticas, e registrar Tier 1 e Tier 2 keys
2. `test_Tier1AccessSuccess`: `accessAggregatedData(tier1Key)` deve retornar `true`
3. `test_Tier2JudicialDecryption`: `requestJudicialDecryption(tier2Key, txHash)` deve retornar `true`
4. `test_RevertInvalidProof`: `swap` com proof inválido deve reverter com `"Invalid range proof"` — validado via stub que rejeita proofs específicos
5. `test_SlippageProtection`: `swap` com `minAmountOut = 999_999 * 1e18` deve reverter com `"Slippage exceeded 1%"`
6. `test_Invariant_PrivacyPreserved`: `PRMLite.getMetrics()` deve retornar apenas agregados — nunca dados individuais
7. WHEN `forge test --match-contract Phase2IntegrationTest` é executado, THE suite SHALL passar 100%

### Requirement 6: Stub de Verificação de Privacidade

**User Story:** Como um engenheiro de testes, quero um stub de `IZKPrivacyVerifier` que simula verificação de range proofs para testes de integração, para que os testes funcionem sem o verificador ZK real.

#### Acceptance Criteria

1. THE stub SHALL implementar `IZKPrivacyVerifier` com lógica determinística para testes
2. WHEN `verifyRangeProof(proof, commitment)` é chamado com `commitment == validCommit`, THE stub SHALL retornar `true`
3. WHEN `verifyRangeProof` é chamado com `commitment != validCommit`, THE stub SHALL retornar `false`
4. THE stub SHALL ser usado apenas em testes — nunca em produção
5. THE `ZKRLAMM` constructor SHALL aceitar `address _privacyVerifier` para injeção do stub em testes

---

## Property-Based Testing Acceptance Criteria

### PBT1: Invariante de Privacidade — Zero Dados Sensíveis On-Chain

**Property:** Nenhum montante real ou endereço de usuário deve ser emitido em eventos ou armazenado em storage — apenas compromissos `bytes32`.

**Formal Definition:**
```
FOR ALL swap operations:
  event Swap emits only (bytes32, bytes32, uint256 amountOut, uint256 fee)
  storage contains only (reserveA, reserveB, feeBps, owner, addresses of dependencies)
```

**Rationale:** Garante que a privacidade dos traders é preservada on-chain.

**Test Strategy:** Inspeção de eventos emitidos + verificação de storage slots.

---

### PBT2: Invariante de Compliance Pré-Swap

**Property:** Para qualquer swap, compliance e range proof são verificados antes de qualquer modificação de estado.

**Formal Definition:**
```
FOR ALL swap(senderCommit, recipientCommit, proof, minOut, signer):
  IF !isEligible(signer) THEN revert (sem modificação de estado)
  IF !verifyRangeProof(proof, senderCommit) THEN revert (sem modificação de estado)
```

**Rationale:** Garante que o padrão Checks-Effects-Interactions é respeitado.

**Test Strategy:** Fuzz test verificando que estado não muda em swaps revertidos.

---

### PBT3: Invariante de View Keys — Acesso Hierárquico

**Property:** Tier 1 key só acessa dados agregados; Tier 2 key só acessa descriptografia judicial.

**Formal Definition:**
```
FOR ALL keyHash:
  accessAggregatedData(keyHash) succeeds ⟺ keyHash == tierKeys[1]
  requestJudicialDecryption(keyHash, txHash) succeeds ⟺ keyHash == tierKeys[2]
```

**Rationale:** Garante que o acesso regulatório é estritamente hierárquico.

**Test Strategy:** Fuzz test com hashes aleatórios verificando reversão para keys incorretas.

---

### PBT4: Invariante PRMLite — Apenas Agregados Públicos

**Property:** `getMetrics()` retorna apenas contagem e volume total — nunca dados individuais de transações.

**Formal Definition:**
```
FOR ALL sequences of logTransaction:
  getMetrics() returns (count, totalVolume)
  count == number of logTransaction calls
  totalVolume == sum of all _volume parameters
```

**Rationale:** Garante que o PRMLite não vaza dados individuais via interface pública.

**Test Strategy:** Fuzz test com sequências aleatórias de `logTransaction` verificando agregados.

---

## Non-Functional Requirements

### Performance

- **Gas `swap` com privacidade**: ≤ 120.000 gas (compliance + range proof + CPMM + evento)
- **Gas `verifyRangeProof` stub**: ≤ 5.000 gas (comparação simples)
- **Gas `accessAggregatedData`**: ≤ 3.000 gas (SLOAD único)
- **Latência de geração de prova off-chain**: ≤ 1 segundo (prover simulado)

### Security

- **Compliance Pré-Swap**: Verificado antes de qualquer cálculo — fail fast
- **Range Proof Pré-State**: Verificado antes de atualizar reservas — Checks-Effects-Interactions
- **View Keys como Hashes**: Apenas hashes armazenados on-chain — chaves reais off-chain
- **Stub Intercambiável**: `IZKPrivacyVerifier` como única dependência — migração sem redeploy

### Privacy

- **Compromissos Pedersen**: Montantes ocultados via `bytes32` — valores reais off-chain
- **Eventos Privados**: `Swap` emite apenas `bytes32` para remetente/destinatário
- **PRMLite Agregado**: Apenas volumes totais públicos — sem dados individuais

### Compliance LEAP

- **Art. 10/11**: Contratos compilados, testes passando, PRM-Lite operacional
- **Art. 14**: Métricas de sigilo e slippage disponíveis para apresentação ao GAP
- **Art. 27**: Marco de 60 dias com protótipo funcional de camada de privacidade

---

## Mapeamento LEAP — Arts. 10, 11, 14 e 27

| Entregável LEAP | Implementação | Validação |
|---|---|---|
| Contratos de privacidade compilados | `ZKRLAMM`, `ViewKeysModule`, `PRMLite` | `forge build` sem erros |
| Testes de integração passando | `Phase2IntegrationTest` (5 testes) | `forge test --match-contract Phase2IntegrationTest` 100% |
| Compliance hook ativo sem expor dados | `require(isEligible)` + evento com `bytes32` | `test_Invariant_PrivacyPreserved` |
| View keys operacionais | Tier 1 + Tier 2 registrados e testados | `test_Tier1AccessSuccess`, `test_Tier2JudicialDecryption` |
| Slippage ≤ 1% com privacidade ativa | `require(amountOut >= minAmountOut)` | `test_SlippageProtection` |
| PRM-Lite operacional | `PRMLite.getMetrics()` com agregados | `test_Invariant_PrivacyPreserved` |

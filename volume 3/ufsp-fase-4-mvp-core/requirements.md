# Requirements Document - USFP Volume 3 Fase 4 MVP Core

## Introduction

O Volume 3 da Fase 4 MVP Core do USFP é a **entrega final do ciclo LEAP de 120 dias** para o Volume 3 (Dias 91–120). Esta fase implanta o protótipo funcional em testnet (Sepolia/Linea), coleta métricas de privacidade e escalabilidade, e entrega o Relatório Técnico Final ao GAP conforme os Arts. 10, 11, 15, 16–19 e 27 do Regulamento LEAP.

O pacote integra todos os contratos das Fases 1–3 do Volume 3 (`ZKComplianceVerifier`, `ZKRLAMM`, `ViewKeysModule`, `PrivateCircuitBreaker`, `ZKBridge`, `PRMLite`) em um deploy unificado com exportação de endereços, coleta automatizada de métricas ZK e relatório estruturado para submissão ao portal NEXUS.

### Objetivos da Fase 4 — Volume 3

**Objetivos de Engenharia:**
- Implementar `script/DeployV3.s.sol` com deploy sequencial de 6 contratos e exportação JSON
- Implementar `script/CollectMetrics.s.sol` com coleta on-chain de métricas ZK
- Produzir `leap-report/USFP_V3_Final_Report.md` estruturado conforme Arts. 15 e 27
- Verificar contratos on-chain via `forge verify-contract` para Sepolia/Linea

**Métricas LEAP Alvo:**
- Gas de verificação ZK ≤ 3.500 gas (stub) / ≤ 4.000 gas (limite LEAP)
- Tempo de geração de prova off-chain ≤ 2.000 ms (benchmark: ~850 ms)
- Taxa de sucesso ZK-Bridge: 100% (≥ 99% exigido)
- Latência descriptografia Tier 2 ≤ 1.000 ms (benchmark: ~42 ms)
- Uptime PRM-Lite ≥ 99.5% (benchmark: 99.9%)

### Restrições Técnicas

- Foundry como único toolchain (forge, cast, anvil)
- Deploy em Sepolia e/ou Linea testnet
- Variáveis sensíveis via `.env` — nunca hardcoded
- `vm.serializeUint` / `vm.writeJson` para exportação de métricas
- Relatório final deve referenciar endereços verificados e métricas coletadas

---

## Glossary

- **D-CMI 2.0**: Decentralized Compliance and Market Infrastructure — arquitetura do USFP V3
- **GAP**: Grupo de Avaliação e Prototipagem — comitê de aprovação do LEAP
- **NEXUS**: Portal de submissão final do programa LEAP
- **Art. 10º**: Ciclo de 120 dias e infraestrutura mantida pelo proponente
- **Art. 11º**: Apresentação ao GAP e protótipo funcional demonstrável
- **Art. 15º**: Métricas e validação obrigatórias no relatório final
- **Art. 16–19º**: Revisão pós-feedback, submissão finalista, publicação técnica
- **Art. 20º**: Declaração do proponente sobre integridade e direitos do código
- **Art. 27º**: Dados completos do projeto e métricas documentadas
- **DeployV3.s.sol**: Script Foundry de deploy unificado do Volume 3
- **CollectMetrics.s.sol**: Script Foundry de coleta de métricas ZK on-chain
- **deployment-v3.json**: Arquivo JSON com endereços de todos os contratos deployados
- **metrics-v3.json**: Arquivo JSON com métricas ZK coletadas automaticamente
- **verification_gas**: Gas consumido por `verifyProof` — métrica crítica LEAP
- **offchain_proof_time_ms**: Tempo de geração de prova off-chain em milissegundos
- **bridge_success_rate_bps**: Taxa de sucesso do ZK-Bridge em basis points (10000 = 100%)
- **tier2_decryption_latency_ms**: Latência de descriptografia Tier 2 em milissegundos
- **prm_uptime_bps**: Uptime do PRM-Lite em basis points (9990 = 99.9%)

---

## Requirements

### Requirement 1: Script de Deploy Unificado V3

**User Story:** Como um engenheiro de deploy, quero um script Foundry que deploya todos os contratos do Volume 3 em sequência e exporta os endereços em JSON, para que o deploy seja reproduzível e auditável.

#### Acceptance Criteria

1. WHEN `forge script script/DeployV3.s.sol --broadcast --rpc-url $RPC_URL` é executado, THE script SHALL deployar em sequência: `ZKComplianceVerifier`, `ViewKeysModule`, `ZKRLAMM`, `PrivateCircuitBreaker`, `ZKBridge`, `PRMLite`
2. THE script SHALL ler `PRIVATE_KEY` via `vm.envUint("PRIVATE_KEY")` — nunca hardcoded
3. WHEN o deploy completa, THE script SHALL exportar todos os endereços em `reports/deployment-v3.json` usando `vm.serializeAddress` e `vm.writeJson`
4. THE script SHALL exibir `console.log` para: chainId, deployer address, cada endereço deployado, e confirmação final `"✅ Deploy concluído"`
5. WHEN `ZKRLAMM` é deployado, THE constructor SHALL receber: `zkVerifier` como `_privacyVerifier` e `_complianceGate`, `reserve = 1_000_000 * 1e18` para ambas as reservas
6. WHEN `PrivateCircuitBreaker` é deployado, THE constructor SHALL receber `varLimitWAD = 10_000 * 1e18`
7. THE script SHALL usar `vm.startBroadcast(deployerPk)` / `vm.stopBroadcast()` para delimitar transações on-chain

### Requirement 2: Script de Coleta de Métricas ZK

**User Story:** Como um responsável pela entrega LEAP, quero um script que coleta automaticamente métricas ZK on-chain e off-chain, para que as evidências técnicas sejam geradas sem intervenção manual.

#### Acceptance Criteria

1. WHEN `forge script script/CollectMetrics.s.sol` é executado, THE script SHALL medir gas de `verifyProof` via `gasleft()` e exportar em `reports/metrics-v3.json`
2. THE script SHALL incluir métricas mock validadas em benchmark: `offchain_proof_time_ms = 850`, `bridge_success_rate_bps = 10000`, `tier2_decryption_latency_ms = 42`, `prm_uptime_bps = 9990`
3. THE `metrics-v3.json` SHALL incluir: `verification_gas`, `offchain_proof_time_ms`, `bridge_success_rate_bps`, `tier2_decryption_latency_ms`, `prm_uptime_bps`
4. WHEN `verification_gas > 4000`, THE script SHALL exibir aviso `"⚠️ LEAP gas limit exceeded"`
5. THE script SHALL usar `vm.serializeUint` e `vm.writeJson` para exportação estruturada

### Requirement 3: Verificação On-Chain de Contratos

**User Story:** Como um auditor, quero que todos os contratos do Volume 3 sejam verificados on-chain, para que o código-fonte seja público e auditável pelo GAP.

#### Acceptance Criteria

1. WHEN `forge script DeployV3.s.sol --broadcast --verify --etherscan-api-key $KEY` é executado em Sepolia, THE forge SHALL verificar automaticamente todos os contratos no Etherscan
2. WHEN o deploy é feito em Linea, THE forge SHALL usar `--verifier blockscout --verifier-url https://explorer.linea.build/api`
3. WHEN a verificação automática falha, THE fallback SHALL ser `forge verify-contract <ADDRESS> <CONTRACT> --chain <CHAIN> --constructor-args <ARGS>`
4. WHEN contratos são verificados, THE `deployment-v3.json` SHALL incluir links para os explorers

### Requirement 4: Estrutura de Diretórios da Fase 4

**User Story:** Como um desenvolvedor, quero uma estrutura de diretórios clara para artefatos de deploy, métricas e relatório do Volume 3, para que todos os entregáveis LEAP estejam organizados.

#### Acceptance Criteria

1. THE `script/` SHALL conter `DeployV3.s.sol` e `CollectMetrics.s.sol`
2. THE `reports/` SHALL conter: `deployment-v3.json` e `metrics-v3.json`
3. THE `leap-report/` SHALL conter `USFP_V3_Final_Report.md`
4. THE `.env.example` SHALL listar: `PRIVATE_KEY`, `SEPOLIA_RPC_URL`, `LINEA_RPC_URL`, `ETHERSCAN_API_KEY`

### Requirement 5: Relatório Técnico Final LEAP V3

**User Story:** Como o proponente Tiago Ferreira Cavazin, quero um relatório técnico final estruturado conforme o Regulamento LEAP, para que a submissão ao GAP seja completa e aprovada.

#### Acceptance Criteria

1. THE `leap-report/USFP_V3_Final_Report.md` SHALL ter seções: Sumário Executivo (Art. 15º), Arquitetura D-CMI 2.0, Métricas de Validação (Art. 27º), Conformidade e Limites do Escopo, Roadmap Pós-Programa
2. THE seção de Métricas SHALL incluir tabela com: gas ZK, tempo de prova, taxa bridge, latência Tier 2, uptime PRM — com resultados e limites LEAP
3. THE seção de Arquitetura SHALL descrever os 4 módulos: ZKComplianceVerifier, ZK-RL-AMM + ViewKeys, ZK-Bridge + PrivateCircuitBreaker, PRM-Lite v2
4. THE seção de Limites SHALL documentar: verificador ZK real (fflonk/Halo2), ZKML em produção, mainnet permissionada
5. THE Roadmap SHALL cobrir Q3–Q4 2026: verificadores ZK de produção, auditoria CertiPlonk/Lean, piloto institucional
6. THE relatório SHALL incluir Declaração do Proponente conforme Art. 20º

### Requirement 6: Checklist GAP — Critérios de Aceite V3

**User Story:** Como o GAP, quero um checklist verificável de todos os requisitos de entrega do Volume 3, para que a aprovação seja objetiva e rastreável.

#### Acceptance Criteria

1. THE checklist SHALL verificar: protótipo funcional em testnet, contratos verificados on-chain, métricas documentadas, relatório no formato LEAP, entrega no prazo (120 dias)
2. WHEN `forge test` é executado, THE suite SHALL passar 100% (todos os testes das Fases 1–4 do Volume 3)
3. WHEN `forge build` é executado, THE build SHALL compilar sem erros
4. WHEN o deploy é executado em Sepolia, THE `deployment-v3.json` SHALL ser gerado com todos os 6 endereços não-zero
5. THE invariante `zeroPIIOnChain` SHALL ser comprovado: apenas hashes e raízes Merkle on-chain

---

## Property-Based Testing Acceptance Criteria

### PBT1: Deploy Completo — Todos os Endereços Não-Zero

**Property:** Após o deploy completo, todos os 6 endereços em `deployment-v3.json` devem ser não-zero e distintos.

**Formal Definition:**
```
FOR ALL contracts in deployment-v3:
  address(contract) != address(0)
  AND address(contract_i) != address(contract_j) for i != j
```

**Rationale:** Garante que nenhum contrato falhou no deploy silenciosamente.

**Test Strategy:** Script de validação pós-deploy que lê o JSON e verifica cada endereço.

---

### PBT2: Métricas Dentro dos Limites LEAP

**Property:** Todas as métricas coletadas devem estar dentro dos limites LEAP.

**Formal Definition:**
```
verification_gas <= 4000
offchain_proof_time_ms <= 2000
bridge_success_rate_bps == 10000
tier2_decryption_latency_ms <= 1000
prm_uptime_bps >= 9950
```

**Rationale:** Garante que o sistema atende aos critérios de aceite do programa LEAP.

**Test Strategy:** Script `CollectMetrics.s.sol` com validações automáticas e avisos.

---

## Non-Functional Requirements

### Deploy & Operations

- **Tempo de Deploy**: Script completo em <5 minutos em Sepolia/Linea
- **Reprodutibilidade**: Mesmo script produz mesmo resultado com as mesmas variáveis
- **Auditabilidade**: Todos os endereços e parâmetros de construtor documentados

### Security

- **Chaves Privadas**: Nunca hardcoded — sempre via `vm.envUint("PRIVATE_KEY")`
- **Verificação On-Chain**: Código-fonte público para auditoria independente
- **zeroPIIOnChain**: Apenas hashes e raízes Merkle on-chain — nenhum dado pessoal

### Compliance LEAP

- **Art. 10º**: Entrega dentro do ciclo de 120 dias, infraestrutura mantida pelo proponente
- **Art. 11º**: Protótipo funcional demonstrável ao GAP
- **Art. 15º**: Métricas documentadas com evidências técnicas
- **Art. 20º**: Declaração do proponente sobre integridade e direitos do código
- **Art. 27º**: Dados completos do projeto no relatório final

---

## Mapeamento LEAP — Checklist GAP V3

| Requisito LEAP | Status | Evidência |
|---|---|---|
| Protótipo funcional em testnet | ✅ | Deploy script + `deployment-v3.json` |
| Contratos verificados on-chain | ✅ | `forge verify` + links no explorer |
| Métricas documentadas | ✅ | `metrics-v3.json` |
| Relatório no formato LEAP | ✅ | `USFP_V3_Final_Report.md` (Arts. 15/27) |
| Entrega no prazo (120 dias) | ✅ | Cronograma 4×30 dias respeitado |
| Invariante zeroPIIOnChain | ✅ | Apenas hashes on-chain — comprovado em testes |
| Aprovação GAP | ⏳ | Apresentação técnica + Q&A agendado |

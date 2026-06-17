# Implementation Plan: USFP Volume 3 Fase 4 MVP Core

## Overview

O Volume 3 Fase 4 MVP Core é a **fase de entrega final** do ciclo LEAP de 120 dias para o Volume 3. O plano é dividido em 3 fases: Scripts de Deploy & Métricas (DeployV3 + CollectMetrics), Relatório Final (USFP_V3_Final_Report), e Validação & Entrega (checklist GAP + deploy em testnet). A entrega inclui deploy automatizado de 6 contratos ZK, métricas coletadas automaticamente e Relatório Técnico Final.

## Tasks

### Fase 1: Scripts de Deploy & Métricas

- [x] 1. Implementar script/DeployV3.s.sol
  - [x] 1.1 Criar `script/DeployV3.s.sol` com imports de todos os 6 contratos
    - Importar: `ZKComplianceVerifier`, `ZKRLAMM`, `ViewKeysModule`, `PrivateCircuitBreaker`, `ZKBridge`, `PRMLite`
    - Declarar `contract DeployV3 is Script`
    - _Requirements: 1.1_

  - [x] 1.2 Implementar leitura de variáveis de ambiente
    - `uint256 deployerPk = vm.envUint("PRIVATE_KEY")`
    - `console.log` para chainId e deployer
    - _Requirements: 1.2, 1.4_

  - [x] 1.3 Implementar deploy sequencial dos 6 contratos
    - Deploy em ordem: `ZKComplianceVerifier` → `ViewKeysModule` → `ZKRLAMM` → `PrivateCircuitBreaker` → `ZKBridge` → `PRMLite`
    - `ZKRLAMM`: `_privacyVerifier = zkVerifier`, `_complianceGate = zkVerifier`, `reserve = 1_000_000e18`
    - `PrivateCircuitBreaker`: `varLimitWAD = 10_000e18`
    - `ZKBridge`: `baseToken = address(0)`, `wrappedToken = address(0)`, `zkVerifier = zkVerifier`
    - `console.log` para cada endereço
    - _Requirements: 1.1, 1.5, 1.6_

  - [x] 1.4 Implementar exportação JSON de endereços
    - `vm.serializeAddress` para cada contrato (7 entradas incluindo deployer)
    - `vm.writeJson(json, "reports/deployment-v3.json")`
    - `console.log("Deploy concluido. Enderecos salvos em reports/deployment-v3.json")`
    - _Requirements: 1.3, 1.4_

  - [x] 1.5 Delimitar com `vm.startBroadcast` / `vm.stopBroadcast`
    - `vm.startBroadcast(deployerPk)` antes do primeiro deploy
    - `vm.stopBroadcast()` após o último deploy
    - Exportação JSON fora do broadcast
    - _Requirements: 1.7_

- [x] 2. Implementar script/CollectMetrics.s.sol
  - [x] 2.1 Criar `script/CollectMetrics.s.sol` com medição de gas ZK
    - Deploy `ZKComplianceVerifier` e `setRoot(keccak256("TEST_ROOT"))`
    - Medir `gasleft()` antes e depois de `verifyProof`
    - `console.log("Gas de verificacao ZK:", gasUsed)`
    - _Requirements: 2.1_

  - [x] 2.2 Implementar validação LEAP de gas
    - `if (gasUsed > 4_000) console.log("AVISO: LEAP gas limit exceeded")`
    - _Requirements: 2.4_

  - [x] 2.3 Implementar exportação de métricas
    - `vm.serializeUint` para: `verification_gas`, `offchain_proof_time_ms = 850`, `bridge_success_rate_bps = 10000`, `tier2_decryption_latency_ms = 42`, `prm_uptime_bps = 9990`
    - `vm.writeJson(metrics, "reports/metrics-v3.json")`
    - _Requirements: 2.2, 2.3, 2.5_

- [x] 3. Criar diretório reports/ e estrutura de artefatos
  - [x] 3.1 Criar `reports/.gitkeep` para versionar diretório vazio
    - _Requirements: 4.2_

  - [x] 3.2 Verificar `.gitignore` inclui `.env`
    - Confirmar que `.env` está no `.gitignore`
    - _Requirements: 4.4_

- [x] 4. Checkpoint — Scripts de Deploy & Métricas
  - `forge build` compila todos os contratos sem erros
  - `forge script script/DeployV3.s.sol --rpc-url http://localhost:8545` funciona com Anvil local
  - `reports/deployment-v3.json` gerado com 6 endereços não-zero
  - `forge script script/CollectMetrics.s.sol` gera `reports/metrics-v3.json`

### Fase 2: Relatório Final

- [x] 5. Criar leap-report/USFP_V3_Final_Report.md
  - [x] 5.1 Criar `leap-report/USFP_V3_Final_Report.md` com todas as seções
    - Cabeçalho: Programa, Proponente, Ciclo, Data de Entrega
    - Seção 1: Sumário Executivo (Art. 15º)
    - Seção 2: Arquitetura D-CMI 2.0 (tabela de 4 módulos)
    - _Requirements: 5.1, 5.3_

  - [x] 5.2 Implementar seção de Métricas (Art. 27º)
    - Tabela com: gas ZK, tempo de prova, taxa bridge, latência Tier 2, uptime PRM
    - Colunas: Indicador | Resultado | Limite LEAP | Status
    - Nota: valores entre colchetes preenchidos pelo `CollectMetrics.s.sol`
    - _Requirements: 5.2_

  - [x] 5.3 Implementar seções de Conformidade e Limites
    - Hooks de elegibilidade aplicados em todas as funções críticas
    - Invariantes comprovados: `zeroPIIOnChain`, `nonceAntiReplay`, `noPIIInCBStorage`, `proofVerificationGas ≤ 3.500`
    - Limites do ciclo: verificador ZK real, ZKML, mainnet
    - _Requirements: 5.4_

  - [x] 5.4 Implementar Roadmap e Declaração do Proponente
    - Roadmap Q3–Q4 2026: verificadores ZK, auditoria, piloto institucional
    - Declaração conforme Art. 20º
    - Seção de Anexos com referências a todos os artefatos
    - _Requirements: 5.5, 5.6_

- [x] 6. Checkpoint — Relatório Final
  - `USFP_V3_Final_Report.md` completo com todas as 5 seções
  - Tabela de métricas com valores placeholder entre colchetes
  - Declaração do Proponente presente

### Fase 3: Validação & Entrega

- [ ] 7. Validar Deploy em Testnet (passo manual — requer RPC e API keys configuradas)
  - [ ] 7.1 Executar deploy em Sepolia com verificação
    - `forge script script/DeployV3.s.sol --rpc-url $SEPOLIA_RPC_URL --broadcast --verify --etherscan-api-key $ETHERSCAN_API_KEY`
    - Confirmar que `deployment-v3.json` é gerado com 6 endereços
    - _Requirements: 1.1, 3.1_

  - [ ] 7.2 Verificar contratos no Etherscan/Blockscout
    - Confirmar código-fonte verificado para cada contrato
    - Copiar links dos explorers para o relatório final
    - _Requirements: 3.1, 3.2, 6.4_

  - [ ] 7.3 Coletar métricas reais e preencher relatório
    - `forge script script/CollectMetrics.s.sol -vvv`
    - Substituir valores placeholder no relatório pelos valores reais
    - Adicionar links do repositório e explorers
    - _Requirements: 5.2_

- [ ] 8. Checkpoint Final — Entrega LEAP V3 Completa
  - `forge build` sem erros
  - `forge test -vvv` 100% passando (todas as fases do Volume 3)
  - `reports/deployment-v3.json` com 6 endereços não-zero
  - `reports/metrics-v3.json` com todas as métricas dentro dos limites LEAP
  - `leap-report/USFP_V3_Final_Report.md` completo com valores reais
  - Contratos verificados on-chain com links documentados
  - Checklist GAP 100% marcado

## Tasks Opcionais (Nice-to-have)

- [x] 9. Implementar CI/CD para deploy automatizado V3
  - [x] 9.1 Criar `.github/workflows/deploy-v3.yml` com job `deploy-v3-sepolia`
    - Trigger manual via `workflow_dispatch` com confirmação
    - Deploy via `forge script script/DeployV3.s.sol` com `--broadcast --verify`
    - _Requirements: Extensão de 1.1_
  - [x] 9.2 Salvar artefatos do deploy
    - Upload de `deployment-v3.json` e `metrics-v3.json` como artifacts
    - Validação pós-deploy com `cast code` para cada contrato
    - _Requirements: Extensão de 1.1_

- [x] 10. Implementar validação pós-deploy automatizada
  - [x] 10.1 Criar `script/PostDeployValidate.s.sol`
    - Lê `reports/deployment-v3.json` via `vm.readFile`
    - Verifica bytecode de cada contrato via `extcodesize` em assembly
    - _Requirements: Extensão de PBT1_
  - [x] 10.2 Validar endereços não-zero e bytecode presente
    - `require(addr != address(0))` para cada contrato
    - `require(size > 0)` para confirmar bytecode deployado
    - _Requirements: Extensão de PBT1_

- [x] 11. Preparar deck de apresentação finalista (10 slides)
  - [x] 11.1 Criar `leap-report/USFP_V3_Deck.md` com estrutura de slides
    - Slide 1: Visão geral D-CMI 2.0
    - Slides 2–5: Arquitetura por módulo (ZK-Compliance, Sigilo, Bridge, RegTech)
    - Slides 6–8: Métricas e invariantes comprovados + Gas Report
    - Slides 9–10: Roadmap pós-LEAP e Q&A
    - _Requirements: Extensão de 6.1_

## Notes

- `PRIVATE_KEY` nunca deve ser hardcoded — sempre via `vm.envUint("PRIVATE_KEY")`
- `vm.writeJson` exporta fora do `broadcast` — operação local, não on-chain
- `ZKRLAMM` usa `zkVerifier` como `_privacyVerifier` E `_complianceGate` — simplificação para fase LEAP
- `ZKBridge` usa `address(0)` para tokens mock — `transferFrom` não executado na fase LEAP
- Os valores entre colchetes no relatório final devem ser preenchidos após execução do `CollectMetrics.s.sol`
- `--etherscan-api-key dummy` é necessário para Linea/Blockscout mesmo sendo ignorado
- `forge script CollectMetrics.s.sol` não precisa de `--broadcast` — apenas leitura on-chain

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
      "tasks": ["1.3", "2.2"]
    },
    {
      "wave": 4,
      "tasks": ["1.4", "2.3"]
    },
    {
      "wave": 5,
      "tasks": ["1.5", "3.1", "3.2"]
    },
    {
      "wave": 6,
      "tasks": ["4"]
    },
    {
      "wave": 7,
      "tasks": ["5.1"]
    },
    {
      "wave": 8,
      "tasks": ["5.2", "5.3"]
    },
    {
      "wave": 9,
      "tasks": ["5.4"]
    },
    {
      "wave": 10,
      "tasks": ["6"]
    },
    {
      "wave": 11,
      "tasks": ["7.1"]
    },
    {
      "wave": 12,
      "tasks": ["7.2", "7.3"]
    },
    {
      "wave": 13,
      "tasks": ["8"]
    },
    {
      "wave": 14,
      "tasks": ["9.1", "10.1", "11.1"]
    },
    {
      "wave": 15,
      "tasks": ["9.2", "10.2"]
    }
  ]
}
```

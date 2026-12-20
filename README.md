# Runtime CBOM & PQC Auditor

> Ferramenta leve de auditoria criptográfica em tempo real (*Runtime CBOM*) e deteção de *cryptographic drift* para preparação pós-quântica (PQC) em infraestruturas híbridas.

## O Problema

A maioria das ferramentas acessíveis de inventário criptográfico limita-se à análise estática de código-fonte. Na prática, as equipas de operações e segurança continuam sem visibilidade sobre o que os servidores, *proxies* e serviços internos estão **efetivamente a negociar em produção** — seja TLS antigo, chaves SSH fracas ou regressões silenciosas após atualizações.

Este projeto inspeciona ativos vivos em rede e nos *hosts*, avalia a sua prontidão face às normas do **NIST (FIPS 203 / ML-KEM, FIPS 204 / ML-DSA)**, mapeia riscos para conformidade europeia (**DORA** e **NIS2**) e exporta inventários padronizados no formato **CycloneDX CBOM (JSON)**.

## Estado do Projeto

- [x] **Sprint 0:** Estrutura do monorepo, ADR-001 e planeamento
- [ ] **Marco 1 (MVP):** Sonda ativa TLS/SSH em Go, laboratório Docker, políticas YAML, exportação `cbom.json` e CI/CD seguro (Trivy, Semgrep, Gosec, Cosign)
- [ ] **Marco 2:** Persistência em PostgreSQL, deteção de *drift*, HashiCorp Vault (PKI/segredos) e observabilidade (OpenTelemetry + ELK/Zabbix)
- [ ] **Marco 3:** Agentes locais Linux e Windows/AD, automação de remediação (Windmill + Ansible/PowerShell) e GitOps (Argo CD + Kyverno)

## Arquitetura Planeada

```text
Alvos (TLS / SSH / Hosts)
         │
         ▼
[ Sonda Ativa Go ] ──► [ Motor de Políticas YAML ] ──► [ CycloneDX CBOM (JSON) ]
         │                        │
         ▼                        ▼
[ PostgreSQL (Drift) ]    [ Alertas / Observabilidade (ELK / Zabbix) ]
                                  │
                                  ▼
                    [ Windmill (Aprovação) + Ansible / PowerShell ]

## Estrutura do Repositório
.
├── cmd/auditor/       # Ponto de entrada da CLI (scan, diff)
├── internal/
│   ├── probe/         # Sondas ativas de rede (TLS/PQC, SSH)
│   ├── evaluator/     # Avaliação contra políticas YAML
│   ├── cbom/          # Serializador CycloneDX CBOM (JSON)
│   ├── drift/         # Comparação histórica de snapshots
│   └── storage/       # Persistência em PostgreSQL
├── policies/          # Regras declarativas (NIST PQC, DORA/NIS2)
├── agents/            # Coletores locais (Linux e Windows/AD)
├── lab/               # Ambiente Docker Compose com alvos de teste
└── docs/adr/          # Architecture Decision Records

Início Rápido (Laboratório Local)

(Em desenvolvimento — atualizado no Marco 1)

# 1. Subir os alvos de teste (TLS clássico RSA, TLS híbrido PQC, SSH legado)
docker compose -f lab/docker-compose.yml up -d

# 2. Executar o scan e gerar o relatório CBOM
go run ./cmd/auditor scan \
  --targets lab/targets.yaml \
  --policy policies/nist-pqc-baseline.yaml \
  --out cbom.json

Códigos de Saída (CI/CD)

    0 — Todos os alvos cumprem a política definida.

    1 — Detetada pelo menos uma violação crítica na política.

    2 — Erro de configuração, rede ou execução.

Decisões Arquiteturais

    ADR-001: Adoção de Go para o Motor Central e CycloneDX CBOM como Formato de Saída

Licença
Por definir.
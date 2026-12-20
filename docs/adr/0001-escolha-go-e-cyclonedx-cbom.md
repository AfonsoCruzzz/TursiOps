# ADR-001: Adoção de Go para o Motor Central e CycloneDX CBOM como Formato de Saída

- **Estado:** Aceite
- **Data:** 2026-12-20

## Contexto
O projeto necessita de um motor de linha de comandos (CLI) e de sondas ativas de rede capazes de inspecionar *handshakes* TLS e SSH em produção, avaliar a prontidão pós-quântica (PQC) contra normas do NIST (FIPS 203/204) e exportar inventários criptográficos consumíveis por pipelines de CI/CD e ferramentas de observabilidade.

A solução deve ter baixo consumo de memória, execução concorrente eficiente, distribuição simples em ambientes heterogéneos (incluindo contentores mínimos e arquitetura ARM64) e conformidade com padrões abertos exigidos em auditorias europeias (DORA/NIS2).

## Decisão
1. **Linguagem do motor central e CLI:** Utilizar **Go** para implementar as sondas de rede, o avaliador de políticas YAML e a interface CLI.
2. **Formato de saída:** Adotar a especificação **CycloneDX CBOM (v1.6+)** serializada primariamente em **JSON** como contrato de saída dos relatórios de auditoria.

### Justificação Técnica
- **Go:** Compila para um único binário estático sem dependências externas de *runtime*, facilitando o *deploy* em pipelines CI/CD e máquinas remotas. Oferece concorrência nativa leve (*goroutines*) adequada a *scans* paralelos de rede e inclui suporte nativo para troca de chaves híbrida pós-quântica (ML-KEM) na biblioteca padrão `crypto/tls`, eliminando a dependência de *wrappers* externos frágeis.
- **CycloneDX CBOM (JSON):** É o padrão aberto de referência da OWASP para modelação nativa de ativos criptográficos (algoritmos, chaves, certificados e protocolos), garantindo interoperabilidade direta com plataformas de gestão de risco e validação formal contra um *schema* JSON oficial.

## Alternativas Consideradas
- **Java 21 / Spring Boot:** Forte ecossistema empresarial, mas exige JVM no ambiente de execução, consome significativamente mais memória em repouso e apresenta tempos de arranque piores para uma CLI efémera em pipelines CI/CD.
- **Python:** Rápido para prototipagem, mas depende da versão do OpenSSL instalada no sistema operativo anfitrião para negociar PQC, dificultando a reprodutibilidade entre máquinas.
- **JSON proprietário (esquema próprio):** Mais simples de implementar inicialmente, mas sem interoperabilidade com ferramentas existentes nem validade formal perante equipas de auditoria.

## Consequências
**Positivas:**
- Distribuição trivial do binário para Linux (`amd64`/`arm64`), macOS e Windows.
- Alta performance e previsibilidade em *scans* concorrentes com baixo consumo de recursos.
- Relatórios prontos a serem validados automaticamente e integrados em fluxos DevSecOps.

**Negativas / Trade-offs:**
- O *schema* do CycloneDX CBOM é verboso e rígido, aumentando o esforço inicial de serialização e mapeamento de metadados (como OIDs de algoritmos).
- A inspeção profunda de extensões TLS de baixo nível pode exigir ir além das abstrações padrão de `crypto/tls` em fases futuras.
- A utilização de Go no núcleo obriga a manter uma linguagem diferente (C#/.NET ou PowerShell) para o agente específico de Windows/Active Directory.
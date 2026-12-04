
# Material Suplementar — Adoção de Práticas DevOps na Modernização de Sistemas Legados

Este repositório reúne os artefatos utilizados no estudo de caso
sobre a adoção de práticas DevOps na modernização de sistemas
legados em uma instituição pública brasileira.

O estudo utiliza a taxonomia harmonizada de DevOps proposta por
Díaz et al. (2024) como instrumento analítico para caracterizar
as práticas identificadas nos cenários de legado e modernização,
considerando aspectos organizacionais, gerenciais e tecnológicos.

O cenário modernizado está associado à consolidação incremental
das funcionalidades dos sistemas legados no Portal Histórico RH,
mediante a adoção de uma arquitetura e de uma plataforma
corporativas de desenvolvimento e operação.

A disponibilização dos artefatos tem como finalidade favorecer
a transparência metodológica, a rastreabilidade das evidências,
a reprodução das análises automatizadas e a reutilização dos
instrumentos empregados na pesquisa.

## 1. Estrutura do repositório

```text
devops-case-study-artifacts/
├── README.md
├── evidence/
│   ├── README.md
│   ├── quantitative/
│   │   ├── gitlab-pipeline-evidence.pdf
│   │   └── portal-usage-evidence.pdf
│   └── sources/
│       ├── gitlab/
│       │   ├── commits/
│       │   │   └── commits-sanitized.txt
│       │   ├── issue_boards_sanitized.pdf
│       │   ├── pipelines-sanitized.pdf
│       │   └── repository-graph-complete-sanitized.pdf
│       └── portal/
│           ├── audit_log_sanitized.png
│           └── portal_dashboard_sanitized.png
├── pipeline/
│   ├── README.md
│   ├── V1 - MVP/
│   ├── V2/
│   ├── V3/
│   ├── V4/
│   ├── notebooks/
│   │   ├── generate-analysis-html.ipynb
│   │   └── pipeline_technical_analysis_colab.ipynb
│   └── reports/
│       └── pipeline-technical-analysis.html
└── taxonomy/
    ├── README.md
    ├── classification/
    │   └── devops_classification.xlsx
    ├── instantiation/
    │   ├── README.md
    │   ├── legacy/
    │   │   ├── taxonomy_instantiation_legacy.pdf
    │   │   └── taxonomy_instantiation_legacy.png
    │   └── modernization/
    │       ├── taxonomy_instantiation_modernization.pdf
    │       └── taxonomy_instantiation_modernization.png
    └── evolution-cycle/
        ├── README.md
        └── devops-maturity-evolution-cycle.svg
```

A estrutura apresentada destaca os principais artefatos da
pesquisa. Os diretórios correspondentes às versões V1--V4
contêm arquivos adicionais de configuração e implementação
utilizados na análise técnica.

### Documentação dos artefatos

| Diretório | Finalidade | Documentação |
|---|---|---|
| `evidence/` | Evidências empíricas e indicadores quantitativos. | [Evidências do estudo](evidence/README.md) |
| `pipeline/` | Evolução das configurações técnicas, pipelines e análises automatizadas. | [Análise técnica dos pipelines](pipeline/README.md) |
| `taxonomy/` | Classificação, instanciação e proposta de evolução das práticas DevOps. | [Taxonomia DevOps](taxonomy/README.md) |

## 2. Evidências empíricas e quantitativas

O diretório [evidence/](evidence/) reúne as fontes empíricas
sanitizadas e os relatórios de evidências quantitativas utilizados
na caracterização do estudo de caso.

As evidências foram organizadas considerando sua origem e sua
finalidade na análise das práticas DevOps.

### 2.1. Fontes empíricas

As fontes empíricas disponibilizadas foram obtidas a partir
do GitLab e do Portal Histórico RH.

| Fonte | Artefato | Finalidade |
|---|---|---|
| GitLab | [Histórico de commits](evidence/sources/gitlab/commits/commits-sanitized.txt) | Caracterização da evolução do código-fonte. |
| GitLab | [Quadros de issues](evidence/sources/gitlab/issue_boards_sanitized.pdf) | Caracterização do registro e acompanhamento das demandas. |
| GitLab | [Histórico de pipelines](evidence/sources/gitlab/pipelines-sanitized.pdf) | Evidências das execuções dos pipelines. |
| GitLab | [Grafo do repositório](evidence/sources/gitlab/repository-graph-complete-sanitized.pdf) | Caracterização do histórico de alterações e da integração do código. |
| Portal Histórico RH | [Registros de auditoria](evidence/sources/portal/audit_log_sanitized.png) | Evidências dos registros de utilização da aplicação. |
| Portal Histórico RH | [Painel de acompanhamento](evidence/sources/portal/portal_dashboard_sanitized.png) | Caracterização da utilização do produto. |

### 2.2. Evidências quantitativas

Os relatórios de evidências quantitativas apresentam indicadores
descritivos utilizados para complementar a análise qualitativa
das práticas DevOps identificadas no cenário modernizado.

| Relatório | Conteúdo |
|---|---|
| [Evidências quantitativas dos pipelines](evidence/quantitative/gitlab-pipeline-evidence.pdf) | Indicadores relacionados às execuções dos pipelines e às atividades de integração do código. |
| [Evidências quantitativas do Portal Histórico RH](evidence/quantitative/portal-usage-evidence.pdf) | Indicadores relacionados à utilização do produto e aos registros de auditoria. |

Os indicadores quantitativos são utilizados para caracterizar
as condições observadas no recorte temporal da pesquisa.

Esses indicadores não constituem, isoladamente, medidas de
maturidade DevOps ou evidências de relações de causalidade
entre as ações de modernização e os resultados observados.

A descrição complementar das evidências está disponível em:

- [Documentação das evidências empíricas e quantitativas](evidence/README.md)

## 3. Evolução dos pipelines e práticas de automação

O diretório [pipeline/](pipeline/) contém os artefatos técnicos
utilizados na análise longitudinal das configurações associadas
às versões V1--V4 do Portal Histórico RH.

A organização dos artefatos por versão permite identificar
mudanças e permanências nos mecanismos de automação das
atividades de desenvolvimento e operação.

### 3.1. Versões analisadas

| Versão | Diretório | Configuração do pipeline |
|---|---|---|
| V1 — MVP | [V1 - MVP](pipeline/V1%20-%20MVP/) | [gitlab-ci.yml](pipeline/V1%20-%20MVP/gitlab-ci.yml) |
| V2 | [V2](pipeline/V2/) | [gitlab-ci.yml](pipeline/V2/gitlab-ci.yml) |
| V3 | [V3](pipeline/V3/) | [gitlab-ci.yml](pipeline/V3/gitlab-ci.yml) |
| V4 | [V4](pipeline/V4/) | [gitlab-ci.yml](pipeline/V4/gitlab-ci.yml) |

A análise considera os mecanismos relacionados à integração
do código, à análise estática, à compilação, ao gerenciamento
de dependências e às demais atividades do ciclo de vida
das aplicações.

A identificação de mecanismos de automação nos arquivos de
configuração não implica, necessariamente, sua execução
sistemática ou a automação integral das atividades correspondentes.

Por essa razão, as configurações técnicas devem ser interpretadas
em conjunto com as evidências de execução disponibilizadas
no diretório `evidence/`.

## 4. Artefatos de configuração

Os arquivos de configuração estão organizados nos diretórios
correspondentes às versões V1--V4, preservando sua relação
com a evolução técnica do Portal Histórico RH.

Esses artefatos complementam a análise dos pipelines e permitem
caracterizar aspectos relacionados à arquitetura, à infraestrutura,
ao gerenciamento de dependências e à configuração das aplicações.

| Artefato | Finalidade na análise |
|---|---|
| `gitlab-ci.yml` | Configuração dos mecanismos de integração e automação dos pipelines. |
| `Dockerfile` | Configuração da construção da imagem da aplicação. |
| `Dockerfile.postgres` | Configuração da imagem associada ao banco de dados PostgreSQL. |
| `docker-compose.yaml` | Configuração dos serviços e dos ambientes conteinerizados. |
| `renovate.json` | Configuração da automação do gerenciamento de dependências. |
| `RENOVATE_SETUP.md` | Documentação complementar da configuração do Renovate. |
| `appsettings.json` | Configurações da aplicação. |
| `Program.cs` | Configuração e inicialização dos componentes da aplicação. |
| `Boilerplate4Dev.csproj` | Configuração do projeto e de suas dependências. |
| `.env.example` e arquivos equivalentes | Exemplos de parametrização dos ambientes. |
| `init.sql` e `seed.sql` | Scripts relacionados à inicialização e preparação do banco de dados. |
| `start-db.ps1` | Script de apoio à inicialização do banco de dados. |
| `.editorconfig` | Configuração de convenções de edição do código-fonte. |

A disponibilidade desses arquivos varia entre as versões
analisadas.

A tabela descreve a finalidade dos artefatos, não devendo
ser interpretada como evidência de que todas as configurações
estavam presentes ou eram executadas em todas as versões.

## 5. Notebook reproduzível e análise automatizada

A análise longitudinal dos pipelines é complementada por
notebooks reproduzíveis, disponibilizados no diretório
[pipeline/notebooks/](pipeline/notebooks/).

O notebook de análise técnica realiza a leitura dos arquivos
de configuração dos pipelines das versões V1--V4 disponibilizados
neste repositório, permitindo a extração e a validação
automatizada das evidências técnicas consideradas na análise.

### 5.1. Notebooks disponíveis

| Notebook | Finalidade |
|---|---|
| [pipeline_technical_analysis_colab.ipynb](pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) | Extração e análise automatizada das evidências técnicas presentes nos arquivos dos pipelines. |
| [generate-analysis-html.ipynb](pipeline/notebooks/generate-analysis-html.ipynb) | Geração do relatório HTML da análise técnica. |

O notebook de análise técnica foi implementado e executado
no ambiente Google Colab.

Sua execução utiliza os arquivos versionados neste repositório,
não dependendo de acesso direto à API do GitLab da instituição
estudada.

### 5.2. Relatório da análise técnica

O relatório resultante da análise está disponível em:

- [Relatório da análise técnica dos pipelines](pipeline/reports/pipeline-technical-analysis.html)

O arquivo HTML pode ser baixado e aberto em um navegador
para consulta aos resultados da análise.

### 5.3. Escopo da reprodução

A reprodução da análise automatizada permite verificar
as evidências extraídas dos arquivos de configuração
disponibilizados.

Essa reprodução não equivale à reexecução dos pipelines
nos ambientes originais da instituição nem à validação
independente das classificações sociotécnicas atribuídas
durante o estudo de caso.

A documentação complementar está disponível em:

- [Análise técnica dos pipelines](pipeline/README.md)

## 6. Classificação e instanciação da taxonomia DevOps

O diretório [taxonomy/](taxonomy/) reúne os artefatos utilizados
na aplicação da taxonomia harmonizada de DevOps aos cenários
de legado e modernização.

A utilização da mesma estrutura conceitual nos dois cenários
permite realizar uma comparação estruturada das práticas
identificadas durante o estudo.

### 6.1. Matriz de classificação

O arquivo
[devops_classification.xlsx](taxonomy/classification/devops_classification.xlsx)
contém a matriz utilizada para registrar as classificações
dos elementos da taxonomia e suas respectivas justificativas.

A matriz está organizada segundo três perspectivas:

- **Team:** aspectos relacionados às equipes, à autonomia,
  à comunicação, à colaboração e ao compartilhamento de
  conhecimentos, responsabilidades e ferramentas;
- **Management:** aspectos relacionados à gestão de produtos,
  projetos, métricas, riscos e mecanismos de feedback;
- **Technology:** aspectos relacionados à automação, à
  infraestrutura, à plataforma e ao ciclo de vida das
  aplicações.

A instanciação contempla 60 classificações em cada cenário.

| Perspectiva | Cenário legado | Cenário modernizado |
|---|---:|---:|
| Team | 42 | 42 |
| Management | 10 | 10 |
| Technology | 8 | 8 |
| **Total** | **60** | **60** |

Para cada elemento analisado, a matriz registra os valores
atribuídos aos cenários e os identificadores das justificativas
associadas às evidências consideradas na classificação.

As enumerações utilizadas na instanciação estão organizadas
na aba `Enumerations`.

As abas `Motivo Legado` e `Motivo Modernização` armazenam
as justificativas utilizadas para fundamentar as classificações
atribuídas aos respectivos cenários.

Essas justificativas utilizam os identificadores `LM_XX`
e `M_XX`, permitindo estabelecer rastreabilidade entre
as evidências consideradas, as decisões de classificação
e os elementos representados nos diagramas.

### 6.2. Instanciação do cenário legado

A instanciação do cenário legado representa as condições
organizacionais e tecnológicas identificadas antes das
ações de modernização analisadas no estudo.

Nesse cenário, predominavam a especialização funcional
das equipes, a heterogeneidade tecnológica, o compartilhamento
limitado de conhecimentos e responsabilidades e a realização
predominantemente manual das atividades de desenvolvimento
e operação.

![Instanciação da taxonomia DevOps no cenário legado](taxonomy/instantiation/legacy/taxonomy_instantiation_legacy.png)

**Arquivos disponíveis:**

- [Instanciação do cenário legado — PDF](taxonomy/instantiation/legacy/taxonomy_instantiation_legacy.pdf)
- [Instanciação do cenário legado — PNG](taxonomy/instantiation/legacy/taxonomy_instantiation_legacy.png)

### 6.3. Instanciação do cenário modernizado

A instanciação do cenário modernizado representa as condições
identificadas durante a modernização dos sistemas legados
e a consolidação incremental de suas funcionalidades no
Portal Histórico RH.

A adoção de uma arquitetura e de uma plataforma corporativas
favoreceu a integração das ferramentas, a colaboração entre
as equipes e o alinhamento dos objetivos em torno do produto.

Entretanto, permaneceram limitações relacionadas à autonomia
das equipes, à gestão integrada do ciclo de vida do produto
e à automação das atividades de desenvolvimento e operação.

![Instanciação da taxonomia DevOps no cenário modernizado](taxonomy/instantiation/modernization/taxonomy_instantiation_modernization.png)

**Arquivos disponíveis:**

- [Instanciação do cenário modernizado — PDF](taxonomy/instantiation/modernization/taxonomy_instantiation_modernization.pdf)
- [Instanciação do cenário modernizado — PNG](taxonomy/instantiation/modernization/taxonomy_instantiation_modernization.png)

### 6.4. Interpretação dos diagramas

Os diagramas utilizam a notação UML e complementam a matriz
de classificação, permitindo visualizar os elementos da
taxonomia, seus relacionamentos e os valores atribuídos
durante a instanciação.

Os arquivos PDF são recomendados para a inspeção detalhada
dos diagramas, enquanto os arquivos PNG permitem sua
visualização direta no repositório.

A presença de um elemento no diagrama não implica,
isoladamente, a existência da estrutura organizacional
correspondente ou a adoção da prática DevOps representada.

Sua interpretação deve considerar os valores atribuídos
e as respectivas justificativas registradas na matriz
de classificação.

A documentação complementar está disponível em:

- [Taxonomia DevOps](taxonomy/README.md)
- [Instanciação da Taxonomia DevOps](taxonomy/instantiation/README.md)

## 7. Ciclo proposto de avaliação e evolução da maturidade DevOps

A aplicação da taxonomia aos cenários de legado e modernização
possibilita identificar mudanças, permanências e lacunas
nas práticas DevOps.

A partir dessa utilização, propõe-se um ciclo de avaliação
e evolução incremental da maturidade DevOps, considerando
a integração das dimensões organizacionais, gerenciais
e tecnológicas.

![Ciclo proposto de avaliação e evolução da maturidade DevOps](taxonomy/evolution-cycle/devops-maturity-evolution-cycle.svg)

O ciclo contempla as seguintes etapas:

1. Instanciação da taxonomia;
2. Identificação das lacunas;
3. Planejamento das melhorias;
4. Evolução das práticas DevOps.

A continuidade do ciclo considera a reinstanciação periódica
da taxonomia e a validação independente das classificações.

A instanciação dos cenários e a identificação das lacunas
estão relacionadas às atividades realizadas no estudo de caso.

O planejamento sistematizado das melhorias, a evolução das
práticas orientada pelo ciclo e sua validação constituem
propostas de continuidade da pesquisa.

O ciclo não foi integralmente executado ou validado
empiricamente no estudo de caso.

A descrição das etapas e de suas limitações está disponível em:

- [Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps](taxonomy/evolution-cycle/README.md)

## 8. Rastreabilidade das evidências

Os artefatos foram organizados de modo a permitir a
rastreabilidade entre as fontes empíricas, as evidências
técnicas, as decisões de classificação e as instanciações
da taxonomia DevOps.

A organização considera tanto as evidências obtidas por
meio da análise dos artefatos técnicos quanto aquelas
utilizadas na caracterização empírica do estudo.

```mermaid
flowchart TD
    A[Artefatos técnicos V1-V4] --> B[Notebook reproduzível]
    B --> C[Evidências técnicas extraídas]
    D[Fontes empíricas do GitLab e do Portal Histórico RH] --> E[Evidências empíricas]
    E --> F[Indicadores quantitativos Q_XX]
    C --> G[Justificativas LM_XX e M_XX]
    E --> G
    G --> H[Matriz de classificação]
    H --> I[Instanciação do cenário legado]
    H --> J[Instanciação do cenário modernizado]
    I --> K[Comparação entre os cenários]
    J --> K
    F --> L[Análise dos resultados]
    K --> L
    L --> M[Identificação das lacunas nas práticas DevOps]
    M --> N[Proposta de evolução da maturidade DevOps]
```

A representação apresenta as relações entre os principais
artefatos disponibilizados no repositório, não constituindo
um fluxo integralmente automatizado de classificação.

As evidências extraídas pelos notebooks complementam
a análise realizada pelo pesquisador, sem substituir
a interpretação das evidências qualitativas.

### 8.1. Identificadores de rastreabilidade

| Identificador | Finalidade |
|---|---|
| `LM_XX` | Justificativas associadas às classificações do cenário legado. |
| `M_XX` | Justificativas associadas às classificações do cenário modernizado. |
| `Q_XX` | Indicadores quantitativos utilizados na caracterização empírica do estudo. |

Os identificadores permitem distinguir as justificativas
das classificações sociotécnicas dos indicadores
quantitativos descritivos e observacionais.

A correspondência entre os valores registrados na matriz
e os valores representados nos diagramas constitui um
critério de consistência interna dos artefatos.

Essa correspondência não substitui a validação independente
das classificações atribuídas.

## 9. Sanitização e anonimização

Os artefatos disponibilizados neste repositório foram
selecionados e submetidos a procedimentos de sanitização
destinados a reduzir a exposição de informações capazes
de identificar a instituição e os participantes do estudo.

Esses procedimentos consideram informações relacionadas
à identificação institucional, aos usuários, aos ambientes,
à infraestrutura e às configurações internas.

A sanitização busca preservar as informações técnicas
e metodológicas necessárias à compreensão dos resultados
e à reprodução das análises disponibilizadas.

Os artefatos originais que contenham informações restritas
não devem ser disponibilizados no repositório público.

A sanitização reduz os riscos de identificação, mas não
constitui garantia absoluta de anonimização, considerando
a possibilidade de associação indireta entre informações
presentes em diferentes fontes.

## 10. Escopo e limitações

Os artefatos representam as condições identificadas
no contexto e no recorte temporal do estudo de caso.

A análise considera a modernização dos sistemas legados
associados ao Portal Histórico RH, não constituindo
uma avaliação geral da maturidade DevOps da instituição.

A ausência de determinada prática indica que sua adoção
não foi identificada pelas evidências consideradas
na análise.

A comparação entre os cenários possui caráter descritivo
e analítico. As mudanças observadas não estabelecem,
isoladamente, relações de causalidade entre as ações
de modernização e a adoção das práticas DevOps.

A quantidade de classificações alteradas entre os cenários
não constitui um índice de maturidade DevOps, considerando
que os elementos da taxonomia possuem naturezas e critérios
de classificação distintos.

A reprodução da análise automatizada dos pipelines não
implica a reprodução integral do estudo de caso, uma vez
que parte das classificações depende da interpretação
das evidências organizacionais e tecnológicas.

A validação independente das classificações, a ampliação
das evidências quantitativas e a aplicação periódica
da taxonomia constituem oportunidades de continuidade
da pesquisa.

Os resultados não devem ser generalizados para sistemas,
equipes, instituições ou períodos não abrangidos pelas
evidências analisadas.

## 11. Referência conceitual

Díaz et al. (2024). Harmonizing DevOps taxonomies — A grounded
theory study. Journal of Systems and Software.

Material suplementar da taxonomia original:

- [Repositório dos autores — versão V1.0.0](https://github.com/jdiazfernandez/devops_taxonomies.github.io/tree/V1.0.0)
- [Material de replicação — Zenodo](https://doi.org/10.5281/zenodo.6948397)

## 12. Navegação pelo material suplementar

| Artefato | Acesso |
|---|---|
| Evidências empíricas e quantitativas | [evidence/](evidence/README.md) |
| Análise longitudinal dos pipelines | [pipeline/](pipeline/README.md) |
| Notebook reproduzível | [Notebook de análise técnica](pipeline/notebooks/pipeline_technical_analysis_colab.ipynb) |
| Relatório da análise automatizada | [Relatório HTML](pipeline/reports/pipeline-technical-analysis.html) |
| Taxonomia DevOps | [taxonomy/](taxonomy/README.md) |
| Matriz de classificação | [Planilha XLSX](taxonomy/classification/devops_classification.xlsx) |
| Instanciação da taxonomia | [Diagramas UML](taxonomy/instantiation/README.md) |
| Ciclo de evolução da maturidade DevOps | [Ciclo proposto](taxonomy/evolution-cycle/README.md) |

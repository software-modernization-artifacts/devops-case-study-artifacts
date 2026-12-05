
# Pipeline Technical Analysis — V1–V4

![Snapshots](https://img.shields.io/badge/Snapshots-4-blue)
![Evidências técnicas](https://img.shields.io/badge/Evidências_técnicas-38-blue)
![Testes automatizados](https://img.shields.io/badge/Testes_aprovados-50%2F50-brightgreen)
![Verificações complementares](https://img.shields.io/badge/Verificações-53%2F53-brightgreen)
![Python](https://img.shields.io/badge/Python-Notebook-3776AB?logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)

> Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.

## Visão geral

Esta pasta reúne os artefatos técnicos utilizados na análise longitudinal das práticas de automação do pipeline das versões V1, V2, V3 e V4 do sistema estudado.

O objetivo é disponibilizar, de forma organizada e reprodutível, os arquivos técnicos utilizados como evidências, o notebook Google Colab responsável pela análise, o notebook utilizado para geração e validação do relatório HTML e o relatório resultante da análise.

### Indicadores da análise

| Indicador | Quantidade |
|-----------|-----------:|
| Versões analisadas | 4 |
| Evidências técnicas comparadas por versão | 38 |
| Níveis da rubrica de classificação | 4 |
| Tabelas longitudinais | 5 |
| Notebooks computacionais | 2 |
| Células do notebook de análise | 73 |
| Testes automatizados aprovados | 50/50 |
| Verificações complementares aprovadas | 53/53 |
| Relatório HTML | 1 |

Os indicadores correspondem à execução utilizada para produzir o relatório HTML disponibilizado neste repositório.

> [!IMPORTANT]
> A classificação da maturidade da automação do pipeline não corresponde diretamente à classificação das práticas na instanciação da taxonomia harmonizada DevOps. Os dois procedimentos possuem escopos de análise distintos e complementares.

---

## Sumário

- [Visão geral](#visão-geral)
- [Acesso rápido](#acesso-rápido)
- [Síntese dos resultados](#síntese-dos-resultados)
- [Visão integrada do procedimento](#visão-integrada-do-procedimento)
- [Estrutura da pasta](#estrutura-da-pasta)
- [Versões analisadas](#versões-analisadas)
- [Artefatos técnicos](#artefatos-técnicos)
- [Sanitização dos artefatos](#sanitização-dos-artefatos)
- [Notebook de análise](#notebook-de-análise)
  - [Preparação e validação](#preparação-e-validação)
  - [Análise individual das versões](#análise-individual-das-versões)
  - [Análise longitudinal](#análise-longitudinal)
- [Classificação das evidências](#classificação-das-evidências)
- [Configuração, orquestração e execução](#configuração-orquestração-e-execução)
- [Classificação da maturidade do pipeline](#classificação-da-maturidade-do-pipeline)
  - [Níveis de classificação](#níveis-de-classificação)
  - [Classificação indeterminada](#classificação-indeterminada)
  - [Estrutura dos resultados da classificação](#estrutura-dos-resultados-da-classificação)
  - [Capacidades adicionais](#capacidades-adicionais)
  - [Escopo da classificação](#escopo-da-classificação)
- [Interpretação assistida por IA](#interpretação-assistida-por-ia)
- [Análise longitudinal V1–V4](#análise-longitudinal-v1v4)
- [Testes automatizados](#testes-automatizados)
- [Notebook de geração do HTML](#notebook-de-geração-do-html)
- [Relatório HTML](#relatório-html)
- [Reprodutibilidade](#reprodutibilidade)
  - [Reprodução da análise determinística](#1-reprodução-da-análise-determinística)
  - [Reprodução da análise com interpretação assistida por IA](#2-reprodução-da-análise-com-interpretação-assistida-por-ia)
  - [Regeneração do relatório HTML](#3-regeneração-do-relatório-html)
  - [Condições de reprodução](#condições-de-reprodução)
- [Limitações](#limitações)
- [Finalidade](#finalidade)

---

## Acesso rápido

### Artefatos técnicos

| Versão | Snapshot | Artefatos |
|:------:|----------|-----------|
| V1 | `web-1.25.10-1` | [V1 - MVP](./V1%20-%20MVP/) |
| V2 | `web-1.26.4-1` | [V2](./V2/) |
| V3 | `web-1.26.6-1` | [V3](./V3/) |
| V4 | `web-1.26.8-beta.1` | [V4](./V4/) |

### Notebooks e relatório

| Artefato | Finalidade | Acesso |
|----------|------------|--------|
| Notebook de análise | Extração, classificação, validação e interpretação das evidências | [Abrir notebook](./notebooks/pipeline_technical_analysis_colab.ipynb) |
| Notebook de geração do HTML | Conversão, validação e verificação da integridade do relatório | [Abrir notebook](./notebooks/generate-analysis-html.ipynb) |
| Relatório HTML | Consulta dos procedimentos e resultados da análise | [Acessar arquivo HTML](./reports/pipeline-technical-analysis.html) |
| Diretório de notebooks | Consulta aos artefatos computacionais | [Abrir diretório](./notebooks/) |
| Diretório de relatórios | Consulta ao relatório resultante da análise | [Abrir diretório](./reports/) |

### Procedimentos de consulta e reprodução

| Objetivo | Procedimento |
|----------|--------------|
| Consultar os resultados sem executar código | [Relatório HTML](#relatório-html) |
| Compreender os critérios de classificação | [Rubrica determinística](#níveis-de-classificação) |
| Consultar os resultados dos testes | [Testes automatizados](#testes-automatizados) |
| Reproduzir a extração e a classificação das evidências | [Análise determinística](#1-reprodução-da-análise-determinística) |
| Reproduzir o procedimento completo de análise | [Análise com interpretação assistida por IA](#2-reprodução-da-análise-com-interpretação-assistida-por-ia) |
| Gerar novamente o relatório | [Regeneração do HTML](#3-regeneração-do-relatório-html) |
| Compreender as restrições metodológicas | [Limitações](#limitações) |

> [!TIP]
> Para consultar os resultados sem executar os notebooks, obtenha o arquivo HTML disponibilizado no diretório `reports` e abra-o em um navegador.

[↑ Voltar ao sumário](#sumário)

---

## Síntese dos resultados

A análise longitudinal considera as práticas de automação do pipeline observáveis nos artefatos técnicos das quatro versões do sistema estudado.

### Evolução da classificação

| Versão | Snapshot | Nível | Classificação |
|:------:|----------|:-----:|---------------|
| V1 | `web-1.25.10-1` | 2 | Inicial/Ad hoc |
| V2 | `web-1.26.4-1` | 3 | Parcial/Emergente |
| V3 | `web-1.26.6-1` | 3 | Parcial/Emergente |
| V4 | `web-1.26.8-beta.1` | 3 | Parcial/Emergente |

```mermaid
flowchart LR
    V1["V1 — MVP<br/>Nível 2<br/>Inicial/Ad hoc"]
    V2["V2<br/>Nível 3<br/>Parcial/Emergente"]
    V3["V3<br/>Nível 3<br/>Parcial/Emergente"]
    V4["V4<br/>Nível 3<br/>Parcial/Emergente"]

    V1 -->|Progressão| V2
    V2 -->|Estabilidade| V3
    V3 -->|Estabilidade| V4
```

A progressão da classificação entre V1 e V2 está associada à identificação de mecanismos automatizados de restore e build, juntamente com os mecanismos de controle de qualidade já identificados na primeira versão.

A permanência das versões V2, V3 e V4 no nível Parcial/Emergente não implica equivalência de suas características técnicas.

### Síntese das principais evidências

| Capacidade observada no pipeline | V1 | V2 | V3 | V4 |
|----------------------------------|:--:|:--:|:--:|:--:|
| Restore automatizado | — | ✓ | ✓ | ✓ |
| Build automatizado | — | ✓ | ✓ | ✓ |
| Análise SonarQube | ✓ | ✓ | ✓ | ✓ |
| Espera pelo Quality Gate | ✓ | ✓ | ✓ | ✓ |
| Testes automatizados | — | — | — | — |
| Quality Gate bloqueante | — | — | — | — |
| Deploy automatizado | — | — | — | — |
| Promoção automática entre ambientes | — | — | — | — |
| Rollback automatizado | — | — | — | — |

**Legenda:**

| Símbolo | Significado |
|:-------:|-------------|
| ✓ | Capacidade identificada |
| — | Capacidade não identificada no escopo da análise |
| ? | Evidência indeterminada |

A tabela apresenta uma síntese das evidências relacionadas aos critérios de classificação. A matriz longitudinal completa, contendo as 38 evidências técnicas, está disponível no notebook de análise e no relatório HTML.

> [!IMPORTANT]
> A ausência de evidências de deploy, promoção ou rollback automatizados nos pipelines analisados não implica a inexistência dessas capacidades em mecanismos externos ao pipeline, como aqueles disponibilizados pela plataforma corporativa.

Para consultar os critérios utilizados na atribuição dos níveis, acesse a seção [Classificação da maturidade do pipeline](#classificação-da-maturidade-do-pipeline).

[↑ Voltar ao sumário](#sumário)

---

## Visão integrada do procedimento

O procedimento computacional está organizado de modo a distinguir a extração das evidências, a classificação determinística, a interpretação assistida por IA e a geração do relatório HTML.

```mermaid
flowchart TD
    subgraph FONTES["Artefatos técnicos"]
        V1["V1 — MVP"]
        V2["V2"]
        V3["V3"]
        V4["V4"]
    end

    subgraph ANALISE["Notebook de análise"]
        A["Identificação e validação dos artefatos"]
        B["Extração automática de evidências"]
        C["Classificação determinística"]
        D["Estruturação das evidências"]
        E["Interpretação individual assistida por IA"]
        F["Armazenamento dos resultados individuais"]
        G["Verificação da consistência das classificações"]
        H["Consolidação longitudinal"]
        I["Testes de integração e regressão"]
        J["Interpretação longitudinal assistida por IA"]
        K["Resultados e metadados armazenados"]

        A --> B --> C --> D --> E --> F
        F --> G --> H --> I --> J --> K
    end

    subgraph GERACAO["Notebook de geração do HTML"]
        L["Validação estrutural e computacional"]
        M["Conversão controlada"]
        N["Validação do conteúdo exportado"]
        O["Testes e verificação da integridade"]

        L --> M --> N --> O
    end

    P["Relatório HTML validado"]

    V1 --> A
    V2 --> A
    V3 --> A
    V4 --> A

    K --> L
    O --> P
```

A classificação determinística é realizada antes da interpretação assistida por IA, de modo que os resultados computacionais não dependam das respostas produzidas pelo modelo.

A análise longitudinal utiliza as evidências e classificações determinísticas das quatro versões, sem utilizar as interpretações individuais produzidas pela IA como fonte de evidências.

A geração do relatório HTML utiliza as saídas computacionais previamente armazenadas, sem reexecutar o notebook de análise.

### Relação com a instanciação da taxonomia DevOps

```mermaid
flowchart TD
    A["Artefatos técnicos V1–V4"]
    B["Extração automática de evidências"]
    C["Rubrica determinística do estudo"]
    D["Classificação da automação do pipeline"]

    E["Evidências organizacionais e processos de trabalho"]
    F["Mecanismos da plataforma corporativa"]
    G["Instanciação da taxonomia harmonizada DevOps"]
    H["Classificação das práticas DevOps"]

    I["Análise integrada dos resultados do estudo de caso"]

    A --> B --> C --> D
    B --> G
    E --> G
    F --> G
    G --> H

    D --> I
    H --> I
```

Os dois procedimentos contribuem para a análise integrada dos resultados, considerando seus respectivos critérios, fontes de evidência e escopos de classificação.

[↑ Voltar ao sumário](#sumário)

---

## Estrutura da pasta

```text
pipeline/
├── README.md
├── V1 - MVP/
│   └── [artefatos técnicos da V1]
├── V2/
│   └── [artefatos técnicos da V2]
├── V3/
│   └── [artefatos técnicos da V3]
├── V4/
│   └── [artefatos técnicos da V4]
├── notebooks/
│   ├── pipeline_technical_analysis_colab.ipynb
│   └── generate-analysis-html.ipynb
└── reports/
    └── pipeline-technical-analysis.html
```

| Diretório | Conteúdo |
|-----------|----------|
| [`V1 - MVP/`](./V1%20-%20MVP/) | Artefatos técnicos da primeira versão |
| [`V2/`](./V2/) | Artefatos técnicos da segunda versão |
| [`V3/`](./V3/) | Artefatos técnicos da terceira versão |
| [`V4/`](./V4/) | Artefatos técnicos da quarta versão |
| [`notebooks/`](./notebooks/) | Notebooks de análise e geração do relatório |
| [`reports/`](./reports/) | Relatório HTML resultante da análise |

Os diretórios V1 - MVP, V2, V3 e V4 contêm os artefatos técnicos utilizados como fontes primárias da análise. A organização por versão preserva a associação entre os artefatos e o respectivo snapshot do sistema estudado.

O diretório `notebooks` contém os notebooks utilizados para extração, classificação, interpretação e validação das evidências, bem como para geração e validação do relatório HTML.

O diretório `reports` contém o relatório HTML produzido a partir das saídas computacionais armazenadas no notebook de análise, sem a necessidade de reexecutá-lo.

A presença dos arquivos pode variar entre as versões. Um artefato ausente em determinada versão não deve ser criado artificialmente apenas para uniformizar a estrutura, pois sua disponibilidade também constitui uma informação relevante para a análise.

[↑ Voltar ao sumário](#sumário)

---

## Versões analisadas

A análise considera quatro entregas sucessivas: **V1**, correspondente ao MVP, seguida por **V2**, **V3** e **V4**, esta última representando o recorte temporal mais recente da análise.

Cada versão está associada a um snapshot do sistema estudado, conforme apresentado na tabela a seguir.

| Versão | Snapshot | Diretório |
|:------:|----------|-----------|
| V1 | `web-1.25.10-1` | [V1 - MVP](./V1%20-%20MVP/) |
| V2 | `web-1.26.4-1` | [V2](./V2/) |
| V3 | `web-1.26.6-1` | [V3](./V3/) |
| V4 | `web-1.26.8-beta.1` | [V4](./V4/) |

Cada diretório contém os artefatos técnicos correspondentes ao respectivo snapshot. Esses identificadores também são registrados nos resultados individuais e nas tabelas longitudinais produzidas pelo notebook de análise, permitindo estabelecer a correspondência entre os artefatos analisados e as classificações obtidas.

A organização dos artefatos por versão permite identificar práticas persistentes, capacidades identificadas em versões posteriores, mudanças de configuração ou orquestração e lacunas observadas ao longo do período analisado.

> [!NOTE]
> Os snapshots delimitam o recorte temporal da análise. Dessa forma, os resultados não representam necessariamente todas as alterações realizadas entre duas entregas sucessivas.

[↑ Voltar ao sumário](#sumário)

---

## Artefatos técnicos

Os diretórios [`V1 - MVP`](./V1%20-%20MVP/), [`V2`](./V2/), [`V3`](./V3/) e [`V4`](./V4/) contêm os artefatos técnicos utilizados como fontes primárias da análise.

Entre os principais artefatos estão:

| Artefato | Finalidade e evidências técnicas |
|----------|----------------------------------|
| `gitlab-ci.yml` | Definição versionada do pipeline GitLab CI, permitindo identificar estágios, jobs, comandos, regras de execução, mecanismos de cache e práticas de automação. |
| `Boilerplate4Dev.csproj` | Configuração do projeto .NET, permitindo identificar o framework de destino e as dependências declaradas. |
| `Dockerfile` | Definição do processo de construção da imagem da aplicação, permitindo identificar imagens base, SDK, estágios de construção e comandos de restore, build e publish. |
| `Dockerfile.postgres` | Definição da imagem do banco de dados, permitindo identificar o PostgreSQL e sua versão configurada. |
| `docker-compose.yaml` | Configuração declarativa dos serviços, permitindo identificar sua composição e parametrização. |
| `renovate.json` | Configuração declarativa do Renovate para gerenciamento automatizado de dependências, quando presente. |
| `RENOVATE_SETUP.md` | Documentação relacionada à configuração e utilização do Renovate, quando presente. |
| `Program.cs` | Configuração da aplicação, permitindo identificar integrações e mecanismos declarados no código. |
| `appsettings.json` | Parâmetros de configuração da aplicação e de suas integrações. |
| `.editorconfig` | Regras de padronização do código e configuração de mecanismos de análise estática. |
| `.env.example` e equivalentes | Parametrização dos ambientes, sem exposição dos valores sensíveis utilizados. |
| `init.sql`, `seed.sql` e `start-db.ps1` | Scripts relacionados à preparação, inicialização e configuração do ambiente de banco de dados. |

Os scripts são mantidos diretamente no diretório da respectiva versão, junto aos demais artefatos, para simplificar sua seleção e upload no Google Colab.

A identificação das evidências considera o conteúdo dos artefatos, e não apenas sua presença. Dessa forma, a existência de um arquivo não é suficiente para comprovar que determinada capacidade está configurada, incorporada ao pipeline ou efetivamente executada.

Por exemplo, a presença do `Dockerfile` e do `docker-compose.yaml` permite identificar mecanismos declarados de construção de imagens e composição de serviços, mas não comprova, isoladamente, a automação do deploy.

Da mesma forma, o `Dockerfile.postgres` permite identificar a tecnologia e a versão configurada do banco de dados, mas não comprova a versão efetivamente executada em determinado ambiente.

A disponibilidade e a validade dos artefatos são consideradas durante a extração das evidências, permitindo distinguir capacidades identificadas, capacidades não identificadas e evidências indeterminadas.

Consulte também:

- [Classificação das evidências](#classificação-das-evidências)
- [Configuração, orquestração e execução](#configuração-orquestração-e-execução)
- [Limitações das evidências técnicas](#limitações-das-evidências-técnicas)

[↑ Voltar ao sumário](#sumário)

---

## Sanitização dos artefatos

Antes da publicação, os artefatos foram sanitizados para remover ou substituir credenciais, tokens, senhas, dados pessoais, nomes de usuários, endereços internos, URLs institucionais não públicas e outras informações sensíveis.

A sanitização foi realizada de modo a preservar as estruturas necessárias para que as evidências técnicas permanecessem verificáveis e a análise pudesse ser reproduzida.

> [!NOTE]
> A sanitização delimita as informações disponibilizadas para análise e verificação por outros pesquisadores, constituindo uma das limitações relacionadas às evidências técnicas do estudo.

[↑ Voltar ao sumário](#sumário)

---

## Notebook de análise

**Artefato:** [`pipeline_technical_analysis_colab.ipynb`](./notebooks/pipeline_technical_analysis_colab.ipynb)

O arquivo `notebooks/pipeline_technical_analysis_colab.ipynb` contém o procedimento reproduzível de análise das práticas de automação do pipeline das versões V1, V2, V3 e V4.

O notebook está organizado em três etapas: preparação e validação dos mecanismos comuns de análise, análise individual das versões e análise longitudinal dos resultados.

| Etapa | Finalidade |
|-------|------------|
| [Preparação e validação](#preparação-e-validação) | Configurar e validar os mecanismos comuns de análise. |
| [Análise individual das versões](#análise-individual-das-versões) | Extrair, classificar, interpretar e armazenar as evidências de cada versão. |
| [Análise longitudinal](#análise-longitudinal) | Consolidar, validar, comparar e interpretar os resultados das quatro versões. |

### Preparação e validação

Nesta etapa, são configurados o ambiente de execução, as funções auxiliares, os critérios determinísticos de classificação da automação do pipeline e a estrutura comum dos prompts utilizados na interpretação assistida por IA.

São realizados testes unitários para verificar o comportamento da função de classificação determinística e a estrutura dos prompts utilizados nas análises individuais.

### Análise individual das versões

Cada versão é analisada individualmente, utilizando os artefatos técnicos correspondentes ao respectivo snapshot e os mesmos critérios de classificação.

O procedimento segue o fluxo apresentado a seguir:

```mermaid
flowchart TD
    A["Artefatos técnicos da versão"]
    B["Upload dos artefatos"]
    C["Identificação e validação"]
    D["Extração automática de evidências"]
    E["Classificação determinística"]
    F["Estruturação das evidências"]
    G["Preparação do prompt"]
    H["Interpretação assistida por IA"]
    I["Armazenamento dos resultados da versão"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

Os resultados de cada versão são armazenados em uma estrutura que preserva a identificação do snapshot, a caracterização tecnológica, as evidências extraídas, a classificação determinística e a interpretação assistida por IA.

> [!IMPORTANT]
> A classificação é realizada antes da interpretação assistida por IA, de modo que os resultados determinísticos não dependam das respostas produzidas pelo modelo.

### Análise longitudinal

Após o armazenamento dos resultados das quatro versões, são realizadas a verificação da consistência das classificações, a consolidação das evidências e a comparação longitudinal.

O procedimento segue o fluxo apresentado a seguir:

```mermaid
flowchart TD
    A["Resultados armazenados de V1–V4"]
    B["Verificação da consistência das classificações"]
    C["Consolidação das evidências"]
    D["Matriz longitudinal e caracterização tecnológica"]
    E["Comparação das classificações determinísticas"]
    F["Estruturação das evidências longitudinais"]
    G["Preparação do prompt longitudinal"]
    H["Testes de integração e regressão"]
    I["Interpretação longitudinal assistida por IA"]
    J["Registro dos metadados da interpretação"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J
```

A análise longitudinal utiliza os resultados determinísticos das quatro versões, sem utilizar as interpretações individuais produzidas pela IA como fonte de evidências.

Os testes de integração e regressão verificam a consistência entre os resultados individuais e longitudinais, a preservação das evidências e das classificações e a estrutura das informações disponibilizadas para interpretação assistida por IA.

A organização do notebook permite distinguir as etapas de extração, classificação, validação e interpretação, favorecendo a rastreabilidade dos resultados e a reprodução do procedimento de análise.

[↑ Voltar ao sumário](#sumário)

---

## Classificação das evidências

A extração automática utiliza uma representação de três estados (tri-state) para registrar as evidências identificadas nos artefatos técnicos.

Cada estado possui uma representação computacional, utilizada no processamento das evidências, e uma representação visual, utilizada nas tabelas de resultados.

| Valor computacional | Símbolo | Significado |
|:-------------------:|:-------:|-------------|
| `True` | ✓ | Capacidade identificada no conteúdo de um artefato válido. |
| `False` | — | Capacidade não identificada no conteúdo de um artefato válido, dentro do escopo da análise. |
| `None` | ? | Evidência indeterminada em razão da ausência, invalidade ou insuficiência dos artefatos necessários à sua identificação. |

A distinção entre os estados `False` e `None` permite diferenciar as capacidades não identificadas nos artefatos analisados daquelas cuja identificação não foi possível com as informações disponíveis.

Por exemplo, a análise de um arquivo válido de definição do pipeline pode permitir identificar a ausência de comandos relacionados à execução de testes automatizados. Nesse caso, a evidência é registrada como `False`.

Por outro lado, quando o artefato necessário à identificação de determinada capacidade não está disponível ou não contém informações suficientes para sua avaliação, a evidência é registrada como `None`.

Os valores computacionais são preservados durante a extração, o armazenamento, a classificação determinística e a estruturação das evidências individuais e longitudinais. Os símbolos são utilizados para facilitar a apresentação e a interpretação dos resultados.

Somente as evidências positivas (`True`) confirmam o atendimento aos respectivos critérios de classificação. As evidências negativas (`False`) e indeterminadas (`None`) não confirmam o atendimento, embora possuam significados distintos.

> [!IMPORTANT]
> A ausência de evidência nos artefatos analisados não deve ser automaticamente interpretada como inexistência da prática fora do escopo da análise.

[↑ Voltar ao sumário](#sumário)

---

## Configuração, orquestração e execução

Quando necessário, são distinguidas três categorias de evidência:

| Categoria | Definição | Exemplo |
|-----------|-----------|---------|
| **Configuração** | Capacidade declarada em artefato versionado. | Configuração do Renovate em `renovate.json`. |
| **Orquestração** | Capacidade explicitamente incorporada ou invocada pelo pipeline. | Job explícito relacionado ao Renovate. |
| **Execução efetiva** | Existência de evidências que demonstrem a execução da capacidade. | Histórico de jobs, logs, branches ou Merge Requests. |

Por exemplo, o arquivo `renovate.json` pode demonstrar a configuração do Renovate; um job explícito no pipeline pode demonstrar sua orquestração; a comprovação da execução efetiva requer evidências adicionais, como histórico de jobs, logs, branches ou Merge Requests.

A distinção entre essas categorias evita que capacidades declaradas ou incorporadas ao pipeline sejam automaticamente interpretadas como práticas efetivamente executadas.

[↑ Voltar ao sumário](#sumário)

---

## Classificação da maturidade do pipeline

Após a extração das evidências, a classificação das práticas de automação do pipeline é realizada pela função `classificar_maturidade_pipeline()`, utilizando uma rubrica determinística específica deste estudo.

Os mesmos critérios são aplicados às quatro versões, permitindo comparar os resultados individuais e analisar sua evolução ao longo do período estudado.

### Níveis de classificação

| Nível | Classificação | Critérios |
|:-----:|---------------|----------|
| 1 | Ausente/Tradicional | Existência de pipeline versionado, sem confirmação de automações básicas suficientes para atingir os níveis superiores. |
| 2 | Inicial/Ad hoc | Existência de pipeline versionado com pelo menos uma evidência positiva de restore automatizado, build automatizado, análise SonarQube ou espera pelo Quality Gate. |
| 3 | Parcial/Emergente | Existência de pipeline versionado com restore, build e controle automatizado de qualidade, evidenciado pela presença do SonarQube ou pela espera pelo Quality Gate. |
| 4 | Avançado/Consolidado | Atendimento aos critérios do nível 3, acrescido de evidências positivas de testes automatizados, Quality Gate bloqueante, deploy automatizado, promoção automática entre ambientes e rollback automatizado. |

Os critérios são avaliados em ordem decrescente, do nível 4 ao nível 1, sendo atribuído o maior nível confirmado pelas evidências disponíveis.

Somente evidências positivas (`True`) satisfazem os critérios necessários à atribuição dos níveis. Evidências negativas (`False`) e indeterminadas (`None`) não confirmam o atendimento aos critérios.

> [!NOTE]
> A espera pelo Quality Gate não implica, necessariamente, seu caráter bloqueante. Essas capacidades são avaliadas separadamente.

### Classificação indeterminada

Quando não é possível confirmar a existência de um pipeline versionado ou quando as evidências disponíveis são insuficientes para aplicação da rubrica, a classificação é registrada como `Indeterminado`, com valor computacional `None` para o nível.

O resultado indeterminado não constitui um nível adicional de maturidade e não deve ser interpretado como ausência de automação.

### Estrutura dos resultados da classificação

Além do nível atribuído, a função de classificação retorna informações que permitem compreender os critérios atendidos e as limitações das evidências disponíveis.

| Campo | Descrição |
|-------|-----------|
| `nivel` | Nível atribuído pela classificação determinística ou `None`, quando indeterminado. |
| `classificacao` | Denominação correspondente ao nível atribuído ou à condição indeterminada. |
| `motivo` | Justificativa da classificação com base nos critérios e nas evidências disponíveis. |
| `lacunas` | Capacidades de automação de entrega não identificadas nos artefatos analisados. |
| `indeterminacoes` | Capacidades de automação de entrega cuja identificação não foi possível com as evidências disponíveis. |
| `capacidades_adicionais` | Capacidades complementares identificadas nos artefatos que contribuem para a caracterização técnica da versão. |

As lacunas e indeterminações retornadas pela função consideram cinco critérios relacionados à automação de entrega:

- testes automatizados;
- Quality Gate bloqueante;
- deploy automatizado;
- promoção automática entre ambientes;
- rollback automatizado.

As lacunas correspondem aos critérios registrados como `False`, enquanto as indeterminações correspondem aos critérios registrados como `None`, quando avaliados pela função.

A ausência de elementos nessas listas não implica, necessariamente, a inexistência de lacunas ou indeterminações nas demais práticas analisadas.

### Capacidades adicionais

Capacidades relacionadas ao gerenciamento automatizado de dependências, mecanismos de cache, regras de execução do pipeline, conteinerização e configuração do PostgreSQL contribuem para a caracterização técnica das versões analisadas.

Essas capacidades são registradas separadamente e não elevam, isoladamente, o nível atribuído pela classificação determinística.

Dessa forma, versões classificadas no mesmo nível podem apresentar diferenças nas capacidades técnicas identificadas.

### Escopo da classificação

A rubrica representa especificamente a maturidade das práticas de automação do pipeline observáveis nos artefatos técnicos analisados.

Trata-se de uma rubrica específica deste estudo, que não representa, isoladamente, a maturidade DevOps global da equipe, do projeto ou da organização.

A classificação da automação do pipeline não corresponde diretamente à classificação das práticas na instanciação da taxonomia harmonizada DevOps. Enquanto a primeira considera as evidências extraídas dos artefatos técnicos das versões V1–V4, a segunda considera também evidências relacionadas ao contexto organizacional, aos processos de trabalho e aos mecanismos de automação disponibilizados pela plataforma corporativa.

Dessa forma, capacidades de automação relacionadas à entrega, à implantação e à recuperação podem ser identificadas na instanciação da taxonomia, mesmo quando não são identificadas nos artefatos técnicos dos pipelines analisados.

| Aspecto | Análise da automação do pipeline | Instanciação da taxonomia DevOps |
|---------|----------------------------------|----------------------------------|
| Escopo | Práticas de automação observáveis nos artefatos técnicos V1–V4 | Práticas DevOps no contexto do estudo de caso |
| Fontes de evidência | Artefatos técnicos das versões analisadas | Evidências técnicas e organizacionais |
| Instrumento | Rubrica determinística específica do estudo | Taxonomia harmonizada DevOps |
| Resultado | Nível de maturidade da automação do pipeline por versão | Classificação das práticas DevOps nos cenários estudados |

A classificação da automação do pipeline é realizada pelo notebook, independentemente da interpretação assistida por IA.

[↑ Voltar ao sumário](#sumário)

---

## Interpretação assistida por IA

A Inteligência Artificial (IA) apoia a interpretação das evidências previamente extraídas e classificadas pelo notebook. Ela não realiza a identificação primária das práticas nem substitui a classificação determinística.

A interpretação é realizada em dois momentos: durante a análise individual de cada versão e após a consolidação dos resultados longitudinais de V1–V4.

### Padronização dos prompts

As interpretações individuais utilizam uma estrutura comum de prompt.

Os prompts individuais e longitudinal utilizam a mesma descrição textual da rubrica de classificação da maturidade da automação do pipeline.

A utilização de critérios comuns permite manter a correspondência entre a classificação determinística e os critérios apresentados à IA, reduzindo diferenças de interpretação decorrentes da utilização de instruções distintas entre as versões.

### Restrições da interpretação

Os prompts estabelecem regras destinadas a delimitar a atuação da IA. Entre as principais restrições estão:

- utilizar exclusivamente as evidências fornecidas pelo notebook;
- não produzir evidências adicionais;
- não recalcular ou substituir as classificações determinísticas;
- preservar a distinção entre evidências positivas, negativas e indeterminadas;
- distinguir configuração, orquestração e execução efetiva;
- não interpretar evolução tecnológica como aumento automático da maturidade da automação do pipeline;
- não considerar a evolução da maturidade como necessariamente crescente;
- não generalizar os resultados para a maturidade DevOps global do projeto, da equipe ou da organização.

A IA é utilizada para interpretar as evidências, verificar sua compatibilidade com a classificação determinística, contextualizar capacidades adicionais, identificar lacunas e limitações e apoiar a síntese dos resultados.

Caso seja identificada uma aparente inconsistência entre as evidências e a classificação, ela deve ser registrada como ponto de verificação, sem alteração do resultado determinístico.

### Interpretação longitudinal

A interpretação longitudinal utiliza exclusivamente o pacote estruturado de evidências e classificações determinísticas das quatro versões.

As interpretações individuais anteriormente produzidas pela IA não são utilizadas como entrada da interpretação longitudinal.

A chamada à API para interpretação longitudinal está condicionada à verificação da consistência das classificações, à aprovação dos testes de integração e regressão e à disponibilidade da rubrica comum e do pacote longitudinal de evidências.

Antes da chamada à API, é criada uma cópia independente dos resultados armazenados. Após o recebimento da resposta, o notebook verifica se esses resultados permanecem inalterados.

### Metadados da interpretação longitudinal

Para favorecer a rastreabilidade da interpretação assistida por IA, são registrados os seguintes metadados:

| Metadado | Finalidade |
|----------|------------|
| `executada` | Indicar se a interpretação foi concluída com sucesso. |
| `modelo_solicitado` | Identificar o modelo solicitado à API. |
| `modelo_retornado` | Identificar o modelo informado na resposta da API. |
| `esforco_raciocinio` | Registrar o esforço de raciocínio configurado. |
| `consistencia_computacional_verificada` | Registrar a verificação da consistência longitudinal. |
| `testes_integracao_regressao_aprovados` | Registrar a aprovação dos testes longitudinais. |
| `classificacoes_deterministicas_preservadas` | Indicar se os resultados armazenados permaneceram inalterados. |
| `response_id` | Identificar a resposta retornada pela API. |
| `response_status` | Registrar o estado da resposta. |
| `input_tokens` | Registrar a quantidade de tokens de entrada. |
| `output_tokens` | Registrar a quantidade de tokens de saída. |
| `total_tokens` | Registrar a quantidade total de tokens utilizados. |
| `erro` | Registrar eventual erro durante o procedimento. |

Esses metadados são apresentados no notebook de análise e preservados no relatório HTML.

### Limites da interpretação assistida por IA

> [!IMPORTANT]
> A interpretação assistida por IA constitui um mecanismo complementar de análise e não representa uma validação científica independente.

A aprovação dos testes computacionais e a preservação dos resultados determinísticos não garantem, isoladamente, a correção de todas as interpretações textuais produzidas pelo modelo.

As interpretações produzidas pela IA devem ser avaliadas criticamente pelo pesquisador, considerando as evidências disponíveis, os critérios de classificação e as limitações do estudo.

[↑ Voltar ao sumário](#sumário)

---

## Análise longitudinal V1–V4

Após a conclusão das análises individuais, os resultados das quatro versões são consolidados para permitir a comparação das práticas de automação do pipeline ao longo do período estudado.

### Verificação da consistência das classificações

Antes da consolidação dos resultados, a função de classificação determinística é reaplicada às evidências armazenadas de cada versão.

Os resultados obtidos são comparados com as classificações produzidas durante as análises individuais, considerando os seis campos retornados pela função de classificação:

- nível;
- classificação;
- motivo;
- lacunas;
- indeterminações;
- capacidades adicionais.

Essa verificação permite identificar eventuais divergências entre os resultados individuais e longitudinais, sem alterar as evidências ou as classificações originalmente armazenadas.

A continuidade da análise longitudinal está condicionada à aprovação dessa verificação.

### Consolidação dos resultados

Os resultados determinísticos são consolidados em cinco tabelas:

| Tabela | Finalidade |
|--------|------------|
| Matriz longitudinal de evidências | Comparar as 38 evidências técnicas das quatro versões, preservando a representação de três estados. |
| Caracterização tecnológica | Comparar o framework de destino, o SDK, a tecnologia e a versão configurada do banco de dados. |
| Classificação da automação do pipeline | Apresentar os níveis, as classificações e suas respectivas justificativas. |
| Evolução da classificação da automação do pipeline | Apresentar a sequência das classificações determinísticas ao longo das versões. |
| Detalhamento longitudinal das classificações | Comparar as lacunas, os critérios indeterminados e as capacidades adicionais de cada versão. |

As tabelas são produzidas a partir dos resultados armazenados, sem modificar os valores computacionais das evidências e das classificações.

As cinco tabelas podem ser consultadas no [notebook de análise](./notebooks/pipeline_technical_analysis_colab.ipynb) e no [relatório HTML](./reports/pipeline-technical-analysis.html).

### Comparação entre as versões

A comparação longitudinal permite identificar:

- práticas persistentes;
- capacidades identificadas em versões posteriores;
- mudanças ou descontinuidades de configuração e orquestração;
- lacunas persistentes;
- evidências indeterminadas;
- evolução da classificação da automação do pipeline;
- evolução tecnológica.

A identificação de uma capacidade em determinada versão, quando sua evidência era indeterminada em uma versão anterior, não comprova que essa capacidade tenha sido introduzida entre as duas versões.

Da mesma forma, a permanência de duas versões no mesmo nível de classificação não implica equivalência de suas características técnicas.

A evolução tecnológica também não representa, isoladamente, aumento da maturidade da automação do pipeline.

### Evolução das classificações

A comparação dos níveis atribuídos permite identificar situações de progressão, estabilidade ou regressão da classificação, quando os níveis das versões comparadas estão determinados.

As transições envolvendo classificações indeterminadas são interpretadas separadamente:

| Transição | Interpretação |
|-----------|---------------|
| Nível determinado para nível superior | Progressão da classificação. |
| Nível determinado para o mesmo nível | Estabilidade da classificação. |
| Nível determinado para nível inferior | Regressão da classificação. |
| Indeterminado para nível determinado | Passagem de uma classificação indeterminada para uma classificação determinada. |
| Nível determinado para indeterminado | Impossibilidade de determinar a evolução da classificação. |
| Indeterminado para indeterminado | Impossibilidade de determinar a evolução da classificação. |

Essas transições representam mudanças na classificação das práticas de automação observáveis nos artefatos analisados, não necessariamente mudanças na maturidade DevOps global do projeto.

### Preparação e validação das evidências longitudinais

Após a consolidação, os resultados determinísticos são organizados em um pacote estruturado de evidências longitudinais.

Esse pacote contém a identificação das versões e dos respectivos snapshots, a caracterização tecnológica, as evidências extraídas e os seis campos da classificação determinística.

As evidências e classificações são armazenadas no pacote em cópias independentes, preservando os resultados individuais. As interpretações individuais produzidas pela IA não são incluídas.

Antes da interpretação longitudinal assistida por IA, são executados testes de integração e regressão para verificar a consistência das classificações, a integridade do pacote de evidências, a estrutura do prompt e a preservação dos resultados determinísticos.

A interpretação longitudinal assistida por IA é realizada somente após a aprovação dessas verificações.

[↑ Voltar ao sumário](#sumário)

---

## Testes automatizados

![Testes automatizados](https://img.shields.io/badge/Testes-50%2F50_aprovados-brightgreen)
![Verificações complementares](https://img.shields.io/badge/Verificações-53%2F53_aprovadas-brightgreen)

Os notebooks incorporam testes automatizados destinados a verificar o comportamento dos mecanismos de classificação, a estruturação das evidências, a consistência dos resultados longitudinais e a integridade do relatório HTML.

Os testes estão organizados em quatro grupos, conforme sua finalidade.

### Testes do notebook de análise

| Grupo de testes | Quantidade | Finalidade |
|-----------------|-----------:|------------|
| Testes unitários da classificação determinística | 16 | Verificar o comportamento da função de classificação diante de diferentes combinações de evidências positivas, negativas e indeterminadas. |
| Testes unitários dos prompts individuais | 12 | Verificar a estrutura comum dos prompts e a inclusão das evidências, dos critérios e das restrições de interpretação. |
| Testes de integração e regressão da análise longitudinal | 10 | Verificar a consistência das classificações, a estruturação das evidências longitudinais, a estrutura do prompt e a preservação dos resultados armazenados. |
| **Total** | **38** | |

Os testes unitários são executados durante a preparação dos mecanismos comuns de análise.

Os testes de integração e regressão são executados após a consolidação dos resultados das quatro versões e antes da interpretação longitudinal assistida por IA.

### Testes do notebook de geração do HTML

| Grupo de testes | Quantidade | Finalidade |
|-----------------|-----------:|------------|
| Testes automatizados da geração do HTML | 12 | Verificar a aprovação das etapas anteriores, a integridade dos arquivos, a consistência dos metadados, a identificação de alterações nas tabelas e a preservação dos artefatos. |
| **Total** | **12** | |

Os testes são executados após a geração e a validação do relatório HTML, sem reexecutar o notebook de análise ou realizar uma nova conversão.

### Resultados dos testes automatizados

Na execução utilizada para produzir o relatório HTML, foram obtidos os seguintes resultados:

| Grupo de testes | Executados | Aprovados | Falhas | Erros |
|-----------------|-----------:|----------:|-------:|------:|
| Classificação determinística | 16 | 16 | 0 | 0 |
| Prompts individuais | 12 | 12 | 0 | 0 |
| Integração e regressão longitudinal | 10 | 10 | 0 | 0 |
| Geração do HTML | 12 | 12 | 0 | 0 |
| **Total** | **50** | **50** | **0** | **0** |

### Verificações complementares

Além dos testes automatizados, o notebook de geração do HTML realiza verificações complementares relacionadas à estrutura do notebook de análise, às saídas computacionais armazenadas e ao conteúdo exportado.

| Grupo de verificações | Verificadas | Aprovadas |
|-----------------------|------------:|----------:|
| Presença das seções obrigatórias do notebook de análise | 13 | 13 |
| Validação das saídas computacionais armazenadas | 16 | 16 |
| Validação da estrutura e do conteúdo do relatório HTML | 24 | 24 |
| **Total** | **53** | **53** |

O notebook de análise também realiza a verificação da consistência das classificações determinísticas das quatro versões, tendo sido confirmada a correspondência entre os resultados individuais e longitudinais de V1, V2, V3 e V4.

Os testes automatizados e as verificações complementares são contabilizados separadamente, pois possuem finalidades distintas e podem verificar aspectos comuns do procedimento.

### Independência da interpretação assistida por IA

Os testes automatizados e as verificações complementares não realizam chamadas à API da OpenAI.

A validação dos mecanismos computacionais pode, portanto, ser realizada sem solicitar novas interpretações ao modelo de IA.

### Escopo da validação

A aprovação dos testes e das verificações demonstra que os mecanismos computacionais apresentaram o comportamento esperado nos cenários avaliados.

Esses resultados contribuem para a confiabilidade, a rastreabilidade e a reprodutibilidade do procedimento de análise, mas não representam cobertura integral de todos os cenários possíveis.

> [!IMPORTANT]
> A validação computacional não substitui a avaliação científica dos critérios adotados, das evidências extraídas e das interpretações produzidas pela IA.

[↑ Voltar ao sumário](#sumário)

---

## Notebook de geração do HTML

**Artefato:** [`generate-analysis-html.ipynb`](./notebooks/generate-analysis-html.ipynb)

O arquivo `notebooks/generate-analysis-html.ipynb` contém o procedimento utilizado para gerar e validar a representação HTML do notebook de análise.

A geração utiliza as células de código, as células Markdown e as saídas computacionais previamente armazenadas no notebook de análise, sem reexecutá-lo e sem realizar novas chamadas à API da OpenAI.

O procedimento está organizado em sete etapas.

| Etapa | Finalidade |
|-------|------------|
| GH01 — Validação estrutural | Realizar o upload do notebook de análise, verificar a validade de sua estrutura e identificar a presença das seções obrigatórias. |
| GH02 — Validação das saídas computacionais | Verificar a presença e a consistência das saídas armazenadas, incluindo resultados individuais, classificações, tabelas longitudinais, testes e metadados. |
| GH03 — Configuração da geração | Definir o arquivo de saída, registrar as características do notebook de origem e calcular seu hash SHA-256. |
| GH04 — Conversão controlada | Converter o notebook para HTML utilizando o `nbconvert`, sem executar novamente suas células. |
| GH05 — Validação do HTML | Verificar a estrutura, o conteúdo exportado, a correspondência das tabelas e a integridade dos arquivos. |
| GH06 — Testes automatizados | Executar testes relacionados aos mecanismos de validação, à integridade dos artefatos e à preservação dos resultados. |
| Download validado | Disponibilizar o relatório HTML para download após a aprovação das etapas anteriores e a verificação final da integridade dos arquivos. |

### Fluxo de geração

O procedimento segue o fluxo apresentado a seguir:

```mermaid
flowchart TD
    A["Notebook de análise com saídas armazenadas"]
    B["GH01 — Validação estrutural"]
    C["GH02 — Validação das saídas computacionais"]
    D["GH03 — Configuração da geração"]
    E["GH04 — Conversão controlada"]
    F["GH05 — Validação do HTML"]
    G["GH06 — Testes automatizados"]
    H["Verificação final da integridade dos arquivos"]
    I["Download do relatório HTML validado"]

    A --> B --> C --> D --> E --> F --> G --> H --> I
```

A continuidade do procedimento está condicionada à aprovação das verificações realizadas nas etapas anteriores.

### Conversão controlada

A conversão é realizada utilizando o `nbconvert`, com a execução das células desabilitada e a preservação das células de código, das células Markdown e das saídas computacionais armazenadas.

O relatório é inicialmente gerado em um diretório temporário. Após a conclusão da conversão e as verificações iniciais, o arquivo gerado substitui o arquivo de saída, evitando que um relatório preexistente seja utilizado como resultado de uma conversão que não tenha sido concluída.

### Validação do conteúdo exportado

A validação do relatório HTML considera, entre outros aspectos:

- a quantidade de células exportadas;
- a presença das seções obrigatórias;
- os resultados dos testes automatizados;
- os resultados armazenados das quatro versões;
- a verificação da consistência das classificações;
- a correspondência do conteúdo das cinco tabelas longitudinais;
- a presença das seções da interpretação longitudinal assistida por IA;
- a correspondência dos metadados da interpretação longitudinal.

A comparação das tabelas considera seu conteúdo, incluindo as linhas e os valores das células, e não apenas sua presença no relatório.

### Integridade e rastreabilidade dos artefatos

São calculados hashes SHA-256 do notebook de análise e do relatório HTML para permitir a verificação da integridade dos arquivos.

Também são registrados metadados relacionados à geração, incluindo:

- identificação e tamanho do notebook de origem;
- quantidade de células de código e Markdown;
- identificação e tamanho do relatório HTML;
- hashes SHA-256 dos dois arquivos;
- versão do `nbconvert`;
- início, término e duração da conversão;
- resultados das verificações estruturais e das saídas computacionais;
- resultados da validação do HTML;
- resultados dos testes automatizados;
- preservação do notebook de origem;
- disponibilidade do relatório para download.

Antes da disponibilização do relatório, os hashes são novamente calculados e comparados com os valores anteriormente registrados.

Os metadados da geração são apresentados nas saídas computacionais do notebook de geração do HTML.

### Separação dos artefatos

Dessa forma, são separados três artefatos com finalidades distintas:

| Artefato | Finalidade |
|----------|------------|
| [Notebook de análise](./notebooks/pipeline_technical_analysis_colab.ipynb) | Extração, classificação, validação e interpretação das evidências, permitindo a reprodução do procedimento de análise. |
| [Notebook de geração do HTML](./notebooks/generate-analysis-html.ipynb) | Conversão, validação e verificação da integridade do relatório. |
| [Relatório HTML](./reports/pipeline-technical-analysis.html) | Consulta das evidências, dos procedimentos computacionais e dos resultados da análise. |

Essa separação permite gerar novamente o relatório HTML a partir dos resultados armazenados, sem alterar as evidências e classificações anteriormente produzidas e sem solicitar novas interpretações à IA.

> [!NOTE]
> A geração do relatório HTML não reexecuta o notebook de análise nem realiza novas chamadas à API da OpenAI.

[↑ Voltar ao sumário](#sumário)

---

## Relatório HTML

**Artefato:** [`pipeline-technical-analysis.html`](./reports/pipeline-technical-analysis.html)

O arquivo `reports/pipeline-technical-analysis.html` contém a representação estática do notebook de análise, incluindo as células de código, as células Markdown e as saídas computacionais armazenadas.

O relatório pode ser aberto diretamente em um navegador, permitindo a consulta aos procedimentos e resultados da análise sem a necessidade de executar o notebook no Google Colab ou realizar chamadas à API da OpenAI.

> [!TIP]
> O GitHub pode apresentar o código-fonte do arquivo HTML em vez de sua representação visual. Nesse caso, obtenha o arquivo e abra-o localmente em um navegador.

### Conteúdo do relatório

O relatório disponibiliza:

- critérios utilizados na análise;
- funções de extração e classificação das evidências;
- resultados dos testes unitários;
- caracterização tecnológica das quatro versões;
- evidências técnicas extraídas dos artefatos;
- classificações determinísticas e respectivas justificativas;
- interpretações individuais assistidas por IA;
- verificação da consistência das classificações;
- matriz longitudinal de evidências;
- evolução e detalhamento das classificações;
- resultados dos testes de integração e regressão;
- interpretação longitudinal assistida por IA;
- metadados da interpretação longitudinal.

### Correspondência com o notebook de análise

O relatório HTML é produzido a partir do notebook de análise com suas saídas computacionais previamente armazenadas.

Na geração do relatório, foram exportadas 73 células, distribuídas da seguinte forma:

| Tipo de célula | Notebook de análise | Relatório HTML |
|----------------|--------------------:|---------------:|
| Código | 62 | 62 |
| Markdown | 11 | 11 |
| **Total** | **73** | **73** |

Além da correspondência entre as quantidades de células, foram realizadas verificações relacionadas à presença das seções obrigatórias, às saídas computacionais, ao conteúdo das tabelas longitudinais e aos metadados da interpretação assistida por IA.

### Rastreabilidade do relatório

A identificação do notebook de origem, os hashes SHA-256 dos arquivos e os resultados das verificações realizadas durante a geração estão registrados nas saídas computacionais do notebook [`generate-analysis-html.ipynb`](./notebooks/generate-analysis-html.ipynb).

Essas informações permitem verificar a integridade dos artefatos e estabelecer a correspondência entre o notebook de análise utilizado e o relatório HTML produzido.

### Consulta e reprodução

| Objetivo | Artefato |
|----------|----------|
| Consultar os procedimentos e resultados da análise | [Relatório HTML](./reports/pipeline-technical-analysis.html) |
| Reproduzir a extração, classificação e interpretação das evidências | [Notebook de análise](./notebooks/pipeline_technical_analysis_colab.ipynb) |
| Gerar novamente a representação HTML a partir das saídas armazenadas | [Notebook de geração do HTML](./notebooks/generate-analysis-html.ipynb) |

[↑ Voltar ao sumário](#sumário)

---

## Reprodutibilidade

A organização dos artefatos e dos notebooks permite reproduzir o procedimento de análise em diferentes etapas, de acordo com a finalidade da reprodução.

São considerados três procedimentos:

| Procedimento | Artefato principal | Acesso à API da OpenAI |
|--------------|-------------------|------------------------|
| [Reprodução da análise determinística](#1-reprodução-da-análise-determinística) | Notebook de análise | Não requerido pelos mecanismos determinísticos, com ressalvas quanto à execução integral do notebook |
| [Reprodução da análise com interpretação assistida por IA](#2-reprodução-da-análise-com-interpretação-assistida-por-ia) | Notebook de análise | Necessário |
| [Regeneração do relatório HTML](#3-regeneração-do-relatório-html) | Notebook de geração do HTML | Não necessário |

### 1. Reprodução da análise determinística

Os mecanismos de extração e classificação determinística são independentes das respostas produzidas pela IA.

Para reproduzir exclusivamente esses mecanismos, propõe-se o seguinte procedimento:

1. Obtenha os artefatos técnicos disponibilizados nos diretórios [`V1 - MVP`](./V1%20-%20MVP/), [`V2`](./V2/), [`V3`](./V3/) e [`V4`](./V4/).
2. Abra o notebook [`pipeline_technical_analysis_colab.ipynb`](./notebooks/pipeline_technical_analysis_colab.ipynb) no [Google Colab](https://colab.research.google.com/).
3. Execute as células de configuração do ambiente e definição dos mecanismos comuns de análise que não dependam do acesso à API.
4. Execute os testes unitários da função de classificação determinística e da estrutura comum dos prompts.
5. Faça o upload dos artefatos correspondentes à V1.
6. Execute a identificação e a validação dos artefatos.
7. Execute a extração automática das evidências.
8. Execute a classificação determinística.
9. Armazene os resultados da versão, observando as dependências das células de armazenamento em relação às variáveis da interpretação assistida por IA.
10. Repita o procedimento de análise individual para V2, V3 e V4.
11. Execute a verificação da consistência das classificações individuais e longitudinais.
12. Execute a consolidação das evidências e a geração das tabelas longitudinais.
13. Execute a preparação do pacote longitudinal de evidências e do prompt.
14. Execute os testes de integração e regressão.

> [!WARNING]
> Embora os mecanismos de extração e classificação determinística sejam independentes das respostas produzidas pela IA, a execução integral do notebook sem chamadas à API ainda não foi validada de ponta a ponta.

O procedimento apresentado pode requerer ajustes nas dependências entre as células para permitir a execução exclusivamente determinística.

A validação realizada neste estudo considerou a execução completa do procedimento de análise, incluindo a interpretação assistida por IA.

### 2. Reprodução da análise com interpretação assistida por IA

Para reproduzir o procedimento completo de análise, incluindo a interpretação assistida por IA:

1. Configure o acesso à API da OpenAI no ambiente do [Google Colab](https://colab.research.google.com/), utilizando credenciais próprias e sem incorporá-las aos artefatos publicados.
2. Execute as etapas de preparação e validação dos mecanismos comuns de análise.
3. Execute a análise individual de cada versão.
4. Após a classificação determinística de cada versão, execute a estruturação das evidências, a preparação do prompt e a interpretação assistida por IA.
5. Armazene os resultados individuais das quatro versões.
6. Execute a verificação da consistência das classificações.
7. Execute a consolidação e a comparação longitudinal.
8. Prepare o pacote longitudinal de evidências e o prompt correspondente.
9. Execute os testes de integração e regressão.
10. Após a aprovação dos testes, execute a interpretação longitudinal assistida por IA.
11. Execute a apresentação dos metadados da interpretação longitudinal.
12. Salve o notebook de análise com as saídas computacionais armazenadas.

> [!WARNING]
> As chamadas à API podem gerar custos e dependem da disponibilidade do modelo utilizado.

Os prompts, as evidências estruturadas, os critérios de classificação e os metadados permitem reproduzir o procedimento de interpretação. Entretanto, novas chamadas à API não garantem a obtenção de respostas textualmente idênticas às disponibilizadas no relatório original.

### 3. Regeneração do relatório HTML

Para gerar novamente o relatório HTML sem reexecutar a análise:

1. Obtenha o arquivo [`pipeline_technical_analysis_colab.ipynb`](./notebooks/pipeline_technical_analysis_colab.ipynb) com as saídas computacionais armazenadas.
2. Abra o notebook [`generate-analysis-html.ipynb`](./notebooks/generate-analysis-html.ipynb) no [Google Colab](https://colab.research.google.com/).
3. Execute a etapa GH01 e faça o upload do notebook de análise.
4. Execute a etapa GH02 para validar as saídas computacionais armazenadas.
5. Execute a etapa GH03 para configurar a geração e registrar as características do notebook de origem.
6. Execute a etapa GH04 para realizar a conversão controlada para HTML.
7. Execute a etapa GH05 para validar a estrutura e o conteúdo exportado.
8. Execute a etapa GH06 para realizar os testes automatizados da geração.
9. Execute a célula de verificação final e download do relatório.
10. Abra o arquivo `pipeline-technical-analysis.html` em um navegador para consultar os resultados e verificar sua apresentação.

> [!NOTE]
> Esse procedimento não reexecuta as células do notebook de análise, não modifica suas evidências ou classificações e não realiza novas chamadas à API da OpenAI.

O notebook utilizado na geração deve conter as saídas computacionais exigidas pelas etapas de validação, incluindo as interpretações assistidas por IA e seus respectivos metadados.

### Condições de reprodução

A reprodução dos resultados determinísticos pressupõe a utilização dos mesmos artefatos técnicos, das mesmas funções de extração e dos mesmos critérios de classificação.

A execução das células deve respeitar a sequência estabelecida nos notebooks, considerando as dependências entre as etapas de preparação, análise, armazenamento e validação.

Alterações nos artefatos, nas funções de extração ou nos critérios de classificação podem produzir resultados diferentes daqueles apresentados no relatório original.

Diferenças nas versões das bibliotecas, nas ferramentas de conversão ou no ambiente de execução também podem produzir diferenças na representação dos resultados.

Os hashes SHA-256 registrados durante a geração permitem verificar a integridade dos arquivos disponibilizados. Entretanto, uma nova geração do HTML não implica necessariamente a obtenção de um arquivo com hash idêntico ao do relatório original.

A reprodutibilidade do procedimento deve, portanto, ser avaliada considerando a correspondência das evidências, das classificações e dos resultados computacionais, distinguindo-a da reprodução textual das interpretações assistidas por IA e da identidade binária dos arquivos gerados.

[↑ Voltar ao sumário](#sumário)

---

## Limitações

A interpretação dos resultados deve considerar o recorte temporal e técnico do estudo, a disponibilidade dos artefatos, os critérios de classificação adotados e as limitações dos mecanismos computacionais utilizados.

| Categoria | Escopo |
|-----------|--------|
| [Evidências técnicas](#limitações-das-evidências-técnicas) | Disponibilidade, abrangência e natureza dos artefatos analisados |
| [Classificação determinística](#limitações-da-classificação-determinística) | Critérios e escopo da rubrica |
| [Análise longitudinal](#limitações-da-análise-longitudinal) | Recorte temporal e comparação entre versões |
| [Interpretação assistida por IA](#limitações-da-interpretação-assistida-por-ia) | Imprecisões, inferências e variabilidade das respostas |
| [Validação computacional](#limitações-da-validação-computacional) | Abrangência dos testes e verificações |
| [Geração do relatório HTML](#limitações-da-geração-do-relatório-html) | Correspondência do conteúdo exportado e integridade dos arquivos |

### Limitações das evidências técnicas

A análise está limitada aos artefatos disponibilizados para cada versão. Arquivos de configuração demonstram capacidades declaradas, mas não necessariamente sua execução efetiva.

Dessa forma:

- Dockerfile e Docker Compose não comprovam, isoladamente, deploy automatizado;
- scripts de preparação do ambiente não comprovam automação de deploy;
- mecanismos de observabilidade não representam, isoladamente, automação de entrega;
- a configuração do Renovate não comprova sua execução efetiva;
- a espera pelo Quality Gate não comprova seu caráter bloqueante;
- a versão configurada do PostgreSQL não comprova a versão efetivamente executada em determinado ambiente;
- a ausência de evidências de deploy, promoção ou rollback nos artefatos não comprova que essas atividades não ocorram por mecanismos externos ao escopo analisado.

Quando necessária, a comprovação da execução efetiva depende de evidências adicionais, como logs, histórico de pipelines, branches, Merge Requests ou registros de implantação.

A sanitização dos artefatos também delimita as informações disponibilizadas para análise e verificação por outros pesquisadores.

### Limitações da classificação determinística

A rubrica utilizada foi estabelecida especificamente para classificar as práticas de automação do pipeline observáveis nos artefatos técnicos analisados.

Os níveis atribuídos não representam, isoladamente, a maturidade DevOps global do projeto, da equipe ou da organização.

A classificação considera os critérios confirmados pelas evidências disponíveis. Dessa forma, o nível atribuído representa o maior nível confirmado, não necessariamente o maior nível de automação existente no ambiente organizacional.

A utilização dos mesmos critérios nas quatro versões favorece a comparação longitudinal, mas não elimina as limitações decorrentes da disponibilidade e da abrangência dos artefatos.

Versões classificadas no mesmo nível podem apresentar diferenças nas capacidades técnicas identificadas.

### Limitações da análise longitudinal

A análise longitudinal considera quatro snapshots do sistema estudado e não contempla necessariamente todas as alterações realizadas entre as entregas.

A identificação de uma capacidade em uma versão posterior não permite afirmar que ela tenha sido introduzida naquele período quando as evidências das versões anteriores são indeterminadas.

Da mesma forma, mudanças nas classificações devem ser interpretadas considerando os critérios utilizados e as evidências disponíveis em cada versão.

A comparação longitudinal permite identificar mudanças nas práticas de automação observáveis, mas não estabelece, isoladamente, relações de causalidade entre essas mudanças e os resultados organizacionais.

### Limitações da interpretação assistida por IA

A IA é utilizada como mecanismo complementar de interpretação das evidências previamente extraídas e classificadas.

Apesar da utilização de prompts padronizados, critérios comuns e restrições de interpretação, as respostas produzidas podem apresentar imprecisões, ambiguidades ou inferências não suficientemente sustentadas pelas evidências.

A preservação dos resultados determinísticos não garante a correção de todas as interpretações textuais produzidas.

Além disso, novas chamadas à API podem produzir respostas diferentes, mesmo quando utilizados os mesmos dados de entrada e parâmetros de configuração.

As interpretações assistidas por IA devem ser avaliadas criticamente pelo pesquisador e não constituem validação científica independente dos resultados.

### Limitações da validação computacional

Os testes automatizados e as verificações complementares permitem avaliar o comportamento dos mecanismos computacionais nos cenários considerados.

Entretanto, sua aprovação não implica:

- cobertura integral de todos os cenários possíveis;
- ausência de erros nas funções de extração;
- completude das evidências identificadas;
- validade científica independente da rubrica de classificação;
- correção integral das interpretações assistidas por IA;
- possibilidade de generalização dos resultados para outros projetos ou organizações.

A verificação da consistência longitudinal demonstra a correspondência computacional entre as classificações individuais e longitudinais, mas não constitui uma avaliação independente da adequação dos critérios utilizados.

A execução integral do notebook de análise sem chamadas à API ainda não foi validada de ponta a ponta.

### Limitações da geração do relatório HTML

A validação do relatório HTML verifica sua estrutura, a presença das seções e saídas computacionais exigidas, a correspondência das tabelas e dos metadados avaliados e a integridade dos arquivos.

Essas verificações não representam uma comparação exaustiva de todo o conteúdo textual exportado e não substituem a inspeção visual do relatório em um navegador.

Os hashes SHA-256 permitem verificar a integridade dos arquivos disponibilizados, mas não comprovam, isoladamente, a validade científica dos resultados.

### Considerações sobre as limitações

Os mecanismos de extração, classificação, interpretação e validação foram organizados para favorecer a transparência, a rastreabilidade, a auditabilidade e a reprodutibilidade do procedimento.

Esses mecanismos contribuem para a redução de inconsistências computacionais e interpretativas, mas não eliminam as limitações inerentes à natureza das evidências, ao recorte temporal e aos critérios adotados no estudo.

[↑ Voltar ao sumário](#sumário)

---

## Finalidade

Os artefatos são disponibilizados como material complementar ao estudo para favorecer:

| Princípio | Finalidade |
|-----------|------------|
| **Transparência** | Disponibilização dos procedimentos, critérios e resultados utilizados na análise. |
| **Rastreabilidade** | Associação entre os artefatos técnicos, os snapshots, as evidências e as classificações. |
| **Auditabilidade** | Possibilidade de examinar os mecanismos computacionais e as justificativas das classificações. |
| **Reprodutibilidade** | Possibilidade de reproduzir o procedimento de análise, respeitando suas condições e limitações. |
| **Verificabilidade** | Possibilidade de verificar os resultados computacionais e a integridade dos artefatos disponibilizados. |

Os resultados devem ser interpretados dentro do recorte temporal e técnico definido no estudo.

---

### Navegação

| Destino | Acesso |
|---------|--------|
| README principal do repositório | [Voltar ao repositório](../README.md) |
| Sumário deste documento | [Voltar ao sumário](#sumário) |
| Artefatos técnicos e notebooks | [Acesso rápido](#acesso-rápido) |
| Resultados da análise | [Relatório HTML](./reports/pipeline-technical-analysis.html) |
| Procedimentos de reprodução | [Reprodutibilidade](#reprodutibilidade) |

---

*Material complementar ao estudo de caso sobre a adoção de práticas DevOps na modernização de sistemas legados.*

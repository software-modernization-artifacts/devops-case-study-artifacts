
# Instanciação da Taxonomia DevOps

Este diretório contém as representações da instanciação da taxonomia
harmonizada de DevOps proposta por Díaz et al. (2024), utilizada como
instrumento analítico no estudo de caso sobre a modernização de
sistemas legados em uma instituição pública brasileira.

A instanciação foi realizada considerando dois cenários: o cenário
legado e o cenário modernizado. A utilização da mesma taxonomia
permite comparar as práticas DevOps identificadas nos dois cenários,
considerando as perspectivas Team, Management e Technology.

## Estrutura do diretório

```text
instantiation/
├── README.md
├── legacy/
│   ├── taxonomy_instantiation_legacy.pdf
│   └── taxonomy_instantiation_legacy.png
└── modernization/
    ├── taxonomy_instantiation_modernization.pdf
    └── taxonomy_instantiation_modernization.png
```

## Cenário legado

A instanciação do cenário legado representa as condições
organizacionais e tecnológicas identificadas antes das ações
de modernização dos sistemas analisados.

Nesse cenário, observa-se a predominância da especialização
funcional das equipes, a utilização de tecnologias heterogêneas,
o compartilhamento limitado de conhecimentos, responsabilidades
e ferramentas, além da realização predominantemente manual das
atividades de desenvolvimento e operação.

![Instanciação da taxonomia DevOps no cenário legado](legacy/taxonomy_instantiation_legacy.png)

**Arquivos disponíveis:**

- [Diagrama do cenário legado — PDF](legacy/taxonomy_instantiation_legacy.pdf)
- [Diagrama do cenário legado — PNG](legacy/taxonomy_instantiation_legacy.png)

## Cenário modernizado

A instanciação do cenário modernizado representa as condições
identificadas durante a modernização dos sistemas legados e a
consolidação de suas funcionalidades no Portal Histórico RH.

A adoção de uma arquitetura e de uma plataforma corporativas
favoreceu a integração das ferramentas utilizadas nas atividades
de desenvolvimento e operação, o compartilhamento de conhecimentos
e responsabilidades e o alinhamento dos objetivos das equipes
em torno do produto.

Entretanto, permaneceram limitações relacionadas à autonomia
das equipes, à gestão integrada do ciclo de vida do produto
e à automação das atividades de desenvolvimento e operação.

![Instanciação da taxonomia DevOps no cenário modernizado](modernization/taxonomy_instantiation_modernization.png)

**Arquivos disponíveis:**

- [Diagrama do cenário modernizado — PDF](modernization/taxonomy_instantiation_modernization.pdf)
- [Diagrama do cenário modernizado — PNG](modernization/taxonomy_instantiation_modernization.png)

## Convenções de representação

Os diagramas utilizam a notação UML, tomando como referência
a estrutura conceitual da taxonomia harmonizada de DevOps.

A representação contempla:

- classes e classes abstratas;
- atributos e operações;
- interfaces;
- associações e multiplicidades;
- relacionamentos de generalização;
- classes de associação;
- enumerações;
- notas explicativas.

Os nomes dos elementos da taxonomia são mantidos em inglês,
de modo a favorecer sua correspondência com o modelo conceitual
utilizado como referência.

Os valores atribuídos aos atributos e às operações representam
as classificações realizadas a partir das evidências disponíveis
em cada cenário.

As notas explicativas apresentam informações complementares
sobre as características organizacionais e tecnológicas
identificadas no estudo de caso. Essas notas não constituem
novas classes ou relacionamentos da taxonomia original.

A presença de uma classe, interface ou relacionamento no
diagrama não implica, isoladamente, a existência da estrutura
organizacional correspondente ou a adoção da prática DevOps
representada.

## Correspondência com a matriz de classificação

Os valores apresentados nos diagramas possuem como referência
a matriz de classificação disponibilizada no seguinte arquivo:

- [devops_classification.xlsx](../classification/devops_classification.xlsx)

A matriz contempla 60 classificações em cada cenário,
distribuídas entre as três perspectivas da taxonomia:

| Perspectiva | Cenário legado | Cenário modernizado |
|---|---:|---:|
| Team | 42 | 42 |
| Management | 10 | 10 |
| Technology | 8 | 8 |
| **Total** | **60** | **60** |

Os valores das enumerações utilizados na instanciação estão
organizados na aba `Enumerations` da matriz de classificação.

A utilização da mesma estrutura conceitual e dos mesmos
critérios de classificação nos dois cenários permite
identificar as mudanças e permanências nas práticas DevOps
durante o processo de modernização.

## Rastreabilidade das classificações

As classificações apresentadas nos diagramas estão associadas
às justificativas registradas na matriz de classificação.

Essas justificativas utilizam identificadores específicos
para cada cenário:

| Identificador | Descrição |
|---|---|
| `LM_XX` | Justificativas associadas ao cenário legado. |
| `M_XX` | Justificativas associadas ao cenário modernizado. |

A matriz estabelece a correspondência entre os elementos
da taxonomia, os valores atribuídos e as justificativas
associadas às evidências observadas no estudo.

```mermaid
flowchart TD
    A[Evidências empíricas] --> B[Justificativas LM_XX e M_XX]
    B --> C[Matriz de classificação]
    C --> D[Instanciação do cenário legado]
    C --> E[Instanciação do cenário modernizado]
    D --> F[Comparação entre os cenários]
    E --> F
    F --> G[Identificação das lacunas nas práticas DevOps]
```

As evidências complementares utilizadas na análise estão
disponíveis nos seguintes diretórios:

- [evidence/](../../evidence/): fontes empíricas sanitizadas
  e relatórios de evidências quantitativas;
- [pipeline/](../../pipeline/): artefatos técnicos utilizados
  na análise longitudinal das versões V1--V4.

## Consistência interna dos artefatos

A correspondência entre os valores registrados na matriz
de classificação e os valores apresentados nos diagramas
constitui um critério de consistência interna dos artefatos.

A matriz e os diagramas possuem funções complementares:

- a matriz registra as classificações e suas justificativas;
- os diagramas representam os elementos da taxonomia,
  seus relacionamentos e os valores atribuídos;
- as evidências empíricas fundamentam a análise realizada
  no estudo de caso.

A verificação da correspondência entre esses artefatos
não substitui a validação independente das classificações
atribuídas.

## Formatos de disponibilização

Os diagramas são disponibilizados nos formatos PDF e PNG.

| Formato | Finalidade |
|---|---|
| PDF | Inspeção detalhada dos elementos, relacionamentos e valores atribuídos durante a instanciação. |
| PNG | Visualização direta dos diagramas no repositório e consulta à sua estrutura geral. |

Recomenda-se a utilização dos arquivos PDF para a análise
detalhada dos diagramas, considerando a quantidade de
elementos representados.

Os arquivos PNG possuem fundo branco para favorecer
a visualização dos diagramas independentemente do tema
utilizado na interface do GitHub.

## Escopo e limitações

A instanciação representa as práticas DevOps identificadas
a partir das evidências disponíveis no contexto e no recorte
temporal do estudo de caso.

A ausência de determinada prática indica que sua adoção
não foi identificada pelas evidências consideradas na análise.

As mudanças observadas entre os cenários não estabelecem,
isoladamente, relações de causalidade entre as ações de
modernização e a adoção das práticas DevOps.

A quantidade de classificações alteradas não constitui
um índice de maturidade DevOps, uma vez que os elementos
da taxonomia possuem naturezas e critérios de classificação
distintos.

Os resultados não representam uma avaliação geral da
maturidade DevOps da instituição e não devem ser
generalizados para sistemas, equipes ou períodos não
abrangidos pelo estudo.

A validação independente das classificações e a reinstanciação
periódica da taxonomia constituem oportunidades de
continuidade da pesquisa.

## Relação com o ciclo de evolução da maturidade DevOps

A comparação entre as instanciações permite identificar
lacunas nas práticas DevOps e subsidiar o planejamento
de melhorias nas dimensões organizacionais e tecnológicas.

Essa utilização da taxonomia está relacionada à proposta
de avaliação e evolução incremental da maturidade DevOps,
apresentada no seguinte documento:

- [Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps](../evolution-cycle/README.md)

O ciclo constitui uma proposta de continuidade da pesquisa
e ainda não foi validado empiricamente em sua totalidade.

## Referência conceitual

Díaz et al. (2024). Harmonizing DevOps taxonomies — A grounded
theory study. Journal of Systems and Software.

Material suplementar da taxonomia original:

- [Repositório dos autores — versão V1.0.0](https://github.com/jdiazfernandez/devops_taxonomies.github.io/tree/V1.0.0)
- [Material de replicação — Zenodo](https://doi.org/10.5281/zenodo.6948397)

---

[Retornar à documentação da taxonomia DevOps](../README.md)

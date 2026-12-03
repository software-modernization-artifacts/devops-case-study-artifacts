
# Instanciação da Taxonomia DevOps

Este diretório reúne os artefatos utilizados na instanciação da
taxonomia DevOps adotada no estudo de caso e apresenta uma proposta
para sua utilização no acompanhamento da evolução da maturidade
sociotécnica.

A taxonomia é utilizada como instrumento analítico para caracterizar as
práticas DevOps observadas no contexto da modernização de sistemas
legados, permitindo comparar o cenário legado com o cenário modernizado.

## Estrutura do diretório

```text
taxonomy/
├── README.md
├── classification/
│   ├── devops_classification.xlsx
│   └── devops_classification.xlt
├── instantiation/
│   ├── legacy/
│   │   ├── taxonomy_instantiation_legacy.pdf
│   │   └── taxonomy_instantiation_legacy.png
│   └── modernization/
│       ├── taxonomy_instantiation_modernization.pdf
│       └── taxonomy_instantiation_modernization.png
└── evolution-cycle/
    └── README.md
```

## Classificação da taxonomia

O diretório [classification/](classification/) contém a instanciação
da taxonomia DevOps utilizada na análise do estudo de caso.

Os arquivos `devops_classification.xlsx` e `devops_classification.xlt`
disponibilizam o mesmo conteúdo em dois formatos de arquivo, com o
objetivo de facilitar sua abertura e reutilização em diferentes
configurações de software.

Eles não representam versões, etapas ou classificações diferentes.

Embora o formato `.xlt` seja tecnicamente um formato de modelo do
Microsoft Excel, neste repositório ele é disponibilizado como uma
representação alternativa do mesmo conteúdo presente no arquivo `.xlsx`.

A classificação registra as práticas avaliadas e as justificativas
associadas às evidências observadas no estudo.

As justificativas recebem identificadores `LM_XX` e `M_XX`,
correspondentes, respectivamente, aos cenários de legado e
modernização. Esses identificadores são utilizados para estabelecer
rastreabilidade entre as evidências empíricas, a classificação da
taxonomia e a análise apresentada no artigo.

## Instanciação da taxonomia

O diretório [instantiation/](instantiation/) contém representações
visuais da aplicação da taxonomia aos dois cenários considerados
no estudo:

- cenário legado;
- cenário modernizado.

As representações são disponibilizadas nos formatos PDF e PNG para
facilitar tanto a inspeção detalhada quanto a visualização direta no
repositório.

### Cenário legado

O diretório [instantiation/legacy/](instantiation/legacy/) contém:

- [taxonomy_instantiation_legacy.pdf](instantiation/legacy/taxonomy_instantiation_legacy.pdf)
- [taxonomy_instantiation_legacy.png](instantiation/legacy/taxonomy_instantiation_legacy.png)

Esses arquivos apresentam a instanciação da taxonomia para o cenário
anterior às ações de modernização analisadas no estudo.

### Cenário modernizado

O diretório [instantiation/modernization/](instantiation/modernization/) contém:

- [taxonomy_instantiation_modernization.pdf](instantiation/modernization/taxonomy_instantiation_modernization.pdf)
- [taxonomy_instantiation_modernization.png](instantiation/modernization/taxonomy_instantiation_modernization.png)

Esses arquivos apresentam a instanciação correspondente ao cenário
modernizado considerado no recorte temporal do estudo.

O cenário modernizado representa o estado observado no recorte temporal
da pesquisa e não deve ser interpretado como o estado final do processo
de modernização, que permanece em evolução.

## Comparação entre os cenários

A aplicação da mesma taxonomia aos dois cenários permite realizar uma
comparação estruturada:

```mermaid
flowchart TD
    A[Cenário legado] --> B[Instanciação da taxonomia]
    B --> C[Ações de modernização]
    C --> D[Instanciação da taxonomia]
    D --> E[Cenário modernizado]
```

A comparação possui caráter descritivo e analítico. A presença de
determinada prática no cenário modernizado não implica, isoladamente,
que a modernização tenha causado sua adoção.

Da mesma forma, a ausência de determinada prática indica que ela não foi
identificada pelas evidências disponíveis no recorte analisado.

## Ciclo de avaliação e evolução da maturidade DevOps

O diretório [evolution-cycle/](evolution-cycle/) apresenta uma
proposta de utilização da taxonomia DevOps como instrumento de
diagnóstico e de orientação da evolução incremental das práticas.

A proposta considera a identificação das lacunas, o planejamento
das melhorias, a evolução das práticas e a reinstanciação periódica
da taxonomia, associada à validação independente das classificações.

A representação visual do ciclo e a descrição de suas etapas estão
disponíveis no seguinte documento:

- [Ciclo Proposto de Avaliação e Evolução da Maturidade DevOps](evolution-cycle/README.md)

O ciclo constitui uma proposta de continuidade da pesquisa e ainda
não foi validado empiricamente em sua totalidade.

## Rastreabilidade

A classificação utiliza identificadores `LM_XX` e `M_XX` para
relacionar as justificativas dos cenários de legado e modernização,
respectivamente, às evidências utilizadas na análise.

```mermaid
flowchart TD
    A[Artefato ou evidência empírica] --> B[Justificativa: LM_XX ou M_XX]
    B --> C[Classificação da prática DevOps]
    C --> D[Instanciação da taxonomia]
    D --> E[Resultado discutido no artigo]
```

Os códigos `LM_XX` e `M_XX` possuem finalidade distinta dos
identificadores `Q_XX` utilizados nas evidências quantitativas:

| Identificador | Finalidade |
|---|---|
| `LM_XX` | Justificativas associadas às evidências do cenário legado. |
| `M_XX` | Justificativas associadas às evidências do cenário modernizado. |
| `Q_XX` | Indicadores quantitativos utilizados na caracterização empírica do estudo. |

Essa separação permite distinguir a classificação sociotécnica das
evidências quantitativas descritivas e observacionais.

## Relação com os demais artefatos

Os artefatos deste diretório devem ser interpretados em conjunto com as
demais evidências disponibilizadas no repositório:

- [pipeline/](../pipeline/) contém os artefatos técnicos utilizados na
  análise longitudinal das versões V1--V4;
- [evidence/](../evidence/) contém as fontes empíricas sanitizadas e os
  relatórios de evidências quantitativas;
- [taxonomy/](../taxonomy/) contém a classificação sociotécnica, as
  representações da instanciação da taxonomia DevOps e a proposta de
  acompanhamento da evolução da maturidade.

## Sanitização e anonimização

Os artefatos destinados à disponibilização pública devem ser sanitizados
para preservar o anonimato da instituição e dos participantes do estudo.

Informações capazes de identificar direta ou indiretamente a
organização, seus participantes, sistemas internos ou infraestrutura
devem ser removidas ou substituídas por valores neutros quando
necessário.

A sanitização deve preservar as classificações, justificativas e
evidências técnicas necessárias à compreensão dos resultados.

Os artefatos originais não sanitizados devem permanecer fora do
repositório público.

## Escopo de interpretação

A instanciação representa as práticas identificadas a partir das
evidências disponíveis no período analisado.

Os resultados devem ser interpretados dentro do contexto e do recorte
temporal do estudo de caso.

A classificação não representa uma avaliação geral de maturidade DevOps
da instituição e não deve ser generalizada para sistemas, equipes ou
períodos não abrangidos pelas evidências analisadas.

O ciclo de avaliação e evolução da maturidade DevOps constitui uma
proposta para trabalhos futuros, não devendo ser interpretado como
um procedimento integralmente executado ou validado no estudo de caso.

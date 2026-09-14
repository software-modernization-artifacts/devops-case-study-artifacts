# Instanciação da Taxonomia DevOps

Este diretório reúne os artefatos utilizados na instanciação da
taxonomia DevOps adotada no estudo de caso.

A taxonomia é utilizada como instrumento analítico para caracterizar as
práticas DevOps observadas no contexto da modernização de sistemas
legados, permitindo comparar o cenário legado com o cenário modernizado.

## Estrutura do diretório

taxonomy/
├── README.md
├── classification/
│   ├── devops_classification.xlsx
│   └── devops_classification.xlt
└── instantiation/
    ├── legacy/
    │   ├── taxonomy_instantiation_legacy.pdf
    │   └── taxonomy_instantiation_legacy.png
    └── modernization/
        ├── taxonomy_instantiation_modernization.pdf
        └── taxonomy_instantiation_modernization.png

## Classificação da taxonomia

O diretório `classification/` contém a instanciação da taxonomia DevOps
utilizada na análise do estudo de caso.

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

As justificativas recebem identificadores `M_XX`, utilizados para
estabelecer rastreabilidade entre as evidências empíricas, a
classificação da taxonomia e a análise apresentada no artigo.

## Instanciação da taxonomia

O diretório `instantiation/` contém representações visuais da aplicação
da taxonomia aos dois cenários considerados no estudo:

-   cenário legado;
-   cenário modernizado.

As representações são disponibilizadas nos formatos PDF e PNG para
facilitar tanto a inspeção detalhada quanto a visualização direta no
repositório.

### Cenário legado

O diretório `instantiation/legacy/` contém:

-   `taxonomy_instantiation_legacy.pdf`
-   `taxonomy_instantiation_legacy.png`

Esses arquivos apresentam a instanciação da taxonomia para o cenário
anterior às ações de modernização analisadas no estudo.

### Cenário modernizado

O diretório `instantiation/modernization/` contém:

-   `taxonomy_instantiation_modernization.pdf`
-   `taxonomy_instantiation_modernization.png`

Esses arquivos apresentam a instanciação correspondente ao cenário
modernizado considerado no recorte temporal do estudo.

O cenário modernizado representa o estado observado no recorte temporal
da pesquisa e não deve ser interpretado como o estado final do processo
de modernização, que permanece em evolução.

## Comparação entre os cenários

A aplicação da mesma taxonomia aos dois cenários permite realizar uma
comparação estruturada:

cenário legado
      ↓
instanciação da taxonomia
      ↓
ações de modernização
      ↓
instanciação da taxonomia
      ↓
cenário modernizado

A comparação possui caráter descritivo e analítico. A presença de
determinada prática no cenário modernizado não implica, isoladamente,
que a modernização tenha causado sua adoção.

Da mesma forma, a ausência de determinada prática indica que ela não foi
identificada pelas evidências disponíveis no recorte analisado.

## Rastreabilidade

A classificação utiliza identificadores `M_XX` para relacionar as
justificativas às evidências utilizadas na análise.

artefato ou evidência empírica
        ↓
justificativa (M_XX)
        ↓
classificação da prática DevOps
        ↓
instanciação da taxonomia
        ↓
resultado discutido no artigo

Os códigos `M_XX` possuem finalidade distinta dos identificadores `Q_XX`
utilizados nas evidências quantitativas:

-   `M_XX` --- justificativas e evidências utilizadas na instanciação da
    taxonomia;
-   `Q_XX` --- indicadores quantitativos utilizados na caracterização
    empírica do estudo.

Essa separação permite distinguir a classificação sociotécnica das
evidências quantitativas descritivas e observacionais.

## Relação com os demais artefatos

Os artefatos deste diretório devem ser interpretados em conjunto com as
demais evidências disponibilizadas no repositório:

-   `pipeline/` contém os artefatos técnicos utilizados na análise
    longitudinal das versões V1--V4;
-   `evidence/` contém as fontes empíricas sanitizadas e os relatórios
    de evidências quantitativas;
-   `taxonomy/` contém a classificação sociotécnica e as representações
    da instanciação da taxonomia DevOps.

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

# Evidências Empíricas

Este diretório reúne as evidências empíricas utilizadas para apoiar a
caracterização quantitativa do estudo de caso longitudinal.

As evidências são organizadas de forma a distinguir as fontes empíricas
sanitizadas, disponibilizadas para verificação, dos relatórios
produzidos a partir dessas fontes.

## Estrutura do diretório

evidence/
├── README.md
└── quantitative/
    ├── reports/
    │   ├── portal-usage-evidence.pdf
    │   └── gitlab-pipeline-evidence.pdf
    │
    └── sources/
        ├── portal/
        │   ├── portal-dashboard-sanitized.png
        │   └── audit-log-sanitized.png
        │
        └── gitlab/
            ├── pipelines-sanitized.pdf
            ├── repository-graph-complete-sanitized.pdf
            ├── issue-board-sanitized.pdf
            └── commits/
                ├── commits-01-sanitized.atom
                ├── commits-02-sanitized.atom
                ├── commits-03-sanitized.atom
                ├── commits-04-sanitized.atom
                ├── commits-05-sanitized.atom
                └── commits-06-sanitized.atom

## Evidências quantitativas

As evidências quantitativas estão organizadas em dois conjuntos
principais: uso operacional do portal modernizado e histórico do
pipeline de integração.

### Evidências de uso do Portal

O diretório `quantitative/sources/portal/` contém capturas sanitizadas
das interfaces administrativas do sistema modernizado.

Essas fontes sustentam os seguintes indicadores:

  ID     Indicador
  ------ ------------------------------------------------
  Q_01   Usuários cadastrados
  Q_02   Usuários ativos nos últimos 30 dias
  Q_03   Usuários ativos nos últimos 7 dias
  Q_04   Total de logs apresentado pelo dashboard
  Q_05   Registros disponibilizados no Log de Auditoria

A análise correspondente está documentada em:

`quantitative/reports/portal-usage-evidence.pdf`

### Evidências do pipeline de integração

O diretório `quantitative/sources/gitlab/` contém evidências históricas
sanitizadas provenientes do repositório de software e do ambiente de
integração contínua.

A análise quantitativa do pipeline utiliza um recorte temporal encerrado
no pipeline `#7435`.

Essas fontes sustentam os seguintes indicadores:

  ID     Indicador
  ------ -------------------------------------------
  Q_06   Pipelines incluídos no período analisado
  Q_07   Pipelines apresentados com status Warning
  Q_08   Pipelines apresentados com status Passed
  Q_09   Execuções agendadas do Renovate
  Q_10   Pipelines de merge associados ao Renovate
  Q_11   Duração mediana dos pipelines
  Q_12   Duração média dos pipelines
  Q_13   Menor duração observada
  Q_14   Maior duração observada

A análise correspondente está documentada em:

`quantitative/reports/gitlab-pipeline-evidence.pdf`

O Repository Graph, o Issue Board e os arquivos sanitizados de commits
são mantidos como evidências complementares da evolução e da
rastreabilidade do repositório.

Essas fontes não são utilizadas, isoladamente, para inferir frequência
de implantação, lead time, taxa de falha de mudanças ou tempo de
recuperação.

## Rastreabilidade

Os indicadores quantitativos utilizam identificadores `Q_XX` para
estabelecer a rastreabilidade entre as fontes empíricas, os relatórios
de evidência e os resultados apresentados no artigo.

A cadeia de rastreabilidade adotada é:

fonte empírica sanitizada
        ↓
indicador quantitativo (Q_XX)
        ↓
relatório de evidências
        ↓
resultado reportado no artigo

Os identificadores `Q_XX` possuem finalidade distinta dos códigos `M_XX`
utilizados na instanciação da taxonomia DevOps.

Os códigos `M_XX` identificam justificativas e evidências relacionadas à
classificação sociotécnica, enquanto os códigos `Q_XX` identificam
evidências quantitativas utilizadas na caracterização empírica do
estudo.

## Interpretação das evidências

Os indicadores disponibilizados neste diretório possuem natureza
quantitativa, descritiva e observacional.

Eles complementam as evidências técnicas e organizacionais utilizadas no
estudo, mas não devem ser interpretados isoladamente como demonstração
de causalidade ou melhoria de desempenho decorrente da adoção de
práticas DevOps.

Em particular, execuções de pipelines, commits, merges e tags não são
considerados equivalentes a implantações em produção.

Os indicadores também não constituem, por si só, as métricas DORA de
frequência de implantação, lead time for changes, change failure rate ou
tempo de recuperação.

## Sanitização e anonimização

Todos os artefatos disponibilizados publicamente neste diretório foram
sanitizados antes da publicação.

Quando presentes, foram removidos ou substituídos por valores neutros:

-   nomes e identificadores de pessoas;
-   endereços de e-mail;
-   fotografias e avatares;
-   nomes, marcas e identificadores institucionais;
-   URLs internas;
-   endereços de rede e informações de infraestrutura;
-   nomes de branches capazes de identificar participantes;
-   identificadores específicos do repositório;
-   credenciais, tokens e outras informações sensíveis.

A sanitização foi restrita aos elementos identificáveis ou
desnecessários à verificação das evidências.

Os valores quantitativos e as informações técnicas necessárias à análise
foram preservados.

Os artefatos originais não sanitizados permanecem exclusivamente no
arquivo privado da pesquisa e não fazem parte deste repositório público.

## Escopo de reprodutibilidade

Os artefatos disponibilizados neste diretório permitem verificar as
observações quantitativas utilizadas no estudo dentro dos limites
impostos pela anonimização e pela proteção das informações
institucionais.

O conjunto público não fornece acesso ao ambiente de produção, sistemas
internos, dados pessoais, credenciais ou outras informações
organizacionais restritas.

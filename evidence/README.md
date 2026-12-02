# Evidências Empíricas

Este diretório reúne as evidências empíricas utilizadas para apoiar a
caracterização quantitativa e temporal do estudo de caso longitudinal.

As evidências são organizadas de forma a distinguir as fontes empíricas
sanitizadas, disponibilizadas para verificação, dos relatórios
produzidos a partir dessas fontes.

## Estrutura do diretório

```text
evidence/
├── README.md
├── quantitative/
│   ├── portal-usage-evidence.pdf
│   └── gitlab-pipeline-evidence.pdf
│
└── sources/
    ├── portal/
    │   ├── portal_dashboard_sanitized.png
    │   └── audit_log_sanitized.png
    │
    └── gitlab/
        ├── pipelines-sanitized.pdf
        ├── repository-graph-complete-sanitized.pdf
        ├── issue_boards_sanitized.pdf
        └── commits/
            └── commits-sanitized.txt
```

## Evidências quantitativas

As evidências quantitativas estão organizadas em dois conjuntos
principais: uso operacional do portal modernizado e histórico do
pipeline de integração.

### Evidências de uso do Portal

O diretório `sources/portal/` contém capturas sanitizadas
das interfaces administrativas do sistema modernizado.

Essas fontes sustentam os seguintes indicadores:

| ID | Indicador |
|---|---|
| Q_01 | Usuários cadastrados |
| Q_02 | Usuários ativos nos últimos 30 dias |
| Q_03 | Usuários ativos nos últimos 7 dias |
| Q_04 | Total de logs apresentado pelo dashboard |
| Q_05 | Registros disponibilizados no Log de Auditoria |

A análise correspondente está documentada em:

[portal-usage-evidence.pdf](quantitative/portal-usage-evidence.pdf)

### Evidências do pipeline de integração

O diretório `sources/gitlab/` contém evidências históricas
sanitizadas provenientes do repositório de software e do ambiente de
integração contínua.

A análise quantitativa do pipeline utiliza um recorte temporal encerrado
no pipeline `#7435`.

Essas fontes sustentam os seguintes indicadores:

| ID | Indicador |
|---|---|
| Q_06 | Pipelines incluídos no período analisado |
| Q_07 | Pipelines apresentados com status Warning |
| Q_08 | Pipelines apresentados com status Passed |
| Q_09 | Execuções agendadas do Renovate |
| Q_10 | Pipelines de merge associados ao Renovate |
| Q_11 | Duração mediana dos pipelines |
| Q_12 | Duração média dos pipelines |
| Q_13 | Menor duração observada |
| Q_14 | Maior duração observada |

A análise correspondente está documentada em:

[gitlab-pipeline-evidence.pdf](quantitative/gitlab-pipeline-evidence.pdf)

O Repository Graph, o Issue Board e o histórico sanitizado de commits
são mantidos como evidências complementares da evolução e da
rastreabilidade do repositório.

Essas fontes não são utilizadas, isoladamente, para inferir frequência
de implantação, lead time, taxa de falha de mudanças ou tempo de
recuperação.

## Evidências da evolução temporal

### Histórico de commits

O arquivo [commits-sanitized.txt](sources/gitlab/commits/commits-sanitized.txt)
contém 367 registros de commits extraídos do histórico da branch
principal do repositório de software.

A extração considerou o período de 01/09/2025 a 09/09/2026,
com registros compreendidos entre 03/09/2025 e 09/09/2026.

O histórico foi extraído por meio do comando `git log` e
posteriormente submetido a um procedimento de sanitização utilizando
PowerShell.

A extração foi realizada com o seguinte comando:

```powershell
git -c i18n.logOutputEncoding=UTF-8 log origin/main --since="2025-09-01T00:00:00-03:00" --until="2026-09-09T23:59:59-03:00" --pretty=format:"%H|%aI|%cI|%s"
```

O resultado foi armazenado em um arquivo de acesso restrito,
posteriormente utilizado como entrada para o procedimento de
sanitização.

Cada registro contém quatro campos separados pelo caractere `|`:

| Campo | Identificador Git | Descrição |
|---|---|---|
| Commit hash | `%H` | Identificador do commit |
| Author date | `%aI` | Data de autoria do commit |
| Committer date | `%cI` | Data registrada pelo responsável pelo commit |
| Subject | `%s` | Descrição resumida do commit |

As datas foram preservadas no formato ISO 8601, incluindo
as informações de fuso horário.

O arquivo foi disponibilizado com codificação UTF-8.

O histórico consolidado substitui os seis arquivos anteriormente
disponibilizados no formato Atom.

Essa evidência complementa a caracterização temporal das entregas
V1–V4, permitindo identificar registros associados à incorporação
de funcionalidades, integração de código, gerenciamento de
dependências e evolução das práticas DevOps.

As datas dos commits representam atividades registradas no
repositório de software e não necessariamente as datas de
disponibilização das funcionalidades em produção.

## Rastreabilidade

Os indicadores quantitativos utilizam identificadores `Q_XX` para
estabelecer a rastreabilidade entre as fontes empíricas, os relatórios
de evidência e os resultados apresentados no artigo.

A cadeia de rastreabilidade adotada é:

```text
fonte empírica sanitizada
        ↓
indicador quantitativo (Q_XX)
        ↓
relatório de evidências
        ↓
resultado reportado no artigo
```

Os identificadores `Q_XX` possuem finalidade distinta dos códigos
`LM_XX` e `M_XX` utilizados na instanciação da taxonomia DevOps.

Os códigos `LM_XX` e `M_XX` identificam justificativas e evidências
relacionadas à classificação sociotécnica dos cenários de legado e
modernização, respectivamente, enquanto os códigos `Q_XX` identificam
evidências quantitativas utilizadas na caracterização empírica do
estudo.

O histórico de commits complementa essa rastreabilidade ao permitir
a identificação de registros associados à evolução funcional e
tecnológica do sistema durante o período analisado.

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

Os artefatos disponibilizados publicamente neste diretório foram
submetidos a procedimentos de sanitização antes da publicação.

Esses procedimentos buscaram remover ou substituir por valores neutros,
quando identificados:

- nomes e identificadores de pessoas;
- endereços de e-mail;
- fotografias e avatares;
- nomes, marcas e identificadores institucionais;
- URLs internas;
- endereços de rede e informações sensíveis de infraestrutura;
- nomes de branches capazes de identificar participantes;
- credenciais, tokens e outras informações sensíveis.

No histórico de commits, os nomes identificados dos participantes
foram substituídos por identificadores pseudonimizados, como `[DEV_01]`,
`[DEV_02]` e demais códigos equivalentes.

Os hashes, as datas e as informações técnicas necessárias à análise
foram preservados para favorecer a rastreabilidade das evidências.

A sanitização reduz a exposição de informações identificáveis,
mas não constitui garantia de anonimização integral.

Os artefatos originais não sanitizados permanecem sob acesso restrito
e não integram o conjunto público de evidências.

## Escopo de reprodutibilidade

Os artefatos disponibilizados neste diretório permitem verificar as
observações quantitativas e temporais utilizadas no estudo dentro
dos limites impostos pela sanitização e pela proteção das informações
institucionais.

A reprodução integral do procedimento de extração e sanitização
depende do acesso autorizado ao repositório original e às regras
privadas de substituição.

O conjunto público não fornece acesso direto ao ambiente de produção
ou aos sistemas internos da organização.
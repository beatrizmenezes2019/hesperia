# Evidências — Etapa 3 (análise estática inicial)

Projeto analisado: `create-hesperia`, commit `746644b` (versão 1.0.0-alpha.3).
Ferramenta: SonarQube for IDE (extensão da SonarSource para VS Code), análise local.
Ambiente: Windows, VS Code. Data: 30/11/2026.

Resultado: 5 problemas, todos de manutenibilidade — 1 em `cli.ts` e 4 em `creator.ts`.

| Regra              | Problema                                                              | Local                      |
| ------------------ | --------------------------------------------------------------------- | -------------------------- |
| `typescript:S3776` | Complexidade cognitiva 19, acima do limite de 15, em `parseArguments` | `cli.ts` Ln 18, Col 9      |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 65, Col 4  |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 70, Col 19 |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 72, Col 6  |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 77, Col 6  |

| Arquivo                     | O que mostra                                                                                                                |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `01-sonarqube-baseline.png` | Painel com os 5 problemas e a descrição da regra S3776, com os pontos que somam a complexidade cognitiva marcados no código |
| `02-regra-S9382.png`        | Descrição da regra S9382 e a primeira ocorrência, na linha 65                                                               |

As duas regras são classificadas como Maintainability: S3776 como _Adaptability issue_
e S9382 como _Intentionality issue / Not efficient_. Nenhum bug ou vulnerabilidade
foi apontado.

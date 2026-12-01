# Evidências — Etapa 7 (análise estática após a refatoração)

Projeto analisado: `create-hesperia`, commit `433a485` da `main`, após o merge dos PRs #2, #3 e #4.
Ferramenta: SonarQube for IDE (extensão da SonarSource para VS Code), análise local.
Ambiente: Windows, Bun 1.4.5, VS Code. Data: 01/12/2026.

Resultado: **nenhum problema apontado**, contra 5 na linha de base do commit `746644b`.

| Arquivo                   | O que mostra                                                                                                                                                 |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `01-sonarqube-depois.png` | Painel do SonarQube com "No SonarQube issues to display", com `cli.ts` e `creator.ts` abertos e sem contador de problemas nas abas                           |
| `02-testes-depois.png`    | Suíte de testes após a refatoração: 8 aprovados, 0 falhas, 64 asserções — o mesmo resultado de antes, confirmando que o comportamento externo foi preservado |

Comparar com `../etapa3/01-sonarqube-baseline.png`, onde as abas mostravam 1 problema em `cli.ts`
e 4 em `creator.ts`.

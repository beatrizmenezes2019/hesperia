# Evidências — Etapa 2 (leitura de código e dívida técnica)

Projeto analisado: `create-hesperia`, commit `746644b` (versão 1.0.0-alpha.3).
Ambiente: Windows, Bun 1.4.5. Data: 30/11/2026.

| Arquivo                   | O que mostra                                                                                                            | Item              |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------- |
| `01-testes-cobertura.png` | 8 testes aprovados, 0 falhas; `creator.ts` com 74,07% de linhas e 75,00% de funções; linhas 57–58 e 83–96 sem cobertura | Linha de base; D8 |
| `02-B3-acentos.png`       | O destino "Gestão de Ações" gera o pacote `gest-o-de-a-es`                                                              | B3                |
| `03-B4-opcoes.png`        | `--help` tratado como opção desconhecida; `--host` repetido é aceito sem aviso                                          | B4                |
| `04-B1-cancelamento.png`  | Ctrl+C no menu: a pasta é criada (`True`) e fica vazia (`0`)                                                            | B1                |

B2 (falha no meio da escrita deixa o destino parcialmente preenchido) foi reproduzido
no Linux com Bun 1.4.4; o print no Windows ainda está pendente.

Os mesmos testes rodados no Linux com Bun 1.4.4 produziram números idênticos.

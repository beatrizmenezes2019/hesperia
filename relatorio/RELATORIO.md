# Projeto Final da Disciplina — Relatório

**Universidade Federal de Goiás — Instituto de Informática**
Engenharia de Software — Implantação e Entrega de Software (INF0468) — 2026/2
Professora: Sofia Larissa da Costa Paiva

> **Situação:** as oito etapas estão concluídas. A versão final do trabalho está na tag `v2.0.0`.
> Atualizado em 01/12/2026.

| Item                    | Informação                                                                |
| ----------------------- | ------------------------------------------------------------------------- |
| Grupo                   | Beatriz Menezes de Oliveira, Werberth Lins, Erick                         |
| Projeto analisado       | Hesperia — pacote `create-hesperia`, a CLI que cria projetos do framework |
| Repositório do grupo    | <https://github.com/beatrizmenezes2019/hesperia>                          |
| Repositório de origem   | <https://github.com/hesperia-js/hesperia>                                 |
| Commit da linha de base | `746644b` — versão 1.0.0-alpha.3                                          |
| Tag da versão inicial   | `v1.0.0`                                                                  |
| Ambiente de medição     | Windows, Bun 1.4.5, VS Code com SonarQube for IDE                         |

**Escopo da análise.** O pacote `create-hesperia` foi escolhido por ser um ponto crucial do
projeto: é a porta de entrada do framework e grava arquivos diretamente na máquina de quem o usa.
Foram lidos os quatro arquivos de `src/` — `cli.ts` (111 linhas), `creator.ts` (98),
`templates/elysia.ts` (9) e `templates/frontend.ts` (15) — além da suíte de testes
`tests/tooling/create-hesperia.test.ts`.

---

## Etapa 1 — Projeto no GitHub e tag de versão

O projeto já possuía uma primeira versão, desenvolvida por um integrante do grupo. Foi criado um
fork público sob a conta do grupo, copiando apenas o branch `main` para manter o repositório
legível, e nele foi publicada a tag `v1.0.0` apontando para o commit `746644b`. A tag marca o
código intocado, antes de qualquer alteração, e é a referência da comparação da etapa 7.

---

## Etapa 2 — Leitura de código e dívida técnica

**Técnica aplicada: leitura baseada em checklist (CBR).** A escolha se justifica pelo tamanho do
módulo e pelo número de revisores: um checklist é sistemático, cobre o código por inteiro e é
viável para um revisor. Sua limitação conhecida é depender da abrangência da lista, motivo pelo
qual os itens foram escritos a partir dos temas da disciplina — coesão, acoplamento, duplicação,
tratamento de erros e testabilidade. Dos nove itens verificados, sete apontaram problemas.

| Item | Pergunta de verificação                                  | Resultado  |  Achados   |
| :--: | -------------------------------------------------------- | :--------: | :--------: |
|  C1  | Os nomes expressam a intenção?                           |   Atende   |     —      |
|  C2  | Cada função é curta e tem uma responsabilidade?          | Não atende |   D1, D3   |
|  C3  | O código está livre de duplicação?                       | Não atende | D2, D3, D7 |
|  C4  | As dependências são explícitas e fracas?                 | Não atende |   D4, D5   |
|  C5  | Os valores fixos estão centralizados?                    | Não atende |   D2, D6   |
|  C6  | Erros deixam estado consistente e mensagem útil?         | Não atende | B1, B2, B4 |
|  C7  | Entradas-limite são tratadas?                            | Não atende |   B3, B4   |
|  C8  | Arquivos do usuário ficam protegidos contra sobrescrita? |   Atende   |     —      |
|  C9  | O código é testável e a cobertura é medida?              | Não atende |   D5, D8   |

Foram identificados **8 itens de dívida técnica (D)** e **4 grupos de defeitos (B)**. A distinção é
deliberada: dívida técnica se resolve por refatoração, que preserva o comportamento observável,
enquanto defeito exige correção que muda o comportamento. Por isso os itens B ficam fora dos pull
requests de refatoração da etapa 5.

### Dívida técnica identificada

| ID  | Problema e evidência                                                                           | Local                                     | Prioridade | Tratamento                    |
| :-: | ---------------------------------------------------------------------------------------------- | ----------------------------------------- | :--------: | ----------------------------- |
| D1  | `parseArguments` valida opções e destino no mesmo laço: 46 linhas, complexidade ciclomática 12 | `cli.ts` 18–63                            |    Alta    | Extract Function              |
| D2  | Opções de host repetidas em quatro lugares: tipo, validação, mensagens e menu                  | `creator.ts` 8; `cli.ts` 10, 35–39, 74–82 |    Alta    | Fonte única em constante      |
| D3  | `writeProject` monta a lista e grava os arquivos, com dois laços quase iguais                  | `creator.ts` 43–80                        |    Alta    | Extract Function              |
| D5  | `Bun.spawn` chamado direto; o teste precisa substituir a função global                         | `creator.ts` 87; teste 312–321            |   Média    | Injeção de dependência        |
| D8  | `cli.ts` fica fora da cobertura, porque roda em subprocesso nos testes                         | teste 45–57                               |   Média    | Testar as funções diretamente |
| D4  | Lista fixa dos arquivos com placeholder; um modelo novo pode ser esquecido                     | `creator.ts` 17                           |   Baixa    | Declarar junto do modelo      |
| D6  | Versões fixas repetidas nos dois `package.json` dos modelos                                    | `templates/*/package.json`                |   Baixa    | Gerar na publicação           |
| D7  | Criação e limpeza de pasta temporária repetidas nos 8 testes                                   | arquivo de teste                          |   Baixa    | Extract Function              |

### Defeitos reproduzidos

Os quatro defeitos abaixo foram reproduzidos em cópia temporária do projeto, no Windows com Bun
1.4.5 e no Linux com Bun 1.4.4, com resultados idênticos.

| ID  | Defeito observado                                                                                                                                                                             | Local                     | Prioridade |
| :-: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- | :--------: |
| B2  | Uma falha no meio da escrita deixa o destino parcialmente preenchido, e a nova tentativa é recusada com _Destination must be empty_: o usuário fica sem saída, a não ser apagar a pasta à mão | `creator.ts` 62–79        |    Alta    |
| B1  | Ctrl+C ou Ctrl+D no menu de integração deixa uma pasta vazia no disco, porque o destino é criado antes da pergunta                                                                            | `cli.ts` 93–94            |   Média    |
| B3  | Acentos viram hífen na normalização do nome: _Gestão de Ações_ gera o pacote `gest-o-de-a-es`                                                                                                 | `creator.ts` 19–27        |   Média    |
| B4  | `--help` é tratado como opção desconhecida; um destino que já é arquivo mostra o erro cru `EEXIST`; `--host` repetido é aceito sem aviso                                                      | `cli.ts`; `creator.ts` 33 |   Baixa    |

### Evidências da etapa 2

![Suíte de testes e cobertura](../evidencias/etapa2/01-testes-cobertura.png)

_Figura 1 — Suíte de testes do creator: 8 aprovados, 0 falhas. A cobertura de `creator.ts` é de
74,07% de linhas e 75,00% de funções. As linhas 57–58 e 83–96 constam como não cobertas mesmo
sendo exercitadas, o que evidencia D8._

![Defeito B1](../evidencias/etapa2/04-B1-cancelamento.png)

_Figura 2 — Defeito B1: após Ctrl+C no menu, `Test-Path` responde `True` e a contagem de itens é
`0`, ou seja, a pasta foi criada e ficou vazia._

![Defeito B3](../evidencias/etapa2/02-B3-acentos.png)

_Figura 3 — Defeito B3: o destino "Gestão de Ações" gera o pacote `gest-o-de-a-es`._

![Defeito B4](../evidencias/etapa2/03-B4-opcoes.png)

_Figura 4 — Defeito B4: `--help` recusado como opção desconhecida e `--host` repetido aceito sem
aviso._

---

## Etapa 3 — Análise estática: linha de base

**Ferramenta: SonarQube for IDE**, extensão da SonarSource para o VS Code, que aplica as regras do
SonarQube localmente. A opção pela análise local, e não pelo SonarQube Cloud, teve duas razões
técnicas: a análise automática da nuvem declara não suportar monorepos, e este repositório é um
monorepo; e ela não pode conviver com uma análise do Sonar dentro da pipeline, sob pena de falhar
o build, o que restringiria a etapa 4.

A análise apontou **5 problemas, todos de manutenibilidade**, sendo 1 em `cli.ts` e 4 em
`creator.ts`. **Nenhum bug e nenhuma vulnerabilidade.**

| Regra              | Problema apontado                                                     | Local              | Item |
| ------------------ | --------------------------------------------------------------------- | ------------------ | :--: |
| `typescript:S3776` | Complexidade cognitiva 19, acima do limite de 15, em `parseArguments` | `cli.ts` Ln 18     |  D1  |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 65 |  D3  |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 70 |  D3  |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 72 |  D3  |
| `typescript:S9382` | `await` dentro de laço                                                | `creator.ts` Ln 77 |  D3  |

**Convergência entre inspeção humana e análise automática.** A ferramenta apontou, por conta
própria, exatamente as duas funções que a leitura por checklist já havia destacado:
`parseArguments`, de D1, e `writeProject`, de D3, onde estão as quatro ocorrências de `await`. Os
dois métodos, aplicados de forma independente, convergiram para o mesmo diagnóstico.

**Decisão registrada sobre a regra S9382.** As quatro ocorrências não serão corrigidas
automaticamente. A regra sugere paralelizar as escritas com `Promise.all`, mas as flags `wx` e
`COPYFILE_EXCL` fazem a gravação falhar quando o arquivo já existe, e é a execução sequencial que
limita quantos arquivos são criados antes do erro. Em paralelo, todos começariam, e o estado
parcial descrito em B2 ficaria maior. O apontamento da ferramenta é válido quanto à eficiência,
mas aplicá-lo pioraria a robustez: a decisão cabe a quem leu o código.

### Complexidade por função

A tabela abaixo foi medida à parte, com a regra `complexity` do ESLint 10.1.0 sobre o JavaScript
transpilado, e confirma D1 por uma segunda métrica. Complexidade cognitiva e ciclomática medem
coisas diferentes — a primeira pesa o aninhamento, a segunda conta caminhos independentes — e
ambas apontam a mesma função.

| Função                  | Arquivo      | Intervalo | Tamanho | Complexidade |
| ----------------------- | ------------ | :-------: | :-----: | :----------: |
| **`parseArguments`**    | `cli.ts`     |   18–63   |   46    |    **12**    |
| `chooseHostIntegration` | `cli.ts`     |   65–89   |   25    |      7       |
| **`writeProject`**      | `creator.ts` |   43–80   |   38    |      6       |
| `installDependencies`   | `creator.ts` |   83–98   |   16    |      2       |
| `prepareProject`        | `creator.ts` |   30–40   |   11    |      2       |
| `packageNameFor`        | `creator.ts` |   19–27   |    9    |      2       |

### Evidências da etapa 3

![Linha de base da análise estática](../evidencias/etapa3/01-sonarqube-baseline.png)

_Figura 5 — Linha de base da análise estática no commit `746644b`: os cinco problemas, com regra,
arquivo e linha, e a descrição da regra S3776. No código, os marcadores numerados mostram os
pontos que somam a complexidade cognitiva._

![Regra S9382](../evidencias/etapa3/02-regra-S9382.png)

_Figura 6 — Regra S9382 e a primeira das quatro ocorrências, na linha 65 de `creator.ts`._

---

## Etapa 4 — Pipeline de CI/CD

O grupo reaproveitou a [pipeline do Hesperia no fork](../.github/workflows/ci.yml), executada pelo
GitHub Actions. Ela dispara ao abrir, atualizar ou reabrir um PR para `main` ou `release/*`, em
pushes para `main` e em pushes de tags `v*`. Assim, novos commits enviados a um PR aberto
disparam nova verificação. A configuração não executa CI em branches sem PR aberto nem garante
uma execução separada para cada commit quando vários são enviados em um único push.

### Sequência de verificação

1. Fazer checkout da revisão em teste e instalar as dependências com
   `bun install --frozen-lockfile`. O setup fixa Node.js e Bun; o lockfile mantém a instalação
   reproduzível.
2. Executar `bun run build` para compilar os pacotes do workspace usados nas etapas seguintes.
3. Executar, nesta ordem, `bun run typecheck`, `bun run lint` e `bun run fmt:check`. Essas
   verificações barram problemas de tipos, lint e formatação antes das suítes mais demoradas.
4. Empacotar e salvar o candidato quando selecionado, para testar os mesmos arquivos gerados na
   pipeline. Executar os testes escolhidos conforme o impacto da alteração, incluindo
   `bun test --timeout=60000 tests/package` e as suítes Golden com Playwright quando aplicáveis.
   A verificação de `main` solicita o modo completo.
5. Consolidar os resultados no job `Required`, que falha se a verificação não for aprovada.

### Subida da aplicação e entrega contínua

O job **Installed package candidate** testa os pacotes empacotados pela própria pipeline.
O [teste da CLI](../tests/package/create-hesperia-installed.test.ts) gera um projeto com
`create-hesperia`, inicia seu servidor de preview e verifica que a página responde com HTTP 200
e HTML. Nas suítes **Golden**, o Playwright inicia um servidor local com `bun run serve`, espera
`/health` responder e exercita aplicações de teste reais no navegador. A subida ocorre no runner
do GitHub Actions, sem exposição pública.

A estratégia adotada no trabalho foi **entrega contínua**: o CI gera o artefato
`release-candidate` e testa os pacotes empacotados, sem publicar automaticamente a aplicação ou
os pacotes como parte desta validação. O workflow de release do projeto original é separado.

### Evidência da execução

O [CI do PR #3 (D2), revisão `eee9ce1`, de 01/12/2026](https://github.com/beatrizmenezes2019/hesperia/actions/runs/46712216928)
concluiu com sucesso no job final [Required](https://github.com/beatrizmenezes2019/hesperia/actions/runs/46712216928/job/142893969520).
O job Installed package candidate passou em
[Ubuntu](https://github.com/beatrizmenezes2019/hesperia/actions/runs/46712216928/job/142874840294)
e [Windows](https://github.com/beatrizmenezes2019/hesperia/actions/runs/46712216928/job/142874840356).
As seis combinações Golden de sistema operacional e navegador passaram, incluindo
[Chromium no Ubuntu](https://github.com/beatrizmenezes2019/hesperia/actions/runs/46712216928/job/142875053663).

O [CI do push para `main` após o merge do PR #4 (D3), revisão `433a485`](https://github.com/beatrizmenezes2019/hesperia/actions/runs/46725177076) também concluiu com sucesso. Nesse push, passaram o job final Required, os testes do pacote instalado no Ubuntu e no Windows e as seis combinações Golden.

---

## Etapas 5 e 6 — Refatoração e execução da pipeline

As três dívidas técnicas prioritárias identificadas nas etapas 2 e 3 (**D1**, **D2** e **D3**) foram tratadas em pull requests separados no fork do grupo (`beatrizmenezes2019/hesperia`), cada um aplicando uma técnica específica de refatoração e preservando integralmente o comportamento observável da CLI e a suíte de testes existente (8 testes aprovados, 0 falhas). Em conformidade com a decisão registrada na etapa 3, nenhuma refatoração alterou a execução sequencial (`await` em laço) de `writeProject` referente à regra `typescript:S9382`.

### Pull Request 1 — Refatoração de `parseArguments` (D1)

- **Branch:** `refactor/extract-function-cli`
- **Item de dívida técnica resolvido:** `D1` — Alta complexidade cognitiva (19, acima do limite de 15 do SonarQube na regra `typescript:S3776`) e alta complexidade ciclomática (12, medida pelo ESLint) na função `parseArguments` (`packages/create-hesperia/src/cli.ts`), que acumulava a leitura de flags, validação do argumento `--host` e validação do argumento posicional `destination` no mesmo laço.
- **Técnica de refatoração aplicada:** _Extract Function_ (Extração de Função).
- **Alterações realizadas:** A validação da opção `--host` e a validação do caminho de destino foram extraídas para duas funções auxiliares dedicadas com responsabilidade única — `parseHostOption` e `parseDestinationArgument`. Com isso, `parseArguments` passou a atuar apenas como coordenadora do laço de leitura dos argumentos, eliminando o aninhamento excessivo e o apontamento `typescript:S3776` no SonarQube for IDE sem alterar nenhuma mensagem de erro ou comportamento da CLI.
- **Execução da pipeline (Etapa 6):** sem execução registrada nas evidências deste relatório. A branch utilizada, `refactor/extract-function-cli`, não segue o padrão `feature/`, `fix/` ou `release/` que o próprio workflow valida — convenção que o grupo passou a respeitar já no pull request seguinte.

### Pull Request 2 — Centralização das opções de integração (D2)

- **Branch:** `fix/centralize-host-integrations`
- **Item de dívida técnica resolvido:** `D2` — Duplicação dos literais mágicos `"elysia"` e `"none"` espalhados entre `packages/create-hesperia/src/creator.ts` e `packages/create-hesperia/src/cli.ts` (na definição do tipo `HostIntegration`, na validação da opção `--host` e nas mensagens de uso e erro).
- **Técnica de refatoração aplicada:** _Replace Magic Literal_ (Centralização em fonte única de verdade).
- **Alterações realizadas:** Criada a constante imutável `HOST_INTEGRATIONS = ["elysia", "none"] as const` e a função de guarda de tipo `isHostIntegration` em `creator.ts`, derivando o tipo `HostIntegration` diretamente dessa constante. Em `cli.ts`, o texto de ajuda (`usage`), as mensagens de erro e a validação de entrada passaram a consumir `HOST_INTEGRATIONS` e `isHostIntegration` dinamicamente, eliminando a repetição manual de valores fixos.
- **Execução da pipeline (Etapa 6):** Aprovada (`Success`) no GitHub Actions na execução `#6` do workflow `ci.yml` (Figura 7).

### Pull Request 3 — Refatoração de `writeProject` (D3)

- **Branch:** `fix/extract-function-write-project`
- **Item de dívida técnica resolvido:** `D3` — Baixa coesão e mistura de responsabilidades na função `writeProject` (`packages/create-hesperia/src/creator.ts`), que acumulava em um mesmo bloco a montagem da lista de arquivos dos templates (`frontend` e `elysia`), a criação recursiva de diretórios, a substituição de _placeholders_ (`HESPERIA_PROJECT_NAME`) e a cópia binária dos arquivos estáticos.
- **Técnica de refatoração aplicada:** _Extract Function_ (Extração de Função).
- **Alterações realizadas:** O fluxo interno de `writeProject` foi decomposto em duas funções auxiliares: `collectTemplateFiles`, responsável por resolver o mapa de arquivos conforme a integração selecionada, e `writeTemplateFile`, responsável por garantir o diretório de destino e gravar ou copiar cada arquivo individualmente mantendo as flags de proteção contra sobrescrita (`flag: "wx"` e `COPYFILE_EXCL`). Conforme definido na etapa 3, o laço sequencial em `writeProject` foi mantido deliberadamente para garantir o comportamento determinístico em caso de falha de escrita.
- **Execução da pipeline (Etapa 6):** Aprovada (`Success`) no GitHub Actions na execução `#8` do workflow `ci.yml` (Figura 8).

### Evidências da etapa 6

![Execução da pipeline no PR 2 (D2)](../evidencias/etapa6/02-ci-pr-D2.jpg)

_Figura 7 — Execução #6 da pipeline (`ci.yml`) com status `Success` no Pull Request #3 (`fix/centralize-host-integrations`, referente à refatoração D2)._

![Execução da pipeline no PR 3 (D3)](../evidencias/etapa6/03-ci-pr-D3.jpg)

_Figura 8 — Execução #8 da pipeline (`ci.yml`) com status `Success` no Pull Request #4 (`fix/extract-function-write-project`, referente à refatoração D3)._

---

## Etapa 7 — Nova análise estática e comparação

Após o merge dos três pull requests, a análise foi repetida com a mesma ferramenta, nos mesmos
arquivos e com a mesma versão do Bun. O resultado: **nenhum problema apontado**, contra cinco na
linha de base.

| Métrica                                   | Fonte             | Antes (`746644b`) | Depois (`433a485`) |
| ----------------------------------------- | ----------------- | :---------------: | :----------------: |
| Problemas apontados (total)               | SonarQube for IDE |         5         |       **0**        |
| S3776 — complexidade cognitiva            | SonarQube for IDE |         1         |       **0**        |
| S9382 — `await` em laço                   | SonarQube for IDE |         4         |       **0**        |
| Bugs e vulnerabilidades                   | SonarQube for IDE |         0         |         0          |
| Maior complexidade ciclomática por função | ESLint            |        12         |       **7**        |
| Complexidade de `parseArguments`          | ESLint            |        12         |       **5**        |
| Complexidade de `writeProject`            | ESLint            |         6         |       **2**        |
| Testes aprovados / falhos                 | Bun 1.4.5         |       8 / 0       |       8 / 0        |
| Cobertura de linhas, `creator.ts`         | Bun 1.4.5         |      74,07%       |       75,38%       |
| Cobertura de funções, `creator.ts`        | Bun 1.4.5         |      75,00%       |       71,43%       |
| Linhas de `cli.ts` + `creator.ts`         | —                 |        209        |        240         |

### Leitura dos números

A função mais complexa do módulo deixou de ser `parseArguments`, com 12, e passou a ser
`chooseHostIntegration`, com 7 — que não era alvo de nenhum pull request. Isso confirma que os
três itens priorizados na etapa 2 eram de fato os gargalos: resolvidos eles, o teto de
complexidade do módulo caiu quase pela metade.

Dois números pioraram, e ambos eram previstos. O total de linhas subiu de 209 para 240, porque
extrair função cria assinaturas e chamadas novas; é a razão de a comparação olhar a complexidade
por função, e não o tamanho do arquivo. E a cobertura de funções caiu de 75,00% para 71,43%,
embora a de linhas tenha subido: o denominador aumentou, pois há mais funções para cobrir com a
mesma suíte. Nenhum caminho deixou de ser testado; a métrica apenas ficou mais exigente — o que
reforça D8, que já apontava a medição de cobertura como frágil neste módulo.

### Uma ressalva honesta sobre os quatro avisos S9382

Os cinco apontamentos desapareceram, mas por motivos diferentes. O **S3776** saiu porque o
problema que a regra media foi de fato resolvido: a complexidade cognitiva de `parseArguments`
caiu para dentro do limite. Os quatro **S9382**, porém, saíram porque as chamadas `await` que a
regra apontava foram para dentro de `writeTemplateFile`, que não tem laço. O `writeProject`
continua percorrendo os arquivos e gravando um de cada vez: a escrita permanece sequencial,
exatamente como o grupo decidiu na etapa 3 para não agravar o defeito B2.

Ou seja, o aviso sumiu porque a forma do código mudou, não porque o comportamento mudou. O
episódio ilustra um limite das métricas automáticas: a ausência de um apontamento não prova que o
problema apontado foi resolvido.

### Dívida técnica corrigida

Os três itens de prioridade alta da etapa 2 foram os atacados, um por pull request:

| Item | Pull request | Situação           | O que mudou                                                                                                  |
| :--: | :----------: | ------------------ | ------------------------------------------------------------------------------------------------------------ |
|  D1  |      #2      | Resolvido          | `parseArguments` dividido em três funções, cada uma com uma responsabilidade                                 |
|  D2  |      #3      | Resolvido em parte | Constante `HOST_INTEGRATIONS` como fonte única; resta uma mensagem de erro que ainda escreve as opções à mão |
|  D3  |      #4      | Resolvido          | `writeProject` dividido em `collectTemplateFiles` e `writeTemplateFile`                                      |

Os demais itens, de prioridade média e baixa, e os quatro defeitos seguem registrados na etapa 2
para tratamento futuro.

### Evidências da etapa 7

![Análise estática após a refatoração](../evidencias/etapa7/01-sonarqube-depois.png)

_Figura 9 — Análise estática no commit `433a485`, com `cli.ts` e `creator.ts` abertos: nenhum
problema a exibir, e as abas sem o contador que antes mostrava 1 e 4 (comparar com a Figura 5)._

![Testes após a refatoração](../evidencias/etapa7/02-testes-cobertura-depois.png)

_Figura 10 — Os mesmos 8 testes e 64 asserções continuam passando após as três refatorações, sem
alteração na suíte: a evidência de que o comportamento externo foi preservado._

---

## Etapa 8 — Tag da versão final

O commit `433a485`, usado na análise da etapa 7, já reunia os três pull requests de refatoração.
A [tag `v2.0.0`](https://github.com/beatrizmenezes2019/hesperia/tree/v2.0.0) marca o
[commit `a290d3b`](https://github.com/beatrizmenezes2019/hesperia/commit/a290d3b63a0cafac8d0b7b6eaacea8d8acd62199)
da `main` do fork, que inclui o relatório e as evidências dessa análise.

---

## Situação das etapas

| Etapa | Entrega                                                                                                                                                                            | Responsável      | Situação  |
| :---: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------- | --------- |
|   1   | Repositório público e tag `v1.0.0`                                                                                                                                                 | Beatriz          | Concluída |
|   2   | Leitura de código e dívida técnica                                                                                                                                                 | Beatriz          | Concluída |
|   3   | Análise estática inicial                                                                                                                                                           | Beatriz          | Concluída |
|   4   | Pipeline de CI/CD em PRs para `main` ou `release/*` e pushes para `main` e tags `v*`, com testes, subida da aplicação e justificativa da sequência de etapas e da entrega contínua | Werberth         | Concluída |
|   5   | Pull requests de refatoração, um por técnica, aplicados a D1, D2 e D3                                                                                                              | Erick            | Concluída |
|   6   | Execução da pipeline a cada pull request                                                                                                                                           | Erick e Werberth | Concluída |
|   7   | Nova análise estática e comparação com a linha de base                                                                                                                             | Beatriz          | Concluída |
|   8   | Publicação da tag `v2.0.0` no commit `a290d3b`                                                                                                                                     | Werberth         | Concluída |

**Situação final.** O grupo concluiu as oito etapas da disciplina. As alterações do trabalho
podem ser consultadas na [comparação entre as tags `v1.0.0` e `v2.0.0`](https://github.com/beatrizmenezes2019/hesperia/compare/v1.0.0...v2.0.0).

---

## Declaração de uso de ferramentas de IA

Houve uso de assistente de IA no apoio à leitura do código, na reprodução dos defeitos, na
organização das evidências e na redação deste relatório. Todos os resultados apresentados foram
executados e conferidos pelos integrantes do grupo, em suas máquinas, e as imagens reproduzem
essas execuções; os commits registram a coautoria no histórico. A declaração atende ao Guia de
Integridade Acadêmica da UFG e à política de contribuição assistida por IA do próprio projeto, no
arquivo `AI_POLICY.md`.

---

## Como atualizar este relatório

Cada um edita a seção da sua etapa e abre um pull request, como no resto do projeto.

- As imagens ficam em `evidencias/etapa<N>/`, e cada pasta tem um `00-indice.md` descrevendo o que
  cada print mostra. Para acrescentar uma figura, salve o arquivo na pasta da etapa, cite-a aqui
  com `![descrição](../evidencias/etapa<N>/arquivo.png)` e escreva a legenda em itálico logo
  abaixo, seguindo a numeração das figuras.
- Ao preencher a coluna **Depois** da etapa 7, use as mesmas ferramentas e a mesma versão do Bun
  das medições de antes, senão a comparação perde o sentido.
- Ao concluir uma etapa, atualize também a linha correspondente na tabela "Próximas etapas" e a
  data no topo do arquivo.

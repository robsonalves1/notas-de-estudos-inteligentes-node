# Bloco de Notas com IA (Groq)

CLI interativo em Node.js para criar e gerenciar notas no terminal, com recursos de IA via API da Groq. Arquivo único (`index.js`), sem dependências externas.

## Requisitos

- Node.js **18.17 ou superior** (usa `fetch` nativo e a flag `--env-file`).
- Uma chave de API da Groq, criada em https://console.groq.com/keys.

## Instalação e execução

1. Deixe `index.js`, `package.json` e `.env.example` na mesma pasta.
2. Copie o exemplo de configuração e preencha a chave:

```bash
cp .env.example .env
# edite o .env e informe: GROQ_API_KEY=gsk_...
```

3. Inicie o programa:

```bash
npm start
```

O script `start` executa `node --env-file=.env index.js`. Não há `npm install` a fazer, pois não existem dependências.

## Configuração

As variáveis são lidas do arquivo `.env`.

| Variável | Obrigatória | Padrão | Descrição |
|---|---|---|---|
| `GROQ_API_KEY` | Sim, para recursos de IA | — | Chave de API da Groq |
| `GROQ_MODEL` | Não | `llama-3.3-70b-versatile` | Modelo usado nas chamadas |

Sem a chave, o bloco de notas funciona normalmente. Apenas as opções que usam IA exibem um aviso com as instruções de configuração. O cabeçalho do menu mostra o modelo ativo e se a chave está configurada.

## Menu principal

| Opção | Função | Comportamento |
|---|---|---|
| 1 | Criar nota | Pede título e conteúdo. O conteúdo aceita várias linhas e termina com uma linha contendo apenas `FIM`. Título ou conteúdo vazio cancelam a operação. |
| 2 | Listar notas | Mostra id, título e data de atualização, com a etiqueta `derivada de #X` e/ou `gerada por IA` quando aplicável. |
| 3 | Ver nota | Exibe a nota completa a partir do id. |
| 4 | Editar nota | Permite alterar o título (Enter mantém) e o conteúdo (manter, reescrever tudo ou acrescentar ao final). |
| 5 | Excluir nota | Pede confirmação (`s`/`sim`) antes de apagar. |
| 6 | Explicar nota com IA | Envia a nota à Groq, mostra a explicação e pergunta se deseja salvá-la como nova nota. |
| 7 | Criar nota a partir de outra | Submenu: **1) Sem IA** ou **2) Com IA** (veja abaixo). |
| 8 | Sair | Encerra o programa. |

Ctrl+C e Ctrl+D também encerram o programa de forma limpa.

### Opção 7 — Sem IA

Copia a nota de origem com o título sugerido `Cópia de <título>`. Você pode aceitar ou digitar outro título e ajustar o conteúdo (manter, reescrever ou acrescentar). A nova nota é salva com `origemId` preenchido e `geradaPorIA = false`.

### Opção 7 — Com IA

Você escolhe uma ação:

1. Resumir
2. Expandir / detalhar
3. Transformar em lista de tarefas (formato `- [ ] tarefa`)
4. Traduzir para outro idioma (o programa pergunta qual)
5. Instrução livre digitada por você

O resultado é exibido no terminal. Se você aprovar, ele é salvo como nova nota com `origemId` preenchido e `geradaPorIA = true`. O título é sugerido automaticamente (por exemplo, `Resumo de <título>`) e pode ser substituído.

## Modelo de dados

As notas ficam em `notas.json`, um array de objetos:

```json
{
  "id": 3,
  "titulo": "Resumo de Reunião",
  "conteudo": "Texto da nota...",
  "criadaEm": "2026-12-14T17:34:13.231Z",
  "atualizadaEm": "2026-12-14T17:34:13.231Z",
  "origemId": 1,
  "geradaPorIA": true
}
```

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | número | Identificador incremental (maior id existente + 1) |
| `titulo` | texto | Título da nota |
| `conteudo` | texto | Conteúdo, com quebras de linha |
| `criadaEm` | texto ISO 8601 | Data de criação (UTC) |
| `atualizadaEm` | texto ISO 8601 | Data da última edição (UTC) |
| `origemId` | número ou `null` | Id da nota de origem, quando derivada |
| `geradaPorIA` | booleano | `true` se o conteúdo veio da IA |

## Persistência

- O arquivo `notas.json` fica na mesma pasta do `index.js`, independentemente de onde o comando é executado.
- Se não existir, é criado automaticamente (com `[]`).
- A gravação é segura: o programa escreve em um arquivo temporário e depois o renomeia, evitando corromper os dados se for interrompido no meio da escrita.
- Se o JSON estiver inválido, o programa avisa e não inicia, para não sobrescrever suas notas. Corrija o arquivo ou apague-o para começar do zero.
- Se uma nota de origem for excluída, as notas derivadas permanecem e exibem `derivada de #X (excluída)`.
- Como o id é calculado a partir do maior existente, excluir a nota de maior id pode fazer esse número ser reutilizado numa nota futura.

## Integração com a Groq

Todas as chamadas passam pela função `chamarGroq(systemPrompt, userPrompt)`.

- **Endpoint:** `POST https://api.groq.com/openai/v1/chat/completions`
- **Headers:** `Authorization: Bearer <GROQ_API_KEY>` e `Content-Type: application/json`
- **Corpo:** `model`, `messages` (um `system` e um `user`) e `temperature: 0.4`
- **Retorno:** o texto de `choices[0].message.content`
- **Timeout:** 60 segundos
- **Prompt de sistema:** instrui a IA a responder sempre em português do Brasil, de forma clara e objetiva. A exceção é a tradução, em que o texto é entregue no idioma pedido.
- **Prompt do usuário:** a instrução da ação, seguida da nota delimitada por `--- INÍCIO DA NOTA ---` e `--- FIM DA NOTA ---`.

Durante a chamada, o terminal exibe o indicador **Consultando a IA...**.

> **Privacidade:** ao usar qualquer recurso de IA, o título e o conteúdo da nota são enviados à Groq. Não use esses recursos com informações sensíveis que você não queira compartilhar.

## Tratamento de erros

Nenhum erro de IA derruba o programa: a mensagem é exibida e você volta ao menu.

| Situação | Mensagem |
|---|---|
| `GROQ_API_KEY` ausente | Aviso com passo a passo para configurar a chave |
| Falha de rede | `Falha de rede ao contatar a Groq: <detalhe>` |
| Timeout | Informa que a Groq não respondeu em 60 s |
| HTTP diferente de 200 | `A API da Groq retornou erro HTTP <status>: <mensagem da API>` |
| Resposta vazia | Informa que a IA devolveu uma resposta vazia |
| Erro inesperado em qualquer ação | Mensagem genérica e retorno ao menu |

Entradas inválidas também são tratadas: opção de menu inexistente, id não numérico ou inexistente, título vazio e idioma ou instrução vazios.

## Estrutura do código

Tudo está em `index.js`, organizado em seções:

| Seção | Funções principais |
|---|---|
| Persistência | `carregarNotas`, `salvarNotas`, `garantirArquivoDeNotas` |
| Regras das notas | `criarNota`, `proximoId`, `buscarNotaPorId` |
| Exibição | `mostrarMenu`, `mostrarNotaCompleta`, `mostrarResultadoIA`, `descreverOrigem` |
| Entrada de dados | `lerMultilinha`, `confirmar`, `pedirNota`, `editarConteudo` |
| Groq | `chamarGroq`, `consultarIA`, `comIndicador`, `montarPrompt` |
| Ações do menu | `acaoCriarNota`, `acaoListarNotas`, `acaoVerNota`, `acaoEditarNota`, `acaoExcluirNota`, `acaoExplicarNota`, `acaoCriarAPartirDeNota` |
| Principal | `main` (laço do menu e captura de erros) |

Para adicionar uma nova ação de IA em "Criar a partir de existente", inclua uma entrada em `ACOES_IA_SIMPLES` com `nome`, `prefixoTitulo` e `instrucao` e adicione a opção correspondente em `escolherAcaoIA`.

## Solução de problemas

| Problema | Solução |
|---|---|
| `GROQ_API_KEY não está configurada` | Confirme que o `.env` existe, está na pasta de execução e contém `GROQ_API_KEY=...`. Rode com `npm start`, não com `node index.js` direto. |
| `node: bad option: --env-file` | Atualize o Node para 18.17 ou superior. |
| Erro HTTP 401 | Chave inválida ou revogada. Gere uma nova no console da Groq. |
| Erro HTTP 404 ou 400 sobre o modelo | Verifique o valor de `GROQ_MODEL` na lista de modelos da Groq. |
| Erro HTTP 429 | Limite de requisições atingido. Aguarde e tente de novo. |
| `notas.json está corrompido` | Corrija o JSON manualmente ou apague o arquivo para recomeçar. |

## Segurança

Não versione o arquivo `.env`. Adicione-o ao `.gitignore`. Se for compartilhar o projeto, inclua apenas o `.env.example`.
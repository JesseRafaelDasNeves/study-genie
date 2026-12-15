# Story 002: Microsserviço de IA com NestJS, Bun e Google ADK (Multi-Agente) + Chat Contextual de IA

- **Data:** 2026-11-02
- **Escopo:**
  - Novo Microsserviço de IA (`apps/study-api-ai` — NestJS + Runtime Bun + Google ADK)
  - Frontend (`apps/study-frontend` — Novo serviço de IA e Chat Contextual no `LessonFormComponent`)
  - Backend Java (`apps/study-api-lesson` — Marcação dos endpoints antigos de IA como legado no Swagger e código)
- **Porta do Serviço de IA:** `62300`
- **Endpoint Principal:** `POST /ai/summaries/generate`
- **Dependência Externa (Outra Story):** Microsserviço de Gerenciamento de Arquivos (Upload para AWS S3 + preparação para RAG)

---

## 1. Contexto e Motivação

Na concepção original do projeto (`docs/stories/history-study-genie-general.md`), a geração de resumos por IA utilizava um endpoint externo `completions` consumido diretamente pelo backend Java (`SummaryAIController` e pacote `contentgenerator`). Além disso, na tela unificada de cadastro de aula e resumo (`Story 001`), a interface possuía dois botões separados (*"Gerar com IA"* e *"Importar de um Arquivo"*) e um modal centralizado simples de comando único.

Para evoluir a arquitetura e a experiência de uso:
1. **Novo Microsserviço Dedicado de IA (`apps/study-api-ai`):** Construído do zero com **NestJS** sob o runtime **Bun**, utilizando o **Google ADK (`@google/adk`)** conectado à **Gemini Developer API** (`gemini-2.5-flash`) em uma **arquitetura multi-agente** (Agente Redator + Agente Classificador de Tags).
2. **Interface Tudo-em-Um em Formato de Chat Contextual:** Substituição dos dois botões antigos por um único botão dinâmico (**"Criar com IA"** / **"Editar com IA"**) que abre um modal flutuante de conversação no **canto inferior direito** da tela. Nesse chat, o usuário conversa com a IA, anexa arquivos pelo botão `+`, seleciona o contexto do resumo atual (via tag abaixo do editor), visualiza o texto gerado no próprio chat com botão **"Aplicar no Resumo"** e recebe sugestões de título e etiquetas quando ausentes na aula.

---

## 2. Dependência com a Story do Microsserviço de Gerenciamento de Arquivos (AWS S3 / RAG)

> **Importante — Dependência Arquitetural:**
> O armazenamento físico dos arquivos enviados pelo usuário (`.pdf`, `.docx`, `.txt`) no **AWS S3** e a indexação/extração para **RAG (Retrieval-Augmented Generation)** serão implementados em uma **story separada dedicada ao Microsserviço de Gerenciamento de Arquivos**.

### Como esta Story (Story 002) deve tratar o anexo de arquivos:
1. Quando o usuário adicionar um arquivo pelo botão `+` no chat do modal de IA, o frontend enviará o arquivo para o **Microsserviço de Gerenciamento de Arquivos**, aguardando como resposta o **`id` do arquivo e seus metadados** (ex.: `fileId`, `fileName`, `mimeType`, `size`, `status`).
2. Ao enviar uma mensagem no chat para o `apps/study-api-ai` (`POST /ai/summaries/generate`), o frontend repassará na requisição a lista de referências (`files: [{ id, fileName, mimeType }]`) retornadas pelo serviço de arquivos.
3. Enquanto o Microsserviço de Gerenciamento de Arquivos não estiver disponível, o contrato já deve prever a estrutura de metadados do arquivo (podendo utilizar mock/stub da resposta de upload no frontend e no `study-api-ai`).

---

## 3. Especificações Técnicas

### 3.1. Novo Microsserviço de IA (`apps/study-api-ai`)

- **Runtime e Gerenciador de Pacotes:** `Bun`
- **Framework:** `NestJS`
- **Porta de Execução:** `62300` (com CORS configurado para permitir chamadas do `apps/study-frontend`)
- **Provedor de IA e Modelo:**
  - **SDK:** Google ADK (`@google/adk`)
  - **Provedor:** Gemini Developer API autenticado via variável de ambiente `GEMINI_API_KEY`
  - **Modelo:** `gemini-2.5-flash`
- **Arquitetura Multi-Agente no Google ADK:**
  1. **Agente Redator (`SummaryWriterAgent`):**
     - Especialista na criação e edição didática de resumos de aula em português (`pt-BR`).
     - Trabalha **sempre** com o contexto da disciplina (`courseName`) e da aula atual (`lessonTitle`, `lessonDescription`).
     - Recebe a mensagem/prompt do usuário, o histórico da conversa no modal, o `currentSummary` (quando selecionado pelo usuário na tag de contexto) e as referências de arquivos anexados.
     - Retorna o resumo exclusivamente em **texto puro com formatação de parágrafos e quebras de linha** (sem sintaxe Markdown complexa, pois o destino atual é um `<textarea>`).
     - Caso a aula ainda não possua título informado (`lessonTitle` vazio), elabora também uma sugestão de título (`suggestedTitle`).
  2. **Agente Classificador de Tags (`TagClassifierAgent`):**
     - Especialista em taxonomia e indexação acadêmica.
     - Analisa o resumo produzido pelo Agente Redator e o contexto da aula.
     - Caso a aula não possua etiquetas informadas (`currentTags` vazio), sugere uma lista de etiquetas relevantes (`suggestedTags`, com até 20 caracteres cada) para que o usuário possa adicioná-las à aula.
- **Endpoint Unificado:**
  - **Rota:** `POST /ai/summaries/generate`
  - **Validação de Payload (Request DTO):** Implementada com **Zod** (`ZodValidationPipe`).
  - **Payload de Entrada Esperado:**
    ```json
    {
      "prompt": "Crie um resumo focado nos teoremas de limites e continuidade",
      "history": [
        {
          "role": "user",
          "content": "Mensagem anterior opcional na sessão do modal"
        },
        {
          "role": "assistant",
          "content": "Resposta anterior opcional na sessão do modal"
        }
      ],
      "context": {
        "courseName": "Cálculo Diferencial e Integral I",
        "lessonTitle": "Aula 03 - Limites",
        "lessonDescription": "Definição formal e propriedades dos limites",
        "includeCurrentSummary": true,
        "currentSummary": "Texto do resumo atual quando a tag de contexto estiver ativa...",
        "currentTags": []
      },
      "files": [
        {
          "id": "550e8400-e29b-41d4-a716-446655440000",
          "fileName": "apostila-limites.pdf",
          "mimeType": "application/pdf"
        }
      ]
    }
    ```
  - **Payload de Resposta (`200 OK`):**
    ```json
    {
      "content": "Texto puro do resumo gerado com parágrafos e quebras de linha...",
      "suggestedTitle": "Introdução aos Limites e Continuidade",
      "suggestedTags": ["cálculo", "limites", "continuidade", "teoremas"]
    }
    ```
- **Documentação e Qualidade:**
  - Configuração do **Swagger / OpenAPI** (`@nestjs/swagger`) documentando o endpoint, schemas de entrada/saída e códigos de erro HTTP.
  - **Testes Unitários** (`bun test`) cobrindo a validação Zod dos DTOs, a orquestração dos agentes (`SummaryWriterAgent` e `TagClassifierAgent`) e o controller/service do NestJS.

---

### 3.2. Alterações no Frontend (`apps/study-frontend`)

#### 3.2.1. Novo Serviço de IA e Interfaces
- Criar interface de contratos de IA em `src/app/core/interfaces/ai-summary.interface.ts` (tipando requisição, contexto, metadados de arquivo retornado pelo serviço de arquivos, mensagens do chat e resposta da IA).
- Criar o serviço dedicado `AiSummaryService` em `src/app/core/services/ai-summary.service.ts` (injetado via construtor conforme diretrizes do projeto), consumindo `POST http://localhost:62300/ai/summaries/generate` (configurado em `environment.ts`).

#### 3.2.2. Botão Único Dinâmico na Seção 02 (`LessonFormComponent`)
- Remover os dois botões antigos (*"Gerar com IA"* e *"Importar de um Arquivo"*).
- Incluir **um único botão** com `<p-button>`:
  - Exibe **"Criar com IA"** quando o campo de resumo da aula estiver vazio (`!summaryText().trim()`).
  - Muda automaticamente para **"Editar com IA"** assim que existir conteúdo no resumo (`Boolean(summaryText().trim())`).

#### 3.2.3. Modal de Chat Contextual no Canto Inferior Direito
- Ao clicar em **"Criar com IA"** / **"Editar com IA"**, abrir um `<p-dialog position="bottomright" [modal]="false">` do PrimeNG no **canto inferior direito**, mantendo a tela de cadastro/edição da aula visível e acessível ao fundo.
- **Estrutura do Chat de Conversação dentro do Modal:**
  1. **Histórico de Mensagens da Conversa:**
     - Exibe as mensagens enviadas pelo usuário (incluindo indicadores de arquivos anexados e se o contexto do resumo atual foi usado) e as respostas geradas pela IA.
     - **Card de Resposta da IA no Chat:**
       - Exibe o texto puro do resumo gerado dentro da própria mensagem no modal.
       - Possui o botão **"Aplicar no Resumo"** (`<p-button>`), que transfere/atualiza o conteúdo gerado para o `<textarea>` principal da Seção 02 da aula.
       - **Sugestão de Título:** Caso a aula não tenha título preenchido na Seção 01 e a resposta traga `suggestedTitle`, exibe a sugestão na mensagem com ação rápida para aplicar ao campo *Título da aula*.
       - **Sugestão de Etiquetas (Tags):** Caso a aula não tenha etiquetas (`selectedTags().length === 0`) e a resposta traga `suggestedTags`, exibe os chips sugeridos (`<p-chip>`) com ação para adicioná-los às etiquetas da aula.
  2. **Área de Composição da Mensagem (Rodapé do Chat):**
     - **Campo Editor de Prompt:** `<textarea pTextarea>` para o usuário digitar instruções para criar ou refinar o resumo.
     - **Botão `+` para Adicionar Arquivos:** `<p-button icon="pi pi-plus">` ao lado do editor para selecionar arquivos (`.pdf`, `.docx`, `.txt`), enviando-os ao serviço de gerenciamento de arquivos e exibindo os arquivos vinculados (com `id` e metadados) prontos para o envio do prompt.
     - **Tag de Seleção do Contexto do Resumo Atual (logo abaixo do editor):** Quando já existir um resumo preenchido na aula, exibe logo abaixo do campo editor uma tag/chip selecionável (ex.: *"Resumo atual"*) permitindo ao usuário ativar/desativar o envio do resumo atual como contexto para a IA editar ou complementar.
- Todo o controle de estado do chat, carregamento, seleção de contexto e anexos deve utilizar **Angular Signals**.

---

### 3.3. Marcação de Legado no Backend Java (`apps/study-api-lesson`)

- O `FileExtractionController`, o `SummaryAIController` e o pacote `com.studygenie.lesson.contentgenerator` (assim como `com.studygenie.lesson.ai`) **permanecem no projeto Java como código legado**.
- Devem ser adicionados comentários explícitos no código-fonte (`@Deprecated` / Javadoc) e atualizadas as anotações do **Swagger** (`@Tag` e `@Operation` em `SummaryAIController` e `FileExtractionController`) informando claramente que esses endpoints e clientes são **legados** e foram substituídos pelo novo microsserviço `study-api-ai` e pela futura arquitetura de gerenciamento de arquivos.

---

## 4. Critérios de Aceite

1. **Microsserviço `apps/study-api-ai` operacional:**
   - Inicializa com runtime **Bun** e **NestJS** na porta `62300`.
   - Expõe a documentação Swagger acessível via navegador.
   - Valida o payload de `POST /ai/summaries/generate` utilizando **Zod**, retornando `400 Bad Request` para entradas inválidas.
   - Executa a arquitetura multi-agente com **Google ADK (`@google/adk`)** e modelo **`gemini-2.5-flash`** (Agente Redator + Agente Classificador de Tags), sempre injetando o contexto do curso e da aula.
   - Retorna resumo em texto puro (parágrafos e quebras de linha), `suggestedTitle` (quando aplicável) e `suggestedTags` (quando aplicável).
   - Possui suíte de testes unitários passando com `bun test`.
2. **Experiência no Frontend (`LessonFormComponent`):**
   - Os botões antigos *"Gerar com IA"* e *"Importar de um Arquivo"* foram substituídos pelo botão único que alterna reativamente entre **"Criar com IA"** e **"Editar com IA"**.
   - O modal abre no **canto inferior direito** sem bloquear a visualização da aula.
   - O modal funciona como um chat, contendo campo editor, botão `+` de anexo de arquivos (preparado para enviar ao serviço de arquivos e usar `id` + metadados) e, logo abaixo do editor, a tag selecionável para incluir o contexto do resumo atual quando existente.
   - A resposta da IA é exibida primeiro dentro do chat no modal com o botão **"Aplicar no Resumo"** e com sugestões aplicáveis de título e etiquetas caso a aula ainda não os possua.
3. **Documentação de Legado no Java (`apps/study-api-lesson`):**
   - `SummaryAIController`, `FileExtractionController` e o pacote `contentgenerator` permanecem compilando normalmente, com avisos de legado visíveis no código e na documentação Swagger.

---

## 5. Arquivos Previstos para Criação / Alteração

| Ação | Caminho | Descrição |
| :--- | :--- | :--- |
| **Criado** | `apps/study-api-ai/` | Novo microsserviço NestJS + Bun + Google ADK na porta `62300` |
| **Criado** | `apps/study-frontend/src/app/core/interfaces/ai-summary.interface.ts` | Contratos de request/response do chat de IA e metadados de arquivos |
| **Criado** | `apps/study-frontend/src/app/core/services/ai-summary.service.ts` | Serviço Angular para comunicação com `apps/study-api-ai` |
| **Alterado** | `apps/study-frontend/src/environments/environment.ts` | Adição da URL do microsserviço de IA (`http://localhost:62300/`) |
| **Alterado** | `apps/study-frontend/src/app/features/lesson/components/lesson-form/lesson-form.component.ts` | Lógica do chat de IA, Signals de contexto, botão dinâmico e aplicação no resumo |
| **Alterado** | `apps/study-frontend/src/app/features/lesson/components/lesson-form/lesson-form.component.html` | Botão único "Criar/Editar com IA" e modal de chat no canto inferior direito |
| **Alterado** | `apps/study-frontend/src/app/features/lesson/components/lesson-form/lesson-form.component.scss` | Ajustes de estilo do modal `bottomright` e área de mensagens do chat |
| **Alterado** | `apps/study-api-lesson/lesson/src/main/java/com/studygenie/lesson/controller/SummaryAIController.java` | Comentários e documentação Swagger marcando como legado |
| **Alterado** | `apps/study-api-lesson/lesson/src/main/java/com/studygenie/lesson/controller/FileExtractionController.java` | Comentários e documentação Swagger marcando transição futura |
| **Alterado** | `apps/study-api-lesson/lesson/src/main/java/com/studygenie/lesson/contentgenerator/*` | Comentários marcando o pacote como legado |


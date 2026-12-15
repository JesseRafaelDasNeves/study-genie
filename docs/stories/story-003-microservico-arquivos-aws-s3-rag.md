# Story 003: Microsserviço de Gerenciamento de Arquivos com NestJS, Bun, AWS S3 e RAG (pgvector)

- **Data:** 2026-11-02
- **Escopo:**
  - Novo Microsserviço de Gerenciamento de Arquivos (`apps/study-api-files` — NestJS + Runtime Bun + AWS S3 + Drizzle ORM + PostgreSQL `pgvector` + Google Gemini Embeddings)
  - Integração com o Microsserviço de IA (`apps/study-api-ai` da `Story 002` — Consumo dos endpoints de busca semântica/conteúdo para alimentar o contexto dos Agentes)
  - Integração com o Frontend (`apps/study-frontend` — Serviço de upload/consulta de arquivos e conexão real do botão `+` no chat contextual do `LessonFormComponent`)
- **Porta do Serviço de Arquivos:** `62301`
- **Endpoints Principais:**
  - `POST /files/upload` (Upload Multipart, envio ao AWS S3, extração de texto, chunking e geração síncrona de embeddings)
  - `GET /files/:id` (Consulta de metadados do arquivo pelo seu `id`)
  - `POST /files/search` (Busca semântica vetorial RAG por similaridade nos chunks dos arquivos indicados)
- **Relação Direta:** Atende à dependência arquitetural mapeada na `Story 002` (`docs/stories/story-002-microservico-ia-google-adk.md`) e evolui o requisito de upload/extração de documentos de `docs/stories/history-study-genie-general.md`.

---

## 1. Contexto e Motivação

Na arquitetura original (`docs/stories/history-study-genie-general.md`), o envio de arquivos (`.pdf`, `.docx`, `.txt`) realizava apenas a extração de texto em memória no backend Java (`FileExtractionController`), sem persistir o documento original e sem capacidade de busca semântica em documentos extensos.

Com a introdução da `Story 001` (Tela Unificada de Aula e Resumo) e da `Story 002` (Microsserviço de IA `apps/study-api-ai` com Chat Contextual Multi-Agente no Google ADK), surgiu a necessidade de um **Microsserviço Dedicado de Gerenciamento de Arquivos (`apps/study-api-files`)** desacoplado do domínio de cursos/aulas (onde a própria Aula posteriormente armazenará o `id` do arquivo para poder buscá-lo quando necessário) que:
1. Receba os arquivos anexados pelo usuário e armazene o binário de forma segura na nuvem utilizando **AWS S3**.
2. Extraia o texto bruto dos formatos suportados (`.pdf`, `.docx`, `.txt`), divida o conteúdo em blocos semânticos (*chunks*) e gere **embeddings vetoriais** de forma síncrona utilizando o ecossistema **Google Gemini Embeddings** (`@google/genai`).
3. Persista os metadados e os vetores no **PostgreSQL com a extensão `pgvector`** através do **Drizzle ORM** (sem acoplamento com `course_id` ou `lesson_id` na tabela `files`).
4. Forneça ao `apps/study-api-ai` um endpoint rápido e preciso de **RAG (Retrieval-Augmented Generation)** (`POST /files/search`) para recuperar os trechos mais relevantes dos documentos anexados ao responder às solicitações do usuário no chat.

---

## 2. Fluxo de Integração Entre os Serviços

```mermaid
sequenceDiagram
    participant Front as Frontend (Angular 19)
    participant FilesAPI as study-api-files (Bun/NestJS :62301)
    participant S3 as AWS S3 (Cloud)
    participant GeminiEmb as Google Gemini Embeddings
    participant PG as PostgreSQL (pgvector)
    participant AIAPI as study-api-ai (Bun/NestJS :62300)

    Note over Front,PG: 1. Fluxo Síncrono de Upload e Indexação RAG
    Front->>FilesAPI: POST /files/upload (Multipart: file)
    FilesAPI->>FilesAPI: Valida formato (.pdf, .docx, .txt) e tamanho (máx 20MB)
    FilesAPI->>FilesAPI: Extrai texto bruto e divide em chunks
    FilesAPI->>S3: PutObjectCommand (salva arquivo original no bucket AWS S3)
    FilesAPI->>GeminiEmb: Gera embeddings vetoriais dos chunks
    FilesAPI->>PG: Salva registro em files + chunks vetorizados em file_chunks
    FilesAPI-->>Front: 201 Created (id, fileName, mimeType, size, status: "READY")

    Note over Front,AIAPI: 2. Fluxo de Geração de Resumo com RAG (Story 002 + Story 003)
    Front->>AIAPI: POST /ai/summaries/generate (prompt, context, files: [{ id, ... }])
    AIAPI->>FilesAPI: POST /files/search (query: prompt, fileIds: [...], topK)
    FilesAPI->>GeminiEmb: Vetoriza a query de busca
    FilesAPI->>PG: Busca por similaridade de cosseno (<=>) no pgvector
    FilesAPI-->>AIAPI: Retorna chunks mais relevantes dos arquivos anexados
    AIAPI->>AIAPI: Executa SummaryWriterAgent + TagClassifierAgent com o contexto recuperado
    AIAPI-->>Front: 200 OK (content, suggestedTitle, suggestedTags)
```

---

## 3. Especificações Técnicas

### 3.1. Novo Microsserviço de Arquivos (`apps/study-api-files`)

- **Runtime e Gerenciador de Pacotes:** `Bun`
- **Framework:** `NestJS`
- **Porta de Execução:** `62301` (com CORS habilitado para `apps/study-frontend` e comunicação interna com `apps/study-api-ai`)
- **Armazenamento em Nuvem (AWS S3 Real):**
  - **SDK:** `@aws-sdk/client-s3`
  - **Variáveis de Ambiente:**
    - `AWS_REGION`
    - `AWS_ACCESS_KEY_ID`
    - `AWS_SECRET_ACCESS_KEY`
    - `AWS_S3_BUCKET_NAME`
  - **Padrão de Chave no Bucket (`s3Key`):** `uploads/{yyyy-mm}/{fileUuid}-{sanitizedFileName}`
- **Extração de Texto e Chunking (Síncrono no Upload):**
  - **Formatos aceitos:**
    - `application/pdf` (`.pdf`)
    - `application/vnd.openxmlformats-officedocument.wordprocessingml.document` (`.docx`)
    - `text/plain` (`.txt`)
  - **Limite de tamanho:** `20 MB` por arquivo (alinhado ao limite do projeto).
  - **Estratégia de Chunking:** Divisão do texto extraído em blocos semânticos (ex.: ~1000 caracteres com sobreposição/*overlap* de ~200 caracteres) preservando quebras de parágrafo e sentenças para manter a coesão contextual.
- **Provedor de Embeddings (Vetorização):**
  - **SDK:** `@google/genai` (autenticado via `GEMINI_API_KEY`, mantendo o mesmo ecossistema da `Story 002`)
  - **Modelo de Embedding:** `gemini-embedding-001` / `text-embedding-004` (768 dimensões)

---

### 3.2. Banco de Dados e Modelagem com Drizzle ORM + `pgvector`

- **ORM:** `Drizzle ORM` (`drizzle-orm` + `drizzle-kit` + driver `postgres` compatível com Bun)
- **Banco de Dados Dedicado:** PostgreSQL com extensão `vector` (`CREATE EXTENSION IF NOT EXISTS vector;`) provisionado em `apps/study-api-files/docker-compose.yml` com a imagem `pgvector/pgvector:pg18` na porta `5433` (mantendo o banco de `study-api-lesson` na porta `5432` isolado e inalterado).
- **Desacoplamento de Domínio:** A tabela `files` não armazena `course_id` nem `lesson_id`. O vínculo ficará sob responsabilidade da entidade de Aula (`lessons`), que futuramente armazenará o `id` do arquivo para consultá-lo quando necessário.
- **Esquema de Tabelas:**

#### 1. Tabela `files`
| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | `UUID` (PK) | Identificador único gerado automaticamente |
| `original_name` | `VARCHAR(255)` | Nome original do arquivo enviado pelo usuário |
| `mime_type` | `VARCHAR(120)` | Tipo MIME validado (`application/pdf`, etc.) |
| `size_bytes` | `INTEGER` | Tamanho do arquivo em bytes |
| `s3_key` | `VARCHAR(512)` | Caminho/chave do objeto salvo no bucket AWS S3 |
| `s3_bucket` | `VARCHAR(120)` | Nome do bucket S3 onde o arquivo foi salvo |
| `extracted_text` | `TEXT` | Texto integral extraído do arquivo |
| `status` | `VARCHAR(30)` | Status do processamento (`READY` ou `FAILED`) |
| `created_at` | `TIMESTAMP` | Data/hora de criação do registro |

#### 2. Tabela `file_chunks`
| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `id` | `UUID` (PK) | Identificador único do chunk |
| `file_id` | `UUID` (FK `files.id` ON DELETE CASCADE) | Referência ao arquivo de origem |
| `chunk_index` | `INTEGER` | Ordem sequencial do bloco dentro do documento |
| `content` | `TEXT` | Conteúdo textual do bloco (chunk) |
| `embedding` | `VECTOR(768)` | Vetor numérico gerado pelo Google Gemini Embeddings |
| `created_at` | `TIMESTAMP` | Data/hora de geração do chunk |

---

### 3.3. Contratos dos Endpoints REST (`apps/study-api-files`)

Todas as entradas e parâmetros devem ser validados com **Zod** (`ZodValidationPipe`) e documentados via **Swagger / OpenAPI** (`@nestjs/swagger`).

#### 1. `POST /files/upload`
- **Consumes:** `multipart/form-data`
- **Campos do Form-Data:**
  - `file` (obrigatório): Arquivo binário (`.pdf`, `.docx`, `.txt`, máx. `20 MB`).
- **Processamento Síncrono:**
  1. Valida extensão, MIME type e tamanho máximo (20 MB).
  2. Extrai o texto bruto do arquivo em memória (retorna `422 Unprocessable Entity` caso o arquivo esteja vazio ou corrompido).
  3. Envia o arquivo original para o bucket **AWS S3**.
  4. Divide o texto em chunks e gera os embeddings vetoriais via **Gemini Embeddings**.
  5. Persiste o arquivo e seus chunks vetorizados em transação no PostgreSQL via **Drizzle ORM**.
- **Resposta (`201 Created`):**
  ```json
  {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "fileName": "apostila-limites.pdf",
    "mimeType": "application/pdf",
    "size": 542180,
    "status": "READY",
    "chunksCount": 14,
    "createdAt": "2026-11-02T18:00:00.000Z"
  }
  ```

#### 2. `GET /files/:id`
- **Descrição:** Consulta os metadados detalhados de um arquivo específico a partir do seu `id` (utilizado quando a aula precisar buscar os dados do arquivo vinculado).
- **Resposta (`200 OK`):** Metadados detalhados do arquivo pelo seu `id` (`404 Not Found` caso não exista).

#### 3. `POST /files/search` (Endpoint RAG consumido pelo `study-api-ai`)
- **Descrição:** Realiza busca semântica vetorial por similaridade de cosseno (`<=>`) no `pgvector` restrita aos `fileIds` informados.
- **Payload de Entrada:**
  ```json
  {
    "query": "Explique os teoremas de limites e continuidade com exemplos",
    "fileIds": [
      "550e8400-e29b-41d4-a716-446655440000"
    ],
    "topK": 8
  }
  ```
- **Payload de Resposta (`200 OK`):**
  ```json
  {
    "results": [
      {
        "chunkId": "770e8400-e29b-41d4-a716-446655440111",
        "fileId": "550e8400-e29b-41d4-a716-446655440000",
        "fileName": "apostila-limites.pdf",
        "chunkIndex": 3,
        "content": "Teorema do Confronto (Sanduíche): Se f(x) <= g(x) <= h(x) para todo x próximo de a...",
        "similarity": 0.894
      }
    ]
  }
  ```

---

### 3.4. Integração no `apps/study-api-ai` (Complemento da Story 002)

- Quando o endpoint `POST /ai/summaries/generate` do `study-api-ai` receber referências no array `files` (`[{ id, fileName, mimeType }]`):
  1. O `study-api-ai` realiza uma chamada HTTP interna para `POST http://localhost:62301/files/search` enviando o `prompt` do usuário (combinado ao título/contexto da aula) e os `fileIds` anexados.
  2. Os trechos (*chunks*) retornados pelo `study-api-files` são injetados de forma estruturada no prompt do **Agente Redator (`SummaryWriterAgent`)** no Google ADK como base de conhecimento confiável (RAG) para criação ou edição do resumo.

---

### 3.5. Integração no Frontend (`apps/study-frontend`)

- **Interfaces (`src/app/core/interfaces/file-storage.interface.ts`):**
  - Definir os contratos de retorno de upload e consulta (`UploadedFileMetadata`) e status de upload.
- **Serviço (`src/app/core/services/file-storage.service.ts`):**
  - Injetado exclusivamente via construtor (`constructor(private readonly http: HttpClient)`), conforme regras do `AGENTS.md`.
  - Métodos:
    - `uploadFile(file: File): Observable<UploadedFileMetadata>`
    - `getFileById(id: string): Observable<UploadedFileMetadata>`
- **Conexão no Chat Contextual de IA (`LessonFormComponent`):**
  - Ao selecionar um arquivo (`.pdf`, `.docx`, `.txt`) pelo botão `+` (`<p-button icon="pi pi-plus">`) no rodapé do modal de chat de IA:
    1. Aciona `FileStorageService.uploadFile(file)`.
    2. Gerencia o estado de carregamento e a lista de arquivos anexados com **Angular Signals** (`uploadingFile = signal(false)`, `attachedFiles = signal<UploadedFileMetadata[]>([])`).
    3. Exibe o arquivo anexado como chip (`<p-chip [removable]="true">`) na área de composição do chat e envia seu `{ id, fileName, mimeType }` no payload do `AiSummaryService.generateSummary()`.

---

## 4. Critérios de Aceite

1. **Microsserviço `apps/study-api-files` operacional:**
   - Inicializa com runtime **Bun** e **NestJS** na porta `62301`.
   - Expõe documentação **Swagger / OpenAPI** acessível no navegador.
   - Valida payloads e parâmetros com **Zod**, retornando códigos HTTP semânticos (`400`, `404`, `413`, `415`, `422`).
2. **Armazenamento AWS S3 e Extração de Texto:**
   - Faz upload real do arquivo para o bucket **AWS S3** configurado via variáveis de ambiente (`@aws-sdk/client-s3`).
   - Extrai corretamente o texto de arquivos `.pdf`, `.docx` e `.txt` de até `20 MB`.
3. **Persistência e Busca Semântica Vetorial (RAG com Drizzle + `pgvector`):**
   - Divide o texto extraído em chunks, gera embeddings com **Google Gemini Embeddings** (`@google/genai`) e salva nas tabelas `files` (sem `course_id` e `lesson_id`) e `file_chunks` no PostgreSQL com `pgvector`.
   - Permite consultar os metadados de um arquivo específico via `GET /files/:id`.
   - Retorna os trechos mais relevantes via busca vetorial por similaridade em `POST /files/search`.
4. **Integração Ponta a Ponta (Frontend -> `study-api-files` -> `study-api-ai`):**
   - O botão `+` no chat contextual de IA do `LessonFormComponent` envia o arquivo para `POST /files/upload` (`62301`), recebe o `id` com status `READY` e repassa a referência para o `study-api-ai` (`62300`), que consulta o RAG e gera o resumo baseado no conteúdo do documento.
5. **Testes Automatizados:**
   - Suíte de testes unitários executando via `bun test` cobrindo validação Zod, serviço de extração/chunking, integração mockada do S3/Gemini Embeddings e controllers do NestJS.

---

## 5. Arquivos Previstos para Criação / Alteração

| Ação | Caminho | Descrição |
| :--- | :--- | :--- |
| **Criado** | `apps/study-api-files/` | Novo microsserviço NestJS + Bun + AWS S3 + Drizzle ORM + `pgvector` na porta `62301` |
| **Criado** | `apps/study-api-files/docker-compose.yml` | Container PostgreSQL dedicado (`pgvector/pgvector:pg18`) na porta `5433` |
| **Criado** | `apps/study-api-files/.env.example` | Exemplo de variáveis (`AWS_REGION`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET_NAME`, `GEMINI_API_KEY`, `DATABASE_URL`) |
| **Criado** | `apps/study-frontend/src/app/core/interfaces/file-storage.interface.ts` | Interfaces de metadados de arquivos e resposta de upload |
| **Criado** | `apps/study-frontend/src/app/core/services/file-storage.service.ts` | Serviço Angular para upload e consulta de arquivos em `study-api-files` |
| **Alterado** | `apps/study-frontend/src/environments/environment.ts` | Adição da URL do microsserviço de arquivos (`http://localhost:62301`) |
| **Alterado** | `apps/study-frontend/src/environments/environment.development.ts` | Adição da URL do microsserviço de arquivos (`http://localhost:62301`) |
| **Alterado** | `apps/study-api-ai/` | Integração do cliente HTTP para consultar `POST /files/search` no `study-api-files` quando houver arquivos anexados |
| **Alterado** | `apps/study-frontend/src/app/features/lesson/components/lesson-form/lesson-form.component.ts` | Integração do botão `+` do chat de IA com `FileStorageService` usando Signals |


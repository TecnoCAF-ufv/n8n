# n8n Workflows — TecnoCAF UFV

Repositório único com a coleção de workflows de automação [n8n](https://n8n.io) da organização **TecnoCAF UFV**.

Os workflows estão organizados em pastas por categoria (automação, integração de dados, comunicação, IA, etc.). Cada workflow é um arquivo no formato de exportação do n8n (`workflow.json` ou arquivos `.json`/`.txt` compatíveis).

## Coleção

A coleção reúne e deduplica 4 fontes de templates:

| Fonte | Origem |
|---|---|
| `becreative` | 4000+ N8N Workflow Automation Templates By Socoria — Becreative Hubflow |
| `becreative-8000` | 8000+ N8N Workflow Templates Collection (ExclusiveTechAccess) |
| `community` | OtherFlows (flows-spotted / flows-n8n) |

- **1.212 templates únicos** (deduplicados por hash SHA-256 de conteúdo)
- **~880 duplicatas exatas removidas** durante a consolidação
- **26 arquivos extras** (PDFs, SQL, planilhas) em `extras/`
- Análise completa em `analysis.json` e `quasi_duplicates.md`

> Nota: os pacotes vendidos como "4000+" / "8000+" são cópias reembaladas do mesmo conteúdo — o número real de workflows distintos é ~1.200.

## Estrutura

```
.
├── automation/                      # Automações gerais
├── data-integration/                # Integração e sincronização de dados
├── data-transformation/             # Transformação de dados
├── communication/                   # Comunicação e mensageria
├── document-processing/             # Processamento de documentos/file
├── api-webhooks/                    # APIs e webhooks
├── OpenAI_and_LLMs/                 # Workflows com IA/LLM
├── analytics/                       # Análise de dados
├── Outros/                          # Workflows sem categoria específica
├── support/                         # Atendimento e suporte ao cliente
├── Media_and_Content_Creation/      # Criação de vídeo/mídia/conteúdo
├── Agent_Orchestration/             # Orquestração de múltiplos agentes
├── extras/                          # Documentação e arquivos auxiliares
├── ... (demais categorias)          #
├── analysis.json
├── quasi_duplicates.md
└── README.md
```

## Categorias disponíveis

- Agent_Orchestration
- AI_Research_RAG_and_Data_Analysis
- Airtable
- analytics
- api-webhooks
- automation
- communication
- Database_and_Storage
- data-integration
- data-transformation
- Discord
- document-processing
- Forms_and_Surveys
- Gmail_and_Email_Automation
- Google_Drive_and_Google_Sheets
- HR_and_Recruitment
- Instagram_Twitter_Social_Media
- Media_and_Content_Creation
- Notion
- OpenAI_and_LLMs
- Other
- Other_Integrations_and_Use_Cases
- Outros
- PDF_and_Document_Processing
- Slack
- support
- Telegram
- WhatsApp
- WordPress

## Como importar um workflow

1. Abra o n8n.
2. Vá em **Workflows** → **Import from File** (ou **Import from URL**).
3. Selecione o arquivo de workflow desejado.
4. Preencha as credenciais dos nós apontados e ative o workflow.

## Créditos

Coleção original de templates: *"8000+ N8N Workflow Templates Collection"* / *ExclusiveTechAccess* e *Socoria*.

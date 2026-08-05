# n8n Workflows — TecnoCAF UFV

Repositório único com a coleção de workflows de automação [n8n](https://n8n.io) da organização **TecnoCAF UFV**.

Os workflows estão organizados em pastas por categoria (automação, integração de dados, comunicação, IA, etc.). Cada workflow é um arquivo no formato de exportação do n8n (`workflow.json` ou arquivos `.json`/`.txt` compatíveis).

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
├── ... (demais categorias)          #
├── README.md
```

## Categorias disponíveis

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
- Notion
- OpenAI_and_LLMs
- Other
- Other_Integrations_and_Use_Cases
- PDF_and_Document_Processing
- Slack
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
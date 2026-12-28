# Conecta Sul Internet | Botpress + n8n

![Botpress](https://img.shields.io/badge/Botpress-Chatbot-blue)
![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![Docker](https://img.shields.io/badge/Docker-Container-blue)
![Webhooks](https://img.shields.io/badge/Webhooks-HTTP-green)

[Português](#português) · [English](#english) · [Webhook](#webhook) · [Capturas / Screenshots](#screenshots)

## Português

Como encaminhar uma solicitação para o setor certo sem repetir a lógica de atendimento em cada conversa? Nesta simulação de um provedor de internet, o **Botpress** apresenta o menu e conduz a conversa. O **n8n** recebe a escolha por HTTP, aplica uma regra por setor e devolve a próxima pergunta em JSON.

Por exemplo, ao escolher **Financeiro**, o cliente recebe uma pergunta sobre boleto, pagamento ou plano. O projeto demonstra a triagem inicial por regras. As mensagens de encaminhamento e abertura de chamado são simuladas.

### Como executar

1. Use Git, Docker com Compose e acesso ao Botpress Studio. Execute os [comandos de instalação](#setup) e abra o [editor local do n8n](http://localhost:5678).
2. Importe [n8n/workflow.json](n8n/workflow.json). Abra o nó **Webhook** e copie a URL adequada ao [modo de teste ou ativo](#webhook).
3. Importe [conecta-sul-chatbot.bpz](botpress/conecta-sul-chatbot.bpz) no Botpress Studio. **Antes de conversar com o bot**, substitua a URL fixa do n8n Cloud em todas as chamadas `axios.post` pela URL da sua instância. Confira os três setores e o trecho que usa `event.preview`.
4. Se o Botpress rodar na nuvem, use uma URL HTTPS acessível a partir dele. O endereço `localhost` do seu computador só serve para o teste local. Restrinja o acesso ao webhook e não exponha o editor do n8n.
5. Teste primeiro o [POST de exemplo](#local-test). Depois selecione cada setor no chatbot e confira a execução no n8n. Compare o campo `response` com a mensagem exibida no Botpress. Use dados fictícios.

### Falhas e limites

- O nó **Switch** compara `$json.body.message` com os três valores exatos da tabela. Não há saída padrão para valores ausentes ou desconhecidos. Teste também `{"message":"financeiro"}` e `{}` e confira se alguma rota foi acionada. O fluxo não define um erro JSON padronizado nesses casos.
- Os três trechos de setor têm respostas locais para falhas de requisição. Por exemplo, se a chamada do Financeiro falhar, o bot pode exibir “Setor Financeiro — como posso ajudar?”. Essa mensagem sozinha não confirma que o webhook funcionou. A chamada com `event.preview` não possui o mesmo tratamento local.
- O webhook exportado não define autenticação. Para uso externo, configure a autenticação nos dois lados e mantenha credenciais fora dos arquivos exportados. O fluxo usa regras fixas e dispensa um modelo de linguagem.

## English

This demo routes customer requests for a fictional internet provider. **Botpress** manages the conversation and sends a department selection to **n8n**. A **Switch** node matches the selection and returns a department-specific prompt as JSON. For example, Finance asks whether the customer needs help with a bill, a payment or a plan. Ticket creation and handoffs are simulated.

### Run the demo

1. Install Git and Docker with Compose and use a Botpress Studio account. Run the [setup commands](#setup) and open the [local n8n editor](http://localhost:5678).
2. Import [n8n/workflow.json](n8n/workflow.json). Open **Webhook** and copy the [test or active URL](#webhook).
3. Import [conecta-sul-chatbot.bpz](botpress/conecta-sul-chatbot.bpz). **Before starting a chat**, replace the hardcoded n8n Cloud URL in every `axios.post` call with your own URL. Check all three department handlers and the code using `event.preview`.
4. A cloud-hosted bot needs a reachable HTTPS endpoint. Your computer’s `localhost` is for local checks. Restrict webhook access and keep the n8n editor private.
5. Run the [sample POST](#local-test), then select each department in Botpress. Check the matching n8n execution and compare the returned `response` with the displayed message. Use synthetic data.

### Failure modes and scope

- The **Switch** matches `$json.body.message` exactly, including case and accents. There is no default branch or standard JSON error for missing or unknown values. Try `{"message":"financeiro"}` and `{}` and inspect the execution.
- Each department handler has a local fallback for failed requests. A visible reply alone does not prove the webhook ran. The separate call using `event.preview` lacks the same local error handler.
- The exported webhook has no authentication configured. Before external use, configure authentication on both ends and keep secrets out of exports. Routing is rule-based and requires no LLM.

## Setup

```sh
git clone https://github.com/NatanLuz/chatbot-webhook-integration-botpress-n8n.git
cd chatbot-webhook-integration-botpress-n8n
docker compose up -d
```

[Docker Compose](docker-compose.yml) · Porta / Port `5678` · Volume `n8n_data` · Parar / Stop: `docker compose down`

## Webhook

```mermaid
flowchart TD
  A[Botpress] -->|POST JSON| B[Webhook]
  B --> C{Switch}
  C -->|Suporte Técnico| D[Respond to Webhook]
  C -->|Financeiro| E[Respond to Webhook1]
  C -->|Vendas| F[Respond to Webhook2]
  D --> G[Botpress: workflow.resposta]
  E --> G
  F --> G
```

**HTTP POST** · `Content-Type: application/json` · `workflow.resposta = response.data.response`

| Modo / Mode | Caminho / Path | Uso / Usage |
|---|---|---|
| Teste / Test | `/webhook-test/chatbot` | Inicie a escuta no editor antes do POST. / Start listening in the editor before sending the POST. |
| Ativo / Live | `/webhook/chatbot` | Publique ou ative o fluxo. / Publish or activate the workflow. |

Use a URL exibida pelo nó Webhook na sua instância. / Use the URL shown by the Webhook node in your instance.

### Payloads

| Setor / Department | Entrada / Request | Saída / Response |
|---|---|---|
| Suporte Técnico | `{"message":"Suporte Técnico"}` | `{"response":"Vou te encaminhar para o suporte técnico. Pode descrever o problema?"}` |
| Financeiro | `{"message":"Financeiro"}` | `{"response":"Para assuntos financeiros, como posso te ajudar? Boleto, pagamento ou plano?"}` |
| Vendas | `{"message":"Vendas"}` | `{"response":"Temos planos a partir de R$79/mês. Qual região você está para verificar disponibilidade?"}` |

<a id="local-test"></a>

### Teste local / Local test

Bash · URL de teste padrão / Default test URL

```bash
curl -i -X POST http://localhost:5678/webhook-test/chatbot \
  -H 'Content-Type: application/json' \
  -d '{"message":"Financeiro"}'
```

PowerShell

```powershell
Invoke-RestMethod -Method Post -Uri 'http://localhost:5678/webhook-test/chatbot' -ContentType 'application/json' -Body '{"message":"Financeiro"}'
```

Resultado esperado / Expected body

```json
{
  "response": "Para assuntos financeiros, como posso te ajudar? Boleto, pagamento ou plano?"
}
```

## Screenshots

### Menu principal / Main menu

![Botpress architecture](docs/arquiteturabotpress.png)

### Suporte técnico / Technical support

![Workflow structure in Botpress](docs/arquiteturabotpress2.png)

### Automação / Automation

![Automation implemented in n8n](docs/automacaon8n.png)

### Fluxo do n8n / n8n workflow

![Workflow configured in n8n](docs/n8n-workflow.png)

### Teste do chatbot / Chatbot test

![Chatbot running](docs/testechatbot.png)

## Autor / Author

**Natan Da Luz**

- LinkedIn: [linkedin.com/in/natandaluz](https://www.linkedin.com/in/natandaluz/)

- Portfólio: [portfolionatan.vercel.app](https://portfolionatan.vercel.app/)

- E-mail: [natandaluz01@gmail.com](mailto:natandaluz01@gmail.com)

## Licença / License

Este projeto ainda não tem licença definida. / This project does not currently have a defined license.

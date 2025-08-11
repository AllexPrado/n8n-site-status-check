# 🌐 Monitoramento de Sites — n8n Workflow

## 📖 Visão Geral
Este workflow do n8n realiza o monitoramento automático de sites e serviços web de clientes, verificando disponibilidade, tempo de resposta e status HTTP.
Ele envia alertas automáticos via Telegram e sistema interno sempre que um site estiver indisponível ou apresentar lentidão acima do esperado.

## 🎯 Objetivos
- Monitorar a disponibilidade de sites e APIs de clientes.
- Medir tempo de resposta e capturar código de status HTTP.
- Enviar alertas para:
  - Telegram.
  - Sistema interno do cliente.
- Registrar histórico de disponibilidade para auditoria.

## 🔄 Fluxo Geral do Workflow
### Lista de Sites para Monitoramento
- Lista de URLs definida no workflow ou obtida de uma API externa/banco de dados.

### Verificação Automática
- Utiliza HTTP Request Nodes para acessar cada site.
- Mede tempo de resposta.
- Captura código de status HTTP (ex.: 200, 404, 500).

### Análise dos Resultados
- Determina se o site está online ou offline.
- Aplica regras de negócio:
  - Considera indisponível se tempo de resposta exceder o limite.
  - Considera falha se código de status não for 2xx.

### Geração de Alertas
- Formata mensagem contendo:
  - Nome do site.
  - Status (online/offline).
  - Código de status HTTP.
  - Tempo de resposta.
- Envia para Telegram.
- Registra no sistema interno.

### Registro e Histórico
- Armazena dados em banco de dados ou planilha para consultas posteriores.

## 🛠️ Tecnologias e Integrações Utilizadas
- n8n Function Nodes (processamento de dados e lógica condicional)
- HTTP Request Nodes (checagem dos sites)
- Telegram Bot API (envio de notificações)
- Sistema interno do cliente (registro de eventos via API)
- Banco de dados / Planilha (armazenamento histórico)

## 📊 Estrutura de Saída
Cada site monitorado retorna:

```json
{
  "site": "https://exemplo.com",
  "status": "offline",
  "codigoHttp": 500,
  "tempoRespostaMs": 1250,
  "ultimaVerificacao": "2025-08-11T00:10:00Z"
}
```

## 🚀 Como Usar
1. Instale o n8n (Cloud ou Self-hosted).
2. Importe o arquivo .json do workflow.
3. Configure:
   - Lista de URLs a serem monitoradas.
   - Credenciais do Telegram Bot API.
   - Endpoint/API do sistema interno para registro.
4. Defina o agendamento de execução (ex.: a cada 5 minutos).
5. Ative o workflow.

## 📌 Observações
- Recomenda-se usar execução frequente (mínimo 5 minutos) para maior precisão na detecção de falhas.
- Caso o número de sites seja muito grande, considerar usar execução em lotes para evitar sobrecarga.
- Pode ser adaptado para verificar APIs REST com autenticação.

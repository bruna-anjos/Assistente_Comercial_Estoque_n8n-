# Assistente_Comercial_Estoque_n8n-
Assistente comercial com IA no n8n para consulta de estoque, preços e alertas de reposição em tempo real via Google Sheets, com registro estruturado de logs de atendimento.

# Assistente Comercial de Consulta de Estoque (n8n + IA + Google Sheets)

Automação inteligente desenvolvida no **n8n** que atua como assistente comercial em tempo real, consultando disponibilidade, preços e alertas de reposição em uma base estruturada e registrando o histórico de atendimentos para análise operacional.

## Problema Resolvido
Equipes comerciais frequentemente perdem tempo buscando preços e saldos em planilhas operacionais durante o atendimento ao cliente. Este fluxo automatiza a consulta via linguagem natural, aplica regras de negócio (alertas de estoque baixo e itens esgotados) e gera uma base estruturada de telemetria para acompanhar a demanda.

## Arquitetura do Fluxo
<img width="1171" height="374" alt="Captura de tela 2026-11-27 151211" src="https://github.com/user-attachments/assets/ce6e638a-5c88-46b0-9170-85c06cc6dfc4" />



O pipeline está dividido em três camadas:
1. **Ingestão e Padronização (`Chat Trigger` + `Set`):** Captura a mensagem do usuário, o identificador único da sessão (`sessionId`) e o timestamp formatado.
2. **Orquestração de IA e Consulta (`AI Agent` + `Groq` + `Simple Memory` + `Google Sheets Tool`):** Interpreta a intenção da pergunta, mantém o contexto da conversa por sessão e consulta a aba `Estoque` em tempo real sem alucinar valores.
3. **Telemetria e Resposta (`Google Sheets` + `Set`):** Grava a pergunta, a resposta gerada e os metadados na aba `Logs_Atendimento` e devolve a resposta formatada ao chat.

## Estrutura da Base de Dados (Google Sheets)
<img width="1081" height="490" alt="logs_atendimento" src="https://github.com/user-attachments/assets/fc17aa34-8bf9-485c-bf30-c57bb47abcfc" />


* **Aba `Estoque` (Consulta):** `SKU`, `Produto`, `Categoria`, `Preco_Unitario`, `Qtd_Estoque`, `Estoque_Minimo`, `Status`.
* **Aba `Logs_Atendimento` (Telemetria):** `Data_Hora`, `ID_Sessao`, `Pergunta_Cliente`, `Resposta_Assistente`.

## Exemplos de Consultas Suportadas
* Consulta direta de disponibilidade, preços e códigos SKU.
* Identificação automática de itens com **Estoque Baixo** ou **Esgotados**.
* Filtros por categoria (ex: *Periféricos*, *Informática*) e cálculos rápidos de orçamento.
* Perguntas sequenciais utilizando memória de contexto da sessão.

## Como Reproduzir
1. Crie uma planilha no Google Sheets com as abas `Estoque` e `Logs_Atendimento` seguindo as colunas descritas acima.
2. No **n8n**, crie um novo workflow, clique em **Import from File** e selecione `workflow/Assistente_Comercial_Estoque.json`.
3. Configure suas credenciais da API do **Groq** e do **Google Sheets** nos respectivos nós e selecione a planilha criada.
4. Ative o fluxo e teste pelo painel **Open chat**.

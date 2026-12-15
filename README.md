# Webhook WhatsApp

> API em Flask que recebe mensagens do WhatsApp via webhook (Green API), guarda os eventos em JSON e filtra as mensagens dos grupos de interesse para análise com pandas.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

## Como funciona

```mermaid
flowchart LR
    A[WhatsApp / Green API] -->|POST /webhook| B[Flask]
    B --> C[Arquivo JSON com as mensagens]
    C -->|GET /api| D[Consumo por outros sistemas]
    C --> E[src/data_manipulation.py: filtro e DataFrame]
```

- `POST /webhook`: recebe o evento e salva apenas mensagens recebidas (`incomingMessageReceived`).
- `GET /api`: devolve as mensagens salvas em JSON.
- `src/data_manipulation.py`: trata textos, textos estendidos e legendas de imagem, filtra os grupos pelo nome e monta um DataFrame com id, horário, grupo e remetente.

## Como rodar

```bash
uv sync                     # ou: pip install -r requirements.txt
cp .env.example .env
uv run python app.py
```

| Variável | Descrição |
|---|---|
| `OUTPUT_DIR` | Pasta onde o JSON é salvo |
| `OUTPUT_PATH` | Nome do arquivo JSON |

Para testar localmente com a Green API, exponha a porta com um túnel (ex.: ngrok) e cadastre `https://SEU-ENDERECO/webhook` como URL de webhook da instância.

## Próximos passos

- Validar a origem das requisições do webhook
- Trocar o arquivo JSON por um banco de dados

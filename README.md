# Automações ServiceNow

Scripts em Python que automatizam tarefas repetitivas de atendimento no ServiceNow através da REST API. Foram desenvolvidos e testados numa instância pessoal de desenvolvimento (PDI), sem dados de clientes.

| Projeto | O que faz | Destaques |
| --- | --- | --- |
| [automated-labels](automated-labels) | Aplica o marcador certo em cada caso conforme o grupo do chamado atrelado (incident ou sc_req_item) | Roda como serviço em Docker, com healthcheck, limite de falhas consecutivas e log em arquivo |
| [auto-resolve-cases](auto-resolve-cases) | Busca em ciclo os casos abertos automaticamente e ainda não fechados, e os resolve | Healthcheck periódico e controle de falhas HTTP consecutivas |

## Stack
Python · Requests · ServiceNow REST API (Table API) · python-dotenv · Docker / Docker Compose

## Como rodar
Cada pasta tem o próprio README com instalação e configuração. Em resumo:

```bash
cd automated-labels
cp .env.example .env   # preencha instância, usuário e senha
docker compose up -d
```

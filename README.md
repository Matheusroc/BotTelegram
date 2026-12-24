# Bot de Telegram

Bot que fiz em junho de 2023 para aprender Python. É um projeto de estudo, e deixei o código do jeito que eu escrevia na época.

Em 2026 mexi só no necessário: tirei o token de dentro do código e removi comandos antigos.

## O que ele faz

| Comando | Resposta |
|---|---|
| `/start` | Mensagem de boas-vindas |
| `/help` | Mensagem de ajuda |
| `/utils` | Lista de ferramentas úteis |
| `/Olhe` | Avisa que está vendo o chat |

Se o comando não existe, ele avisa.

## O que eu pratiquei aqui

- Separar o código em arquivos, um para cada comando
- Funções assíncronas com `async` e `await`
- Usar uma API de verdade, com a biblioteca `python-telegram-bot`

## Como rodar

1. Crie um bot no [@BotFather](https://t.me/BotFather) e copie o token.
2. Instale a biblioteca: `pip install python-telegram-bot`
3. Coloque o token na variável de ambiente `TELEGRAM_BOT_TOKEN`.
4. Rode `python main.py`

---

Hoje eu construo sistemas para a rotina fiscal. [Veja no meu site](https://matheusdarocha.com.br).

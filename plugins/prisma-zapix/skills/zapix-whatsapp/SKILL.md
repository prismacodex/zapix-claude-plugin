---
name: zapix-whatsapp
description: Use when the person wants to check Prisma Zapix WhatsApp channels or send a WhatsApp message through Zapix (the zapix MCP server tools list_channels, get_channel_status, send_text_message).
---

# WhatsApp pelo Prisma Zapix

O servidor MCP `zapix` dá acesso aos canais de WhatsApp que a pessoa autorizou no Prisma Zapix.

## Ferramentas

- `list_channels`: canais autorizados, com ID e status (`connected`, `connecting`, `disconnected`). Comece por aqui.
- `get_channel_status`: status de um canal. Passe `channelId` quando houver mais de um canal.
- `send_text_message`: envia texto. `to` no formato internacional só com dígitos (ex.: `5511987654321`), `text` e, se houver mais de um canal, `channelId`.

## Como agir

1. Antes de enviar, confirme com a pessoa o canal, o número e o texto exato. Enviar é uma ação real para um contato real.
2. Se o canal não estiver `connected`, não tente enviar: oriente a reconectar o WhatsApp no painel (https://zapix.prismacodex.com/dashboard).
3. `send_unconfirmed` não significa falha certa: informe o `messageId` e não reenvie sem a pessoa confirmar.
4. `rate_limited`: o limite é de 60 chamadas por minuto por conexão; espere e tente de novo.
5. Se o servidor pedir autorização de novo (conexão revogada), a pessoa reconecta pelo `/mcp`.
6. Para mudar canais ou permissões, a pessoa revoga a conexão em Painel → MCP e autoriza de novo.

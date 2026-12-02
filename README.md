# Prisma Zapix para Claude Code

Plugin oficial do [Prisma Zapix](https://zapix.prismacodex.com): use seus canais de WhatsApp no Claude Code.

- Servidor MCP remoto `https://zapix.prismacodex.com/mcp`, autorizado por OAuth.
- Ferramentas: `list_channels`, `get_channel_status` e `send_text_message`.
- Skill `zapix-whatsapp` com as regras de uso (confirmar destinatário e texto antes de enviar).

## Instalação

No Claude Code:

```
/plugin marketplace add prismacodex/zapix-claude-plugin
/plugin install prisma-zapix@prisma-zapix
```

Depois rode `/mcp`, escolha `zapix` e autorize no navegador. Você escolhe o espaço, os canais e as permissões. Só Donos e Administradores de um espaço podem autorizar.

A autorização vira uma chave "MCP · Claude Code" em Chaves API no painel do Zapix. Para desconectar, revogue em Painel → MCP.

## Sem o plugin

```
claude mcp add --transport http zapix https://zapix.prismacodex.com/mcp
```

No Claude.ai ou Claude Desktop: Configurações → Conectores → Adicionar conector personalizado, com a URL `https://zapix.prismacodex.com/mcp`.

No Codex:

```
codex mcp add zapix --url https://zapix.prismacodex.com/mcp
```

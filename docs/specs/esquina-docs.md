# Esquina (documentos fiscais) via MCP: movido

A proposta de um cliente da API da Esquina neste repositório foi substituída (30/nov/2026) por um servidor MCP
próprio, dentro do monorepo `esquina-games/email`: Worker separado (`apps/mcp`), ligado ao Worker principal por
service binding (entrada nomeada `McpPorta`), com login OAuth do escritório no lugar da chave `esq_live_` guardada
aqui.

Spec: `esquina-games/email`, `docs/spec/60-mcp.md`.

Nada a implementar neste repositório. O prefixo `/esquina/*` (Worker `esquina-mcp`, automação social) não tem
relação com isto.

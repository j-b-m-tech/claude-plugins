# jones-plugins

Marketplace pessoal de plugins do Claude Code.

## Plugins

| Plugin | O que faz |
|---|---|
| `music` | Skill `/music` + servidor MCP `free-music-library-mcp`: trilhas livres de direitos com licença filtrada e crédito pronto. |

## Instalar num computador

```
/plugin marketplace add j-b-m-tech/claude-plugins
/plugin install music@jones-plugins
```

## Usar nas sessões em nuvem

No repositório onde a sessão roda, crie ou edite `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "jones-plugins": {
      "source": { "source": "github", "repo": "j-b-m-tech/claude-plugins" }
    }
  },
  "enabledPlugins": {
    "music@jones-plugins": true
  }
}
```

No ambiente de nuvem:
- Variável de ambiente `MUSIC_MCP_JAMENDO_CLIENT_ID` com o client ID do Jamendo (opcional; sem ela o Jamendo fica de fora).
- Script de setup com `pip install uv` se o `uvx` não existir.

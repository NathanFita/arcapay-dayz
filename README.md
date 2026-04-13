# ArcaPay - DayZ

Integração do ArcaPay com servidores DayZ via RCON ou CFTools.

## Script RCON Universal

Este jogo usa o script **RCON Universal** do ArcaPay:
**https://github.com/NathanFita/arcapay-rcon**

## Configuração

No painel do ArcaPay, configure a conexão RCON do seu servidor DayZ:

| Campo    | Valor                          |
| -------- | ------------------------------ |
| Host     | IP do seu servidor DayZ        |
| Porta    | `2302` (padrão BattlEye RCON)  |
| Senha    | Definida no `BEServer.cfg`     |

A senha RCON fica no arquivo `BEServer.cfg` do seu servidor:

```
RConPassword minha_senha_rcon
```

Se estiver usando **CFTools**, configure o token da API no painel ao invés do RCON direto.

## Comandos Exemplo

```
#kick <player_id> <motivo>
#ban <player_id> <tempo> <motivo>
#shutdown
#restart
say -1 Mensagem para todos os jogadores
```

## Links

- **ArcaPay**: https://arcapay.org
- **Discord**: https://discord.gg/atlanta

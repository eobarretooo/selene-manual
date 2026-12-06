# Comandos de administração

O comando **/admin** aparece só para quem tem a permissão **Gerenciar servidor**. Para liberar a outros cargos (moderadores, por exemplo), vá em **Configurações do servidor → Integrações → Selene S.A.**

Toda ação fica guardada no registro.

| Comando | O que faz |
|---|---|
| `/admin ver membro` | Mostra a situação do jogador: dinheiro, quanto ganhou na temporada, posição no ranking, progresso e se está bloqueado. |
| `/admin compensar membro valor motivo` | Dá dinheiro para corrigir um erro. **Não conta para o ranking.** Exemplo de valor: `150,50`. |
| `/admin bloquear membro motivo` | Impede o membro de jogar e o tira do ranking. |
| `/admin desbloquear membro` | Libera um membro bloqueado. |
| `/admin resetar membro` | Apaga o progresso do jogador **nesta temporada**. Pede confirmação antes. |
| `/admin registro` | As últimas ações de administração, com quem fez e o motivo. |
| `/admin anunciar-temporada` | Posta de novo o anúncio da última temporada fechada (se ele não saiu, por exemplo). |

{% hint style="warning" %}
`/admin resetar` não tem volta. Medalhas e títulos de temporadas passadas não são apagados.
{% endhint %}

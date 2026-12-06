# Configurar o servidor

## /config
Só quem tem a permissão **Gerenciar servidor** vê esse comando.

Ele abre um painel para escolher o **canal do jogo**. Ao escolher, o bot manda lá a mensagem **Como jogar** e fixa. Se ela já estiver fixada, ele não manda de novo.

O canal do jogo:

* É onde se joga: fora dele, o bot responde pedindo para jogar lá.
* É onde sai o **feed de conquistas** (tesouros, zonas novas, medalhas, quem está em 1º).
* É onde o **fim da temporada** é anunciado, com o pódio e os títulos.

Sem canal definido, o jogo funciona em qualquer canal, as conquistas saem no canal onde a pessoa estava jogando e o anúncio do fim da temporada não é postado.

{% hint style="info" %}
`/manual`, `/ajuda` e `/config` funcionam em qualquer canal, mesmo com o canal do jogo definido.
{% endhint %}

## Temporadas
* Cada temporada dura **um mês** e vira sozinha à meia-noite do dia 1 (horário de Brasília).
* Todos recomeçam do zero; títulos e medalhas ficam para sempre.
* O anúncio do fim da temporada sai no canal do jogo.

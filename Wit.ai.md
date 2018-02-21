**Wit.ai** é a **Natural Language Processing** (_Processamento de Linguagem Natural_) utilizada neste workshop. Seu objetivo é entender a _intenção_ do usuário, ou seja, o que ele quis dizer com a mensagem analisada. Existem muitas maneiras de tentar entender o que usuário quer dizer, Wit.ai é apenas 1 ferramenta das muitas que existem no mercado.

Wit.ai é de fácil configuração! Aqui vamos criar nossa aplicação, que vai estar preparado para entender a mensagem e retornar uma resposta contendo o que foi reconhecido. 

## Como criar uma aplicação?

Após criar a conta no [https://wit.ai/](https://wit.ai/), é preciso criar um APP
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/new_app.png]]

É preciso escolher informações importantes como: nome, descrição, lingua e se a aplicação é pública ou privada.
Neste caso vamos fazer pública mesmo. 👍 
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/configuracao_inicial.png]]

Então teremos a página inicial da nova aplicação:
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/pagina_inicial.png]]

## Como configurar as intenções?
Na página inicial, logo que criamos a aplicação, já temos 1 intenção criada. Esta intenção está vazia, mas é por ali que podemos iniciar com o mapeamento mais fácil: **saudações**!

Vamos mapear saudações básicas para que começar.
Na intenção (clicando em _intent_) vemos tudo vazio, e no modo default: _trait_, usado para reconhecer _traços_. Mas neste nosso caso, queremos mapear _palavras-chave_, já que saudações são simples e não precisa de nenhum outro tipo de processamento maior. Em uma conversa entre humanos, se uma pessoa diz "oi", o mais comum é obter a resposta "olá" (ou algo semelhante), certo? 
Então, assim é como você vai achar o _intent_, vazio:
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/intent_vazio.png]]

Assim é como nós vamos configurá-lo:
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/intent_saudacao.png]]





by: @andressa

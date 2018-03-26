# Adaptadores
Agora já temos um robo que consegue responder como informaçoes sobre o clima! O que é muito legal, mas voces devem ter notado que a maneira pela qual interagimos com o robo nao é das melhores. Hubot tem um conceito chamado [Adaptadores](https://hubot.github.com/docs/adapters/) que nos permite plugar o Hubot em plataformas de comunicaçao mais amigaveis, como facebook, slack, telegram e outros.  
O que o adaptador faz é substituir a maneira que estamos conversando com o hubot atualmente, através do terminal, por algum outro canal.
Caso tenha interesse em saber quais plataformas possuem adaptadore para o Hubot aqui vai algumas dicas:
* [Os mais populares](https://hubot.github.com/docs/adapters/)
* [Github](https://github.com/search?q=topic%3Ahubot-adapter&type=Repositories)
* [NPM](https://www.npmjs.com/search?q=hubot%20adapter&ranking=popularity)
* [Criando seu proprio adaptador](https://hubot.github.com/docs/adapters/development/)

# Configurando o adaptador para o Gitter.im
Para exemplificar o uso de adaptadores usaremos o adaptador para [Gitter.im](https://gitter.im/), e por falar nisso voce pode conversar com o nosso Robo no [canal do Workshop](https://gitter.im/chatbot_workshop/Lobby)
Usaremos este [adaptador](https://github.com/kcjpop/hubot-gitter) para integrar o nosso robozinho com o gitter.

## Plugando o adaptador Gitter no Hubot
* Instale o `hubot-gitter`, digitando o seguinte comando na pasta raiz do projeto: `npm install hubot-gitter`.
* Abra o arquivo `package.json` e substitua a linha `"start": "npm run hubot"` por `"start": "npm run hubot -- -a gitter"`
* Agora precisamos adicionar duas novas variaveis de ambientes: `ROOM` e `TOKEN`. sendo `ROOM` a sala que voce quer conectar seu bot e `TOKEN` um token de acesso para o Gitter.  
  
*Pronto!* Quando voce rodar novamente a sua aplicaçao voce já pode conversar com o seu robo através da sala escolhida.

### Descobrindo a `ROOM`
Caso quisessemos adicionar um robo no canal `https://gitter.im/chatbot_workshop/Lobby` a variavel `ROOM` é tudo que vem depois do `https://gitter.im/`, ou seja `chatbot_workshop/Lobby`.
Adicionariamos no arquivo `.env` o seguinte:  
`ROOM=chatbot_workshop/Lobby`.

### Gerando um `TOKEN`
* Vá para: https://developer.gitter.im/ e faça Sign in.
* Voce sera redirecionado para https://developer.gitter.im/apps, onde aparecerá seu Personal Access Token, este valor que usaremos como a variavel `TOKEN` do nosso adaptador.
Adicionariamos no arquivo `.env` o seguinte:  
`TOKEN=TOKEN_FALSO_DE_EXEMPLO`.  

![Gitter Personal Token Example](https://github.com/asserdna/chatbot_workshop/blob/master/img/gitter_personal_token.png)
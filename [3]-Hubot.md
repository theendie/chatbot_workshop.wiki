![hubot logo](https://github.com/asserdna/chatbot_workshop/blob/master/img/hubot_logo.png)
[Hubot](https://hubot.github.com/) é um projeto open-souce, do Github, que foi criado com o intuito de facilitar e automatizar tarefas através de chats. E é ele que utilizaremos como ferramenta de conversaçao, o motivo pelo qual adotamos hubot é que ele já faz todo o trabalho _BORING_ de preparar uma interface de comunicaçao. Basicamente ele fica ouvindo mensagens de alguma lugar, e toma acoes de acordo com a mensagem.

## Começando a brincadeira
Voce pode seguir a [documentacao oficial](https://hubot.github.com/docs/) para criar o seu hubot, mas nao recomendamos seguir este caminho.
Para poupar tempo preparamos a configuraçao inicial para alavancar nosso trabalho de hoje. Se voce ainda baixou o código inicial, coce pode baixar [AQUI](https://github.com/asserdna/chatbot_workshop/releases/download/0.0.1/witai-chatbot.zip), após deszipar voce verá a seguinte estrutura:
```
├── Dockerfile
├── dotenv.sh
├── external-scripts.json
├── package-lock.json
├── package.json
├── src
│   ├── parser.js
│   └── scripts
│       └── hubot.js
└── start.sh
```

Os arquivos relevantes neste momento sao: `external-scripts.json` e `src/scripts/hubot.js`.  
`src/scripts/hubot.js` é um arquivo importante, é ele o nosso primeiro arquivo executado quando rodamos o hubot. Vale ressaltar que este arquivo precisa ter este nome `hubot.js` e que ele precisa estar dentro da pasta `scripts` ou `src/scripts`, portanto se durante o workshop ele for movido ou renomeado, o Hubot nāo funcionará.
Esse script possui o seguinte formato:
```
const ANYTHING = /.*/i;

function answerMessage(res) {
  const userMessage = res.match.input;
  res.send(`Voce disse mesmo isso? ${userMessage}`);
}

module.exports = robot => {
  robot.hear(ANYTHING, answerMessage);
};
```

A funçao `robot.hear` recebe dois parametros, o primeiro parametro é uma expressao regular e o segundo uma funcao que será a açao que o robo tomara quando uma mensagem recebida for avaliada com a expressao regular.  
No exemplo acima, qualquer mensagem que o robo receber ele vai perguntar `Voce disse mesmo isso?` repetindo a mensagem que foi recebida.

`external-scripts.json` contem uma lista de scripts que adicionam comportamentos ao hubot, durante o nosso workshop nao utilizaremos nenhum script externo, mas é interessante saber que existe a possibilidade. Um caso bem comum disto é o [hubot-heroku-keepalive](https://github.com/hubot-scripts/hubot-heroku-keepalive), um script que fica acordando sua aplicaçao no heroku, útil quando voce nāo quer pagar nada para hospedar a aplicaçao ;)  

## Inicializando o Hubot pela primeira vez.
Instruçoes de como rodar o hubot se encontra no [README.md](https://github.com/asserdna/chatbot_workshop#rodando-localmente) do projeto.  
Tire uns minutos para rodar a aplicaçao, procurar entender o fluxo e mexer um pouco com ele.
Qualquer dúvida pergunta a um dos facilitadores.
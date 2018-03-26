# Integrando o Wit.ai com o Hubot
## API
O Wit.ai possui uma API que pode ser usada para processar as mensagens, basta clicar na aba Settings do seu projeto que voce obtem instrucoes de como fazer.
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/wit-ai-settings-tab.png]]

## node-wit (RECOMENDADA)
Neste workshop utilizaremos a biblioteca [node-wit](https://github.com/wit-ai/node-wit) para processar nossas mensagens. A instalaçao é bem facil:  
* `npm install --save node-wit`  
* adicione no `.env` o token da sua aplicacao do WIT, no exemplo da figura acima seria: `WIT_ACCESS_TOKEN=TOKEN_FALSO`
* crie um arquivo chamado `wit.js` e cole o seguinte:  
```js
const { Wit } = require('node-wit');
const WitClient = new Wit({ accessToken: process.env.WIT_ACCESS_TOKEN });

module.exports = {
  processNaturalLanguage: async message => WitClient.message(message, {}),
};
```

Agora no nosso `src/parser.js` podemos alterar para:
```js
const { processNaturalLanguage } = require('./wit');

exports.answer = async message => {
  const proccessedMessage = await processNaturalLanguage(message);
  return answer(JSON.stringfy(proccessedMessage));
};
```
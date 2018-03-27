## 1. Como criar entidades 

Na página inicial, logo que criamos a aplicação, já temos 1 entidade criada (Entity). Mas é legal criarmos as nossas próprias entidades.

Logo no início da página principal, temos um campo de validação da sentenças: 
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/sentence.png]]
É por aqui que podemos criar nossas entidades, à partir da mensagem que iremos analisar e reconhecer.


**1.1. Sentença que irá reconhecer:**
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/greeting_sentence.png]]
**1.2. Depois de 2 ENTER's, foi criado a entidade _greeting_:**
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/greeting_created.png]]
**1.3. Dentro da entidade existe uma estrutura parecida com dicionário (chave, valor):**
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/greeting_created.png]]
**1.4. Wit.ai vai reconhecer qualquer um dos sinônimos e retornar a chave correta:**
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/greeting_keywords.png]]
Aqui é importante notar também os diversos tipos de estratégia de pesquisa. Aqui usaremos mais keywords (que são os dicionários).

### Que tal tu fazer agora os tchaus e até mais? 
Dica: Utilize o nome da Entidade e chave como 'farewell'.

Se criarmos apenas a Entidade, no terminal do Hubot vai retornar o objeto JSON do que foi reconhecido. Lembre-se de tratar o JSON na sua aplicação Hubot. No nosso código de apoio veja como fizemos.
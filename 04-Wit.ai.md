
**Wit.ai** é a **Natural Language Processing** (_Processamento de Linguagem Natural_) utilizada neste workshop. Seu objetivo é entender uma sentença (mensagem do usuário) e devolver uma analise do que foi reconhecido. Existem muitas maneiras de tentar entender o que usuário quer dizer, Wit.ai é apenas 1 ferramenta das muitas que existem no mercado. Mesmo utilizando o Wit.ai, existem também muitas maneiras de entender a sentença da mensagem mandada pelo usuário.

Wit.ai é de fácil configuração! Aqui vamos criar nossa aplicação e configurá-la para que seja analisado uma mensagem e retornando o que foi reconhecido! Segue abaixo o passo-a-passo.

## 1. Como criar uma aplicação?

### 1.1  Criar projeto
Após criar a conta no [https://wit.ai/](https://wit.ai/), é preciso criar um APP
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/new_app.png]]

### 1.2 Configurar
É preciso escolher informações importantes como: nome, descrição, lingua e se a aplicação é pública ou privada.
Neste caso vamos fazer pública. 👍 
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/config.png]]

### [Resultado] Página inicial
Então, teremos a página inicial da nova aplicação:
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/init.png]]


## 2. Como configurar as entidades?

### 2.1 Entidade Padrão
Na página inicial, logo que criamos a aplicação, já temos 1 entidade criada.
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/empty_entity.png]]

### 2.2 Criar entidade nova

### 2.2.1 Criar entidade diretamente
Na página inicial, basta preencher com o nome da entidade. Se esta entidade não existe ainda, basta apertar ENTER e _magicamente_ é criada a nova entidade. 😄 
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/search_entity.png]]
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/entity_created.png]]

### 2.2.2. Criar entidade pela sentença esperada
Outra maneira de se criar entidade é preenchendo o campo que valida a sentença que viria do usuário. Desta maneira é reconhecidas as palavras já mapeadas e ainda é possível selecionar a palavra que queremos mapear para uma entidade ainda não existente, e criado ali, na hora. 😃 
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/entity_sentence.png]]
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/entity.png]]

 
É possível criar novas entidades, com sua própria estratégia de procura.
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/new_entity.png]]

### 2.3 Configurar entidade
Ao entrar em alguma entidade, vemos as estratégias de procura, como visto anteriormente. Neste caso, está vazio e no modo default: _trait_, usado para reconhecer _traços_.

Ao mudar esta estratégia, esta mensagem aparece para que seja confirmado esta ação.
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/entity_message.png]]
Esta imagem assustadora aparece pois, uma vez que é alterado a estratégia de procura, pode ser que as configurações salvas anteriormente sejam perdidas.

### 2.4 Entidade com a estratégia "Keywords"
Esta estratégia é a que mais utilizaremos neste tutorial, uma vez que é simples e de rápida configuração. 

### 2.4.1 

### Testar sentença
Para testarmos se deu certo, voltamos para a página inicial da aplicação. Existe a parte _Test how your app understands a sentence_ ("Como seu app entende uma sentença"), que é justamente para escrevermos as frases e testarmos se nosso wit.ai conseguiu entender como queríamos que ele entendesse.
Olha como ficou (se deu certo 🤓):
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/teste_sentenca.png]]
Ainda tem a opção de testar se reconheceu e ainda ver exatamente como wit.ai vai retornar (dai mostra o JSON que irá retornar pra outra aplicação [spoiler: Hubot] que está consumindo do wit.ai).
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/teste_sentenca_retorno.png]]


### Outras intenções
Com isso já temos o núcleo do robozinho, que vai reconhecer os "olá"s do nosso futuro chatbot.
Nestas sessões abaixo, vamos aprofundar mais e mostrar outros reconhecimentos:
* [Intenção para saber previsão de tempo](https://github.com/asserdna/chatbot_workshop/wiki/06---Query-de-Tempo)
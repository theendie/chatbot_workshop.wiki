
**Wit.ai** é a **Natural Language Processing** (_Processamento de Linguagem Natural_) utilizada neste workshop. Seu objetivo é entender a _intenção_ do usuário, ou seja, o que ele quis dizer com a mensagem analisada. Existem muitas maneiras de tentar entender o que usuário quer dizer, Wit.ai é apenas 1 ferramenta das muitas que existem no mercado. Mesmo utilizando o Wit.ai, existem também muitas maneiras de entender a sentença da mensagem mandada pelo usuário.

Wit.ai é de fácil configuração! Aqui vamos criar nossa aplicação e configurá-la para que ela entenda quando o usuário manda uma saudação, retornando o que foi reconhecido! Segue abaixo o passo-a-passo.

## 1. Como criar uma aplicação?

### 1.1  Criar projeto
Após criar a conta no [https://wit.ai/](https://wit.ai/), é preciso criar um APP
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/new_app.png]]

### 1.2 Configurar
É preciso escolher informações importantes como: nome, descrição, lingua e se a aplicação é pública ou privada.
Neste caso vamos fazer pública. 👍 
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/configuracao_inicial.png]]

### [Resultado] Página inicial
Então, teremos a página inicial da nova aplicação:
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/pagina_inicial.png]]


## 2. Como configurar as entidades?

### Entidade Padrão
Na página inicial, logo que criamos a aplicação, já temos 1 entidade criada. Esta entidade está vazia, mas é por ela que podemos iniciar nosso mapeamento de **saudações**!
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/intent_vazio.png]]

### Criar intenção nova
É possível criar novas 

### Configurar intenção
Clicando no botão _intent_, vemos as informações da intenção. Neste caso, está vazio e no modo default: _trait_, usado para reconhecer _traços_.


No nosso caso, queremos mapear _palavras-chave_, já que saudações são simples e não precisa de nenhum outro tipo de processamento. Em uma conversa entre humanos, se uma pessoa diz "oi", o mais comum é obter a resposta "olá" (ou algo semelhante), certo? Não é uma frase que precisamos entender o contexto, são apenas palavras soltas.


Então, clique em _keywords_ e vai aparecer uma mensagem meio assustadora:
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/mensagem_keywords.png]]
Mas vai firme, que sabemos que vai mudar _como esta intenção funciona_. Como esta intenção era vazia mesmo, então não tem problema modificarmos o tipo dela, não perderemos nada nesta operação. 😅


Na parte _keywords_, temos uma coluna de **keywords** e ao lado temos outra coluna de **synonyms**. Preenchemos simplesmente com nossa _palavra-chave_: "_saudacao_", que tem seus _sinônimos_: "_eae_", "_eai_", "_hey listen!_", "_oi_", "_olá_". Se o usuário mandar qualquer um desses sinônimos, então wit.ai vai entender que pertencem à palavra-chave _saudacao_ e sua resposta vai ser algo como "ei, eu entendi o que você disse, e isto é uma saudacao". Obs.: lembrando que estou escrevendo saudacao só pra não bugar porque né, sabemos que nosso cedilha judia as vezes 🤐 
[[https://github.com/asserdna/chatbot_workshop/blob/master/img/palavras_chave.png]]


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
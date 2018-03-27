Explicaremos duas maneiras pelas quais podemos rodar a nossa aplicaçao.
# Preparando o ambiente
Você pode escolha *uma* das opçoes abaixo. Nao é necessario seguir as duas.

## Docker (RECOMENDADA)
Tudo o que precisamos fazer é instalar o Docker CE de acordo com a [documentaçao OFICIAL](https://docs.docker.com/install/#supported-platforms) ou clicar no link abaixo de acordo com a sua plataforma
* [MACOS](https://docs.docker.com/docker-for-mac/install/) ou `brew cask install docker`
* [Windows 10](https://docs.docker.com/docker-for-windows/install/)
* [CentOS](https://docs.docker.com/install/linux/docker-ce/centos/)
* [Debian](https://docs.docker.com/install/linux/docker-ce/debian/)
* [Fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)
* [Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

## **OU** Node
Para rodar nossa aplicaçao precisaremos do Node em sua versao **8 ou superior**.  
Instale o Node LTS de acordo com a [documentaçao OFICIAL](https://nodejs.org/en/download/)

Caso voce já tenha Node em uma versao anterior a 8 e nao queira/possa atualizar, aconselhamos que use [NVM](https://github.com/creationix/nvm) para este projeto.

# Criando o Chatbot
Para melhor aproveitar nosso tempo neste workshop, disponibilizamos a estrutura inicial do projeto [AQUI](https://github.com/asserdna/chatbot_workshop/releases/download/0.0.1/witai-chatbot.zip). É só baixar, deszipar e Pronto! Já podemos começar a ensinar o nosso robozinho a falar.

Dentro do arquivo zip temos os seguinte arquivos:
```
.
├── Dockerfile
├── dotenv.sh
├── external-scripts.json
├── package-lock.json
├── package.json
├── src
│   ├── parser.js
│   └── scripts
│       └── hubot.js
└── start.sh
```

Rode a aplicaçao uma vez para verificar se tudo está OK. Caso tenha docker, é só ir na pasta pelo terminal e digitar o seguinte comando `sh start.sh`, caso tenha instalado com nome rode este comando `npm start`.
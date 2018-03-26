Explicaremos duas maneiras pelas quais podemos rodar a nossa aplicaçao.
# Docker (RECOMENDADA)
## Instalando Docker
Tudo o que precisamos fazer é instalar o Docker CE de acordo com a [documentaçao OFICIAL](https://docs.docker.com/install/#supported-platforms) ou clicar no link abaixo de acordo com a sua plataforma
* [MACOS](https://docs.docker.com/docker-for-mac/install/) ou `brew cask install docker`
* [Windows 10](https://docs.docker.com/docker-for-windows/install/)
* [CentOS](https://docs.docker.com/install/linux/docker-ce/centos/)
* [Debian](https://docs.docker.com/install/linux/docker-ce/debian/)
* [Fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)
* [Ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

# Node
Para rodar nossa aplicaçao precisaremos do Node em sua versao **8 ou superior**.
Instale o Node LTS de acordo com a [documentaçao OFICIAL](https://nodejs.org/en/download/)

Caso voce já tenha Node em uma versao anterior a 8 e nao queira/possa atualizar, aconselhamos que use [NVM](https://github.com/creationix/nvm) para este projeto.

Para rodar o Hubot e conversar com nossa aplicação (por meio das palavras-chave cadastradas no Wit.ai), rode o comando:
```
bin/hubot
```
E divirta-se :P
Se os astros estiverem alinhados, é para retornar, de forma randômica, as respostas estáticas que estão no script src/answers/static.js quando este robozinho reconhecer a palavra-chave "grettings". Se escrevermos "oi", deve retornar alguma resposta!

Sabemos o básico de como criar e configurar Entidades, usando a estratégia de Keywords. Agora vamos aprofundar um pouco mais o nosso conhecimento (e brincar mais de JS, no Hubot).

No **Wit.AI**, precisamos desta estrutura:

**Entidade**: _city_

(POA, ['Porto Alegre'])


**Entidade**: _weather_

(weather, ['tempo', 'chuva', 'clima', 'temperatura', 'sol', 'chuva'])


**Entidade**: _wit/datetime_

essa entidade é do próprio **Wit.ai**, para mapea-lá basta procurar alguma palavra tipo 'amanhã' (que remeta a data) e esta entidade vai aparecer automaticamente. Lembre-se que é de suma importância que a linguagem do projeto esteja em portugues para que reconheça palavras em português (amanhã, hoje, segunda-feira, etc).

Veja o código de implementação (weather.js) e chame algum instrutor para conversar ;)
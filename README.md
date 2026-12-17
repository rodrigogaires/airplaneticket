# airplaneticket

Globo 3D de viagens: países visitados, linha do tempo, destinos desejados e preço mês a mês das passagens saindo de Porto Alegre (Google Flights), com histórico, custo total para duas pessoas, clima e vistos.

Site estático: `index.html` lê `countries.json`, `cities.json` e as texturas `night.jpg`, `day.jpg` e `sky.jpg`. Não precisa de build.

Os preços são atualizados por uma tarefa diária, que reescreve as linhas `const MP`, `const HIST`, `const COMBO` e `const CHECKED` do `index.html`.

Github -> Travis => docker push => Heroku

.travis.yml on konfiguroitu deployaamaan herokuun on_success skriptissä, tämän vuoksi pull requestien buildaamisen päällä pitäminen ei ole kannattavaa sillä travis deployaa myös ne. Jotta deployment onnistuu on repoa seuraavaan travikseen asetettava ympäristömuuttujiin:  
DOCKER_USERNAME  
DOCKER_PASSWORD  
Jotka vastaavat heroku käyttäjää jolla on kontribuutio-oikeudet sovellukseen.

Herokun Docker toteutukseen liittyviä erikoisuuskia on myös herokun postgresql toteutus, jossa railsin tietokantayhteys toimii automaattisesti DATABASE_URL muuttujan kautta, jos palvelun siirtää pois herokusta on tietokantayhteys konfiguroitava muuten (kannan ajaminen containerissa ei ole hyvä ajatus).

Dockerfile käynnistää myös palvelimen $PORT ympäristömuuttujalla joka on Herokun oma muuttuja, tämä on vaihdettava johonkin muuhun ja EXPOSE käskyyn jotta palvelin on tavoitettavissa containerin ulkopuolelta.
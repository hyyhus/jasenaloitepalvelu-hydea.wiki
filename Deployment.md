Github -> Travis => docker push => Heroku

.travis.yml on konfiguroitu deployaamaan herokuun on_success skriptissä, tämän vuoksi pull requestien buildaamisen päällä pitäminen ei ole kannattavaa sillä travis deployaa myös ne. Jotta deployment onnistuu on repoa seuraavaan travikseen asetettava ympäristömuuttujiin:  
DOCKER_USERNAME  
DOCKER_PASSWORD  
Jotka vastaavat heroku käyttäjää jolla on kontribuutio-oikeudet sovellukseen.
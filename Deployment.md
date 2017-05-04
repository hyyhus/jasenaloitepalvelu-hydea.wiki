## Master  
Automaattisesti CI/CD tuotantoon menevä branch, se deployaantuu heroku appiin joka on rekisteröity service provideriksi hakassa.

## Integration  
Automaattisesti CI/CD:n kautta testiympäristöön menevä branch, sekin deployataan herokuun, mutta hydea-qa applikaatioon jossa kirjautuminen toimii [Hakan testipalvelimia vasten](https://wiki.eduuni.fi/display/CSCHAKA/Testipalvelimet). Kirjautumispainike ohjaa hakan testi idp:lle jossa tunnuksille teppo/testaaja ohjautuu takaisin applikaatioon ja kirjaa käyttäjän sisään. hydea-qa:ssa on myös mahdollistettu istunnon käyttäjän vaihtaminen [Käyttäjäsivulta](https://hydea-qa.herokuapp.com/users) impersonate napin kautta.

### Workflow
Muutokset tulisi tehdä siten, että branchille tehdään checkout masterista, toteutetaan muutokset, mergetetään integrationiin josta CI/CD deployaa ne hydea-qa:han ja kun muutoksiin ollaan tyytyväisiä viedään ne tuotantoon mergettämällä feature branch takaisin masteriin. INTEGRAATIOTA EI TULISI MISSÄÄN VAIHEESSA MERGETÄ MASTERIIN. Integration branchissa on eriäviä konfiguraatiomuutoksia liittyen hakan metadatan käsittelyyn, testeihin ym. ym. ym. joita ei haluta tuotantoympäristöön.  

## Github -> Travis => docker push => Heroku

.travis.yml on konfiguroitu deployaamaan herokuun on_success skriptissä, myös pull requestit buildataan, mutta niitä ei deployata. Jotta deployment onnistuu on repoa seuraavaan travikseen asetettava ympäristömuuttujiin:  
DOCKER_USERNAME = heroku tilin sähköpostiosoite  
DOCKER_PASSWORD = heroku tilin apikey  
Lisää tietoa miten heroku käsittelee dockeria:  
https://devcenter.heroku.com/articles/container-registry-and-runtime  
Miten travis pystyy deployaamaan docker containereita:  
https://docs.travis-ci.com/user/docker/  

## .travis.yml deployaa:   
* master branchin automaattisesti hydea applikaatioon
* integration branchin automaattisesti hydea-qa applikaatioon joka on hakan testi-idp:tä käyttävä ympäristö  

## Tietokannasta  
Herokun Docker toteutukseen liittyviä erikoisuuksia on myös herokun postgresql toteutus, jossa railsin tietokantayhteys toimii automaattisesti DATABASE_URL muuttujan kautta, jos palvelun siirtää pois herokusta on tietokantayhteys konfiguroitava muuten (kannan ajaminen containerissa ei ole hyvä ajatus).

## Dockerfilestä
Dockerfile käynnistää myös palvelimen $PORT ympäristömuuttujalla joka on Herokun käyttämä muuttuja. Mikäli sovellus halutaan siirtää johonkin toiseen palvelinympäristöö on tämä muutettava ja lisättävä EXPOSE käsky jotta palvelin on tavoitettavissa containerin ulkopuolelta.
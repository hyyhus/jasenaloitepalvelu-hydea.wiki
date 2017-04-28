Sovellus on konfiguroitu herokussa tekemään automaattisen päivittäisen varmuuskopion viimeiseltä seitsemältä päivältä.  

Heroku toolbeltilla näkee tallella olevat varmuuskopiot:  
heroku pg:backups --app hydea  
=== Backups  
ID    Created at                 Status                               Size     Database  
────  ─────────────────────────  ───────────────────────────────────  ───────  ────────  
a011  2017-04-27 10:12:43 +0000  Completed 2017-04-27 10:23:04 +0000  23.46kB  DATABASE  
a010  2017-04-26 10:13:25 +0000  Completed 2017-04-26 10:19:33 +0000  23.46kB  DATABASE  
a009  2017-04-25 10:15:05 +0000  Completed 2017-04-25 10:28:49 +0000  23.46kB  DATABASE  
a008  2017-04-24 10:11:46 +0000  Completed 2017-04-24 10:23:06 +0000  23.46kB  DATABASE  
a007  2017-04-23 10:15:57 +0000  Completed 2017-04-23 10:22:09 +0000  23.46kB  DATABASE  
a006  2017-04-22 10:14:58 +0000  Completed 2017-04-22 10:21:30 +0000  23.46kB  DATABASE  
a005  2017-04-21 10:14:40 +0000  Completed 2017-04-21 10:25:04 +0000  23.43kB  DATABASE  
a004  2017-04-20 11:45:58 +0000  Completed 2017-04-20 11:46:18 +0000  19.44kB  DATABASE  

Ylläolevassa esimerkissä 27.4. varmuuskopio palautetaan käskyllä:  
heroku pg:backups:restore a011 DATABASE_URL --app hydea --confirm hydea

Lisää ohjeita on:    
https://devcenter.heroku.com/articles/heroku-postgres-backups

Tietokantadumpin (snapshotteja ja muihin palveluihin siirtämistä varten) saa ladattua herokusta komennolla:  
pg_dump -d $(heroku config:get DATABASE_URL --app hydea) -c -O -f dump.sql                                                                                                                        
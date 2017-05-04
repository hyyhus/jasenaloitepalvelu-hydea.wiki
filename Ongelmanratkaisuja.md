## Komentorivin avaaminen
Tietokantaa pääsee käsittelemään suoraan RoRin konsolilla
[Asenna Heroku Command Line Interface (CLI)](https://devcenter.heroku.com/articles/heroku-cli)  
Konsoliyhteyden saa auki komennolla heroku console --app hydea

Idean saa haettua esimerkiksi:  
i = Idea.find_by(topic: "Unicafe Exactum auki 11-19")
tai  
i = Idea.where("topic like ?", "%hakusana%").first

Idean saa tuhottua verrattain turvallisesti komennolla:  
i.histories.each{|h| h.destroy}; i.comments.each{|c| c.destroy}; i.likes.each{|l| l.destroy}; i.destroy
Joka tuhoaa kaikki ideaan viitatut rivit muista tauluista ja lopuksi itse idean.
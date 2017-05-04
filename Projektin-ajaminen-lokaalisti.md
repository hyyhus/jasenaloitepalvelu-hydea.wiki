Sovellus käynnistyy sellaisenaan localhostissa, ulkoisia riippuvuuksia on sqlite3, xmlsec1 ja libxmlsec1-dev. Kirjautuminen vaatii hakan idp:tä toimiakseen. Tämän voi kiertää revertoimalla seuraavat neljä committia jolloin kirjautuneen käyttäjän pääsee vaihtamaan suoraan käyttäjälistauksesta.

commitin joka poistaa new sessionin reiteistä:  

7b14b7a25e94235876bb75e3d60198bbabd04748  

commitin joka estää käyttäjän asettamisen sessiokutsuilla:  

ce53a69a7fc149f4bcab65812d47f7f36f6eaf2e  

commitin joka poistaa users pagen impersonation napin:  

8b9a97f255d180f71bd1be3ee0d46dffc1a7a720  

commitin joka estää users sivulle navigoinnin muilta kuin admineilta:  

19f872a861fcc22318f1269ff0856056c073add6

Ylläolevat commitit ovat valmiiksi poistettuina integration branchista testauksen helpottamiseksi.
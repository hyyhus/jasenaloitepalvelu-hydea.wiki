Applikaation spesifit ympäristömuuttujat, Herokussa asetettuna Config Variablesiin, mutta mikäli sovelluksen haluaa asentaa toiselle palvelimelle nämä on asetettava esimerkiksi .env.production tiedostoon lisäämällä.

HAKA_METADATA_URL: Hakan metadatan osoite, linkki metadataan löytyy eduuni wikistä https://wiki.eduuni.fi/display/CSCHAKA/Metadata  
HAKA_SERVER_SIGN_CERT: Haka-metatiedon varmenne, https://wiki.eduuni.fi/display/CSCHAKA/Metadata on linkki jonka sisältö asetettava tähän muuttujaan.  
SAML_IDP_ENTITY_ID: Sovellus sallii kirjautumiset ainoastaan IDP:ltä jonka entityid metadatassa vastaa tätä muuttujaa  
SAML_MY_ENTITY_ID: Sovelluksen oma entityid siten kuin se löytyy metadatasta.  
SAML_MY_CERT: Sovelluksen käyttämä julkinen salausavain  
SAML_MY_PRIVATE_KEY: Sovelluksen yksityinen salausavain  
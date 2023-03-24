# Alkutoimet
Sovelluksen käyttöliittymä tehdään qt6-työkalulla. Niideen asennusta varte tehdään Python-virtuaaliympäristo. Sen pitää käyttää python versiota 3.9, uudempia versioita ei ole tuettu Pyqt6-kirjastoa käytettäessä.

## Virtuaaliympäristön luominen 
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käytettäessä. Ne annetaan Powershell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavasti "Set-ExecutionPolicy -ExecutionPolicy RemoteSigned" (komento tarvitsee antaa vain kerran).

Virtuaaliympäristö luodaan Visual Studio Coden Powershell terminaali-ikkunassa Komennolla: "python -m venv venv" joka luo projetkin hakemistoon alihaakemiston "venv", jonne tarvittavat ulkoiset kirjastot ladataan. Virtuaaliympäristö aktivoidaan luonnin jälkeen "venv/Scripts" -hakemistoa loytyvän "Activate.ps1"-skriptin avulla. Terminaalissa voi antaa Skripts-kansiossa komennon "./Activate", jolloin virtuaaliympäristö on aktiivinen. Taman lisäksi kannattaa tarkistaa, mitä python-tulkkia vs code käyttää.

![image](https://user-images.githubusercontent.com/122267879/227456882-a143cfe2-8d83-4c19-a7c3-2e1e4bd52c56.png)

## PyQt6-kirjastojen asennus
PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyödyntää qt Dsigner -ohjelmalla piirrettyjä käyttöliittymiä.

Varsinainen kirjasto asennetaan komennolla "pip install PyQt6" ja työkalut "pip install pyqt6-tools" 

**Qt designer**-ohjelma, jolla käyttöliittymät luodaan löytyy virtuaaliympäristön hakemistosta 

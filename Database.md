Een database is een systeem die gegevens opslaan en beheren, zodat deze gemakkelijk toegankelijk en georganiseerd zijn voor gebruikers. Ze worden vaak gebruikt om gegevens over klanten, producten, werknemers, bestellingen en andere informatie te beheren. Een database bestaat uit tabellen, velden en records die de verschillende elementen van de gegevensset beschrijven. Databases zijn een essentieel onderdeel van informatiesystemen en kunnen worden gebruikt in allerlei industrieën, waaronder financiën, gezondheidszorg, transport en onderwijs. 

## MongoDB
In mijn project maak ik gebruik van MongoDB een opensource document-georiënteerde database. Het verschil met een gewone database ten opzichte van MongoDB worden de gegevens van MonoDB opgeslagen in BSON (binair JSON) en is dus gemakkelijk op te halen van de cloud. MongoDB werd ook als enige database aangeraden door school en dus ben ik gelijk hiermee aan de slag gegaan. Ik heb geen problemen ervaren met het gebruik en de installatie van MongoDB, tot dusver nog een goede keuze en aanrader om het ook te gebruiken.

### Mongoose
Mongoose is een object-document mapper (ODM) voor Node.js en MongoDB. Het biedt een eenvoudige manier om de interactie met MongoDB te beheren. Met mongoose kun je gemakkelijk schema's definiëren, query's uitvoeren, validatie uitvoeren en middleware uitvoeren. Kortom, mongoose is een krachtig en flexibel hulpmiddel dat het makkelijker maakt om MongoDB te gebruiken in Node.js projecten. Ondanks dat dit dus gemakkelijker in gebruik zou zijn, werd er door bepaalde docenten dit alsnog afgeraden en dat heeft zelfs in een presentatie gestaan. Daarentegen heeft Janno onze Backend docent weer aangegeven dat het veel beter is. Ik heb er uiteindelijk van afgezien aangezien we al zoveel nieuwe stof en programma's kregen waaronder MongoDB zelf, waardoor ik besloot niet nog een nieuwe programma te gaan gebruiken.


## Database Fooduo
![Structuur_MongoDB](https://user-images.githubusercontent.com/112852815/225166957-31fb843e-d5c2-401b-a791-feba7a12cdee.jpg)

### Collections
Ik heb meerdere collections die ik gebruik voor de webapp Fooduo:

**Personen**
Voor de personen heb ik een aantal gegevens die ik gebruik voor het filteren. Voor de toekomst wil ik dit gaan uitbreiden met een top 3 favoriete gerechten, meerdere keukens kunnen kiezen, plaatjes van jezelf, plaatjes van gemaakt eten en nog veel meer leuke dingen. Aangezien het allemaal nieuw en best veel is heb ik ervoor gekozen om het nog simpel te houden.
<img width="1302" alt="Scherm­afbeelding 2023-03-15 om 00 32 27" src="https://user-images.githubusercontent.com/112852815/225165536-5ccc3133-02f8-446f-a9b9-a6c5ecd5f459.png">

**Keukens**
Wat betreft keukens is het helemaal simpel dit is simpelweg gewoon een database met verschillende landen, hiervoor had ik misschien wel een API kunnen gebruiken, wat ik nu heb is de images op de server, dat zou ik in de toekomst kunnen verplaatsen naar de database.
<img width="1290" alt="Scherm­afbeelding 2023-03-15 om 00 32 44" src="https://user-images.githubusercontent.com/112852815/225165554-0d88d9b6-de43-4538-8478-915136a18702.png">





## Wat zijn API's?
API oftewel Application programming interface is een software-interface waardoor 2 applicaties met elkaar kunnen communiceren. Een API is eigenlijk een soort tussenpersoon die constant het doorgeefluik is van informatie.

## Onderzoek verschillende API's

### Geolocation API
Voor mijn filtering feature zou ik ook goed een filter kunnen gebruiken die ervoor zorgt dat je binnen een bepaalde afstand wilt zoeken voor een match. Je wilt vaak niet van de ene kant van het land helemaal naar de andere kant. De geolocation API kan hierbij een uitkomst bieden. Met deze API kan je als gebruiker jouw locatie met de web applicatie delen. Wegens privacy redenen moet je hiervoor wel toestemming geven.

De Geolocation API wordt aangeroepen door middel van `navigator.geolocation` dit zorgt ervoor dat de browser de gebruiker om toestemming vraagt. Als de gebruiker toestemming geeft krijgt de browser toegang tot deze gegevens. 

Deze informatie kan opgeroepen worden op verschillende manieren.

`Geolocation.getCurrentPosition()` hierdoor krijg je de huidige locatie.

`Geolocation.watchPosition()` dit registreert elke keer wanneer de locatie wijzigt de informatie ook wordt bijgewerkt.

Bij beide gevallen heb je drie uitkomsten:
* Een succesvolle callback als de locatie succesvol is ontvangen.
* Een error callback wanneer de locatie onsuccesvol is ontvangen.
* Een optioneel object die ervoor zorgt dat je opties krijgt met de verkregen locatie.

### Vibration API
Ook de vibration API zou misschien een toevoeging kunnen zijn bij mijn feature. De API zegt het eigenlijk al het zorgt ervoor dat het apparaat trilt. De trillingen worden vertaald als een patroon van aan/uit pulsen die variëren in lengte. Deze lengtes worden bepaald door milliseconden.

Om deze API aan te roepen gebruik je `Navigator.vibrate()`

Een enkele vibratie van 2 seconden krijg je door de volgende code:
`window.navigator.vibrate(200);` of `window.navigator.vibrate([200]);`

Wanneer je een vibratie patroon wilt coderen gebruik je:
`window.navigator.vibrate([200, 100, 200]);`
Dit zorgt ervoor dat je een patroon creëert die 2 seconden trilt 1 seconde stopt en dan weer 2 seconden trilt.

### Local Font Access API
De Local Font Access API geeft toegang tot de gebruikers locale geïnstalleerde fonts. Dit betreft ook de stylen, families en de raw bytes van de onderliggende font bestanden.

`window.queryLocalFonts()` is de methode die de toegang geeft van een array vol lokaal geïnstalleerde fonts. 

Deze API is er voor ontworpen zodat enkel de benodigde data nodig is om de problemen op te lossen. Dit is wegens privacy redenen, daarom moet een gebruiker ook toegang geven voor deze API. 

### Themealdb
De laatste die API die ik heb onderzocht en misschien van toepassing kan zijn voor mijn concept is Themealdb, deze site beschikt over meerdere soortgelijke API's. Het zijn allerlei gegevens van gerechten en daarbij recepten. Aangezien mijn concept ook te maken heeft met eten, heb ik ook gekozen voor deze API en dan de versie waarbij random gerechten worden gegenereerd. Ik ga met deze API random gerechten ter inspiratie neerzetten op de doorverwijspagina. De manier waarop ik deze API heb aangeroepen is als volgt:

`const h4 = document.querySelector('h4');

fetch('https://www.themealdb.com/api/json/v1/1/random.php')
    .then(response => response.json())
    .then(data => {
        console.log(data.meals[0]);
        h4.innerHTML = data.meals[0].strMeal;
    });`






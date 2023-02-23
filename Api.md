# API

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


###

###

###
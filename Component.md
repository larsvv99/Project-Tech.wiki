De client-side component gaat eigenlijk gepaard met [progressive enhancement](https://github.com/larsvv99/Project-Tech/wiki/Enhancement), er moet namelijk ook ontworpen zijn voor de oudere apparaten. Om deze gebruikers niet uit te sluiten maak je gebruik van fallbacks waardoor een pagina wel wordt ingeladen, maar dan met een mindere user experience. Ook het gebruik van verschillende browsers kan een invloed hebben op de weergave van de site.

## Client side component Fooduo

### Random recepten
De gebruiker krijgt wanneer hij zichzelf heeft toegevoegd aan de database een random gerecht te zien op de volgende pagina. Dit is puur voor inspiratie en aanvulling van de pagina. Hij genereert via de [Themealdb API](https://github.com/larsvv99/Project-Tech/wiki/Api) telkens voor iedereen die Javascript kan draaien een random recept op de pagina. Wanneer een gebruiker geen gebruik maakt van Javascript staat daar een default recept.

### Fontstyle
Qua font-style hebben we ook een aantal fallbacks. Als de CSS wordt ingeladen en de gebruiker krijgt de gebruiker een lettertype te zien die wordt geladen van Google Fonts, wanneer deze niet gepakt wordt door een of andere reden kan je en font-family kiezen waarop de CSS kan terugvallen. Als de gebruiker dan helemaal geen CSS gebruikt wordt er een standaard lettertype gebruikt.

### Feedback
Om de gebruiksvriendelijkheid te bevorderen heb ik bij de filterfunctie een extra feedback element toegevoegd. Als je namelijk de filters niet aanklikt en toch wilt filteren, dan gaat dat niet. De filters zijn namelijk `"required"`. Als extra element krijg een vlak in beeld die aangeeft dat je de filters moet aanklikken. Als de gebruiker geen Javascript krijgt hij deze feedback dus niet en is het dus minder gebruiksvriendelijk.

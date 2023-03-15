Mijn concept bevat 2 kanten server side en client side, maar hoe werkt het precies en wat gebeurd er.

Allereerst moet de server die ik heb aangemaakt draaien, in het geval van het project doen wij dat op de localhost. Dit kan natuurlijk ook bij verschillende [deployment services](https://github.com/larsvv99/Project-Tech/wiki/Deployment). Als de server eenmaal draait kunnen we van start. De gebruiker doet een request wanneer hij een link invoert, vervolgens wordt via routes bepaald wat daarvan de uitkomst is, deze uitkomst wordt weer naar de gebruiker gestuurd zodat de gebruiker een pagina in beeld krijgt.

## Client-side
Als de gebruiker zich op de homepagina bevindt en doorgaat naar de volgende pagina komt hij telkens een nieuwe gerecht tegen dit wordt gegenereerd door een api en wordt door vertaald via javascript aan de client-side. Er is dus sprake van DOM-manipulatie. Vervolgens kan hij door naar het filteren van personen. Wanneer de filters niet ingevuld zijn en hij toch wilt filteren krijgt hij een melding die zegt dat hij verplicht is om filters te gebruiken. Ook dit gebeurd aan de client-side. 

## Server-side
Als de gebruiker zich op de homepagina bevindt kan hij zichzelf toevoegen aan de database. De database heeft een constante verbinding met de server. Wanneer het formulier is ingevuld wordt er een POST via de route naar de database gestuurd. In de route wordt aangegeven waar naartoe de data moet. Dit zijn de gegevens die uit het formulier komen in dit geval. Tegelijkertijd wordt de gebruiker naar de volgende pagina gestuurd. Als de gebruiker besluit door te gaan naar het filteren worden de keuken filters gegenereerd vanuit de database. Wanneer de gebruiker de filters aangeklikt heeft en begint te filteren wordt er een oproep gedaan naar de database met deze overeenkomsten. De filters waarop gefilterd kan worden is voor nu een nationaliteit keuken en een dieet van een persoon. De gebruiker wordt naar de resultaten pagina geleid waar de overeenkomende personen worden weergegeven. Dit gebeurd allemaal op de server-side. Dat is maar goed ook want wanneer dit op de client-side zou staan en een gebruiker kan niet gebruik maken van Javascript is de site gelijk niet meer bruikbaar. 

Wanneer er geen route wordt gevonden wordt de gebruiker geleid naar een 404 pagina die aangeeft dat de laatste request niet is gelukt. 

![image](https://user-images.githubusercontent.com/112852815/225160031-7bbd8287-456d-4168-9302-f305e103ab45.png)

## ES6
`var`, `let`, and `const` zijn allemaal manieren om variabelen te declareren in ES6, de nieuwste versie van JavaScript.

`var` werd gebruikt om variabelen te declareren in eerdere versies van JavaScript. Een variabele die gedeclareerd is met `var` kan op elk moment in de functie waarin deze is gedeclareerd, opnieuw worden toegewezen. Het bereik van een variabele gedeclareerd met var is functioneel, wat betekent dat deze beschikbaar is binnen de functie waarin deze is gedeclareerd en eventuele ingesloten functies.

`let` werd geïntroduceerd in ES6 en werkt net als `var`, maar heeft een block scope. Dit betekent dat een variabele gedeclareerd met `let` alleen beschikbaar is binnen de blokken waarin deze is gedeclareerd (bijvoorbeeld binnen een for-lus of if-verklaring). `let` variabelen kunnen opnieuw worden toegewezen binnen hun blok.

`const` is ook geïntroduceerd in ES6 en werkt op dezelfde manier als `let`, maar kan niet opnieuw worden toegewezen. Dit betekent dat de waarde van een `const` variabele niet kan worden gewijzigd nadat deze is toegewezen. Een `const` variabele moet altijd worden geïnitialiseerd wanneer deze wordt gedeclareerd.

Over het algemeen wordt aanbevolen om `let` of `const` te gebruiken in plaats van `var`, omdat ze een duidelijkere bereik hebben en daardoor minder bugs kunnen veroorzaken. Daarnaast helpt `const` bij het bevorderen van en het voorkomen van onbedoelde wijzigingen in variabelen.


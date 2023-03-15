# Templating

## Onderzoek 3 templating engines

Alle drie de templating engines zijn gemakkelijk te installeren, Pug heeft daarentegen nog wel een extra stap ten opzichte van EJS en HBS.

### Pug

Pug is gemakkelijk te gebruiken. Pug schrijf je in html door middel van witregels, maar dan in een .pug bestand. Je hoeft hiervoor enkel 1x de termen aan te roepen zoals: `header` `body` etc. Vervolgens transformeert Pug de code van het Pug bestand naar een html en ziet het er als volgt uit: `<header> </header>` en `<body> </body>`.

Wat betreft templating is het ook gemakkelijk in gebruik. Als je in het pug bestand `h1 = bericht` zet en vervolgens in de .js bestand 

`app.get('/' , function(req, res){` 

> `res.render(`

>>`'sample',`

>>`{bericht: 'Hallo dit is het bericht'}`

>`)`

`})`

Dan wordt er op de plek van `h1` Hallo dit is het bericht toegepast.

**Voor- en nadelen**

Voordelen:

* Het is een zeer uitgebreide templating engine, die een hoop functies biedt.
* PUG heeft een simpele syntax, waardoor het gemakkelijk te leren is.

Nadelen:

* De syntax van PUG kan in het begin wennen zijn, omdat deze nogal anders is dan bijvoorbeeld HTML.
* PUG is niet zo populair als sommige andere templating engines, waardoor het lastiger kan zijn om hulp te vinden als je ergens vastloopt.

### EJS
Ten opzichte van Pug wordt EJS gewoon geschreven in een .ejs-bestand in dit bestand kun je html met ejs code combineren. Om ejs te kunnen schrijven gebruik je de volgende karakters om dat aan te duiden: `<%= %>`. Dit vind ik ten opzichte veel duidelijker dan Pug je hebt hierin duidelijke regels om ejs te kunnen coderen en je blijft in 1 document werken.

Verschillende features van ejs
* Control flow with <% %>
* Escaped output with <%= %> (escape function configurable)
* Unescaped raw output with <%- %>
* Newline-trim mode ('newline slurping') with -%> ending tag
* Whitespace-trim mode (slurp all whitespace) for control flow with <%_ _%>
* Custom delimiters (e.g. [? ?] instead of <% %>)
* Includes
* Client-side support
* Static caching of intermediate JavaScript
* Static caching of templates
* Complies with the [Express](http://expressjs.com/) view system

**Voor- en nadelen**

Voordelen:

* EJS is gemakkelijk te leren, omdat het een syntax heeft die lijkt op die van HTML.
* EJS is erg populair, waardoor er veel documentatie en hulp te vinden is.
* Het is een snelle templating engine, waardoor je webpagina's snel kunnen laden.

Nadelen:

* EJS is minder uitgebreid dan sommige andere templating engines.
* De syntax van EJS kan soms verwarrend zijn, vooral als je nog niet bekend bent met JavaScript.

### (Express) HBS
In vergelijking tot ejs maakt hbs gebruik van dubbele accolades om de hbs code in te schrijven. In plaats van `<%= %>` is het bij hbs `{{ }}` en het bestandstype is .hbs.

Partials die je gebruikt van je directory zijn gebaseerd op de bestandsnaam, bijvoorbeeld filter.html wordt `{{> template}}` die partials kan je vervolgens in een {{#each voorbeeld}} en herhaalt de partial zich totdat each geen gegevens meer ontvangt van de benoemde data. In dit geval is dat nu voorbeeld. 
<img width="782" alt="Scherm­afbeelding 2023-03-14 om 11 46 23" src="https://user-images.githubusercontent.com/112852815/224977237-8086bcca-f5bc-4140-b398-404aa343514d.png">

**Voor- en nadelen**

Voordelen:

* Handlebars heeft een syntax die gemakkelijk te leren is.
* De engine biedt veel flexibiliteit en uitbreidbaarheid, zodat je er veel mee kunt doen.

Nadelen:

* Handlebars heeft minder functies dan sommige andere templating engines.
* De syntax van Handlebars is soms wat beperkend, omdat je niet veel ingewikkelde logica kunt gebruiken in de templates.

## Gekozen templating engine
Ik vind de manier van coderen in Pug onoverzichtelijk, hierdoor kies ik niet voor Pug ondanks dat het makkelijk te schrijven is. EJS vind ik vergelijkbaar met handlebars, maar handlebars ziet er gemakkelijker uit voor mij.

Ik heb zelf gekozen voor Express Handlebars(HBS) allereerst omdat ik deze templating engine het meest overzichtelijk eruit vind zien. Daarnaast werkt de docent die backend geeft ook met handlebars en weet hij hier het meest van af. Omdat ik nog al een grote stap moet maken met Project-Tech qua alle stof en coderen lijkt het mij verstandig om daarom voor handlebars te kiezen zodat ik vragen kan stellen als ik er niet uit kom.

![image](https://user-images.githubusercontent.com/112852815/224978122-a876df97-002a-4275-adb1-2a5755255477.png)
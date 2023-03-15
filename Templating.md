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
* Uitgebreide templating engine (veel functies)
* Simpele syntax (gemakkelijk te leren)

Nadelen:
* Onwennig in gebruik
* Wordt niet veel gebruikt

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

* Gemakkelijk te leren
* Populair en dus veel documentatie
* Snelle templating engine

Nadelen:

* Niet zo uitgebreid
* Syntax kan verwarrend zijn

### (Express) HBS
In vergelijking tot ejs maakt hbs gebruik van dubbele accolades om de hbs code in te schrijven. In plaats van `<%= %>` is het bij hbs `{{ }}` en het bestandstype is .hbs.

Partials die je gebruikt van je directory zijn gebaseerd op de bestandsnaam, bijvoorbeeld filter.html wordt `{{> template}}` die partials kan je vervolgens in een {{#each voorbeeld}} en herhaalt de partial zich totdat each geen gegevens meer ontvangt van de benoemde data. In dit geval is dat nu voorbeeld. 
<img width="782" alt="Scherm­afbeelding 2023-03-14 om 11 46 23" src="https://user-images.githubusercontent.com/112852815/224977237-8086bcca-f5bc-4140-b398-404aa343514d.png">

**Voor- en nadelen**

Voordelen:
* Gemakkelijk te leren
* Flexibel en uitbreidbaar

Nadelen:
* Weinig functies

## Gekozen templating engine
Ik vind de manier van coderen in Pug onoverzichtelijk, hierdoor kies ik niet voor Pug ondanks dat het makkelijk te schrijven is. EJS vind ik vergelijkbaar met handlebars, maar handlebars ziet er gemakkelijker uit voor mij.

Ik heb zelf gekozen voor Express Handlebars(HBS) allereerst omdat ik deze templating engine het meest overzichtelijk eruit vind zien. Daarnaast werkt de docent die backend geeft ook met handlebars en weet hij hier het meest van af. Omdat ik nog al een grote stap moet maken met Project-Tech qua alle stof en coderen lijkt het mij verstandig om daarom voor handlebars te kiezen zodat ik vragen kan stellen als ik er niet uit kom.

![image](https://user-images.githubusercontent.com/112852815/224978122-a876df97-002a-4275-adb1-2a5755255477.png)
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

Ik vind de manier van coderen in Pug onoverzichtelijk, hierdoor kies ik niet voor Pug ondanks dat het makkelijk te schrijven is.


### EJS
Ten opzichte van Pug moet je bij EJS gebruiken maken van verschillende 

### HBS

## Gekozen templating engine
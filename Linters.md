# Linters
Een linter controleert je code inhoudelijk, als er iets inhoudelijk niet klopt geeft hij waarschuwingen. Hierdoor wordt de kans kleiner dat je fouten maakt.

## Linter Visual Studio Code
Visual Studio Code heeft een ingebouwde linter die je code live controleert. Hij geeft aan wanneer er echt iets fout is of waarschuwt dat er nog iets ontbreekt. Hij geeft hierbij aan op welke regel dat is en geeft je daarbij de reden van de fout. Ook maakt de linter de tekst rood zodat het opvalt dat het fout is en waar de fout zit.

<img width="505" alt="Scherm­afbeelding 2023-03-06 om 14 14 47" src="https://user-images.githubusercontent.com/112852815/223120627-c2af8593-6f9e-41f9-8796-de77aab0106b.png">

## ESlint
ESlint is voor het controleren van je Javascript. Je kan hierbij eigen regels aanmaken die ervoor zorgen dat je codes continue gelijk blijft. ESlint is ook 1 van de linters die ik ga gebruiken tijdens mijn project. Ik vind het fijn en gemakkelijk geweest om dit te installeren en mijn regels aan te geven. De linter is actief in Visual Studio Code door middel van de extensie die ik heb geïnstalleerd. De regels die ik hierin heb toegevoegd zijn: 
* een tab als spacing
* backticks als quotes
* afsluiten met ;

## CSSLint
CSSLint is een online linter waarin je je CSS plakt en het vervolgens controleert. Ook zou je deze linter kunnen intrigeren in jou systeem omdat het een commandline interface heeft.

#Formatters
Voor de Formatters gebruik ik de formatters van Visual Studio Code zelf. Zowel bij het opslaan als het plakken heb ik een formatter aanstaan zodat het gestructureerd blijft. Eigenlijk heb ik nog geen formatter nodig nu ik nog alleen werk aangezien ik zelf al best wel een pietje precies ben en het dus al goed structureer. Toch heb ik wel de formatters van Visual Studio Code aanstaan ook voor het verbeteren van mijn code met de linter ESlint. Als ik in een groep zou werken zou ik hiervoor altijd gebruik maken van Formatters aangezien iedereen dan hetzelfde te werk gaat. Zo hou je de code gestructureerd en consistent.

How did you configure the linters and what rules are you using?
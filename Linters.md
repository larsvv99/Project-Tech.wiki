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

De fouten worden door ESlint als je deze extensie toevoegt aan je Visual Studio Code hetzelfde weergegeven als de linter van Visual Studio Code zelf.

<img width="520" alt="Scherm­afbeelding 2023-03-14 om 11 38 13" src="https://user-images.githubusercontent.com/112852815/224976182-ce14ec1f-080b-4428-bbfc-3567b4913989.png">


Aangezien de foutmeldingen een beetje weggestopt zijn en dus ruimte in beslag neem om deze open te klappen, maak ik gebruik van Error lens een andere extensie in VSC die ervoor zorgt dat de foutmeldingen op dezelfde regel van de fout worden weergegeven. Over het algemeen heel handig aangezien je gelijk ziet waar je fout zit. Het kan een beetje storend worden wanneer er veel foutmeldingen zijn, maar goed de fouten moeten alsnog worden opgelost.
<img width="635" alt="Scherm­afbeelding 2023-03-14 om 11 37 42" src="https://user-images.githubusercontent.com/112852815/224975500-0d36f655-c8bb-4578-b426-92942ad25fda.png">

## CSSLint
CSSLint is een online linter waarin je je CSS plakt en het vervolgens controleert. Ook zou je deze linter kunnen intrigeren in jou systeem omdat het een commandline interface heeft.

#Formatters
Voor de Formatters gebruik ik de formatters van Visual Studio Code zelf. Zowel bij het opslaan als het plakken heb ik een formatter aanstaan zodat het gestructureerd blijft. Eigenlijk heb ik nog geen formatter nodig nu ik nog alleen werk aangezien ik zelf al best wel een pietje precies ben en het dus al goed structureer. Toch heb ik wel de formatters van Visual Studio Code aanstaan ook voor het verbeteren van mijn code met de linter ESlint. Als ik in een groep zou werken zou ik hiervoor altijd gebruik maken van Formatters aangezien iedereen dan hetzelfde te werk gaat. Zo hou je de code gestructureerd en consistent.


## Deployment server

Voor het draaien van een server op mijn localhost gebruik ik node.js en nodemon.

### Node.js
Node.js maakt het mogelijk om netwerk applicaties te bouwen en designen. Wanneer ik in mijn root zit en in de terminal `node server.js` type voert hij dit document uit en start hij dus een verbinding op de port 4000. De routes kan ik ook in dit bestand bepalen. Als ik naar een van deze routes ga, krijg ik dus een pagina te zien omdat deze server nu dus draait. Een nadeel aan node.js is dat wanneer je iets wijzigt in de bestanden dat niet opnieuw wordt opgehaald door node.js. Je moet de server dan weer uitzetten en opnieuw draaien om je wijzigingen te zien. Daar komt Nodemon in beeld.

### Nodemon
Nodemon is een tool die wordt gebruikt bij de ontwikkeling van Node.js-toepassingen. Het is een hulpprogramma voor het automatisch opnieuw opstarten van Node.js wanneer er wijzigingen zijn in de code.
# Templating
**Wat is template engine**

Met template engine kun je static files gebruiken in je applicaties. 

Ik heb een paar template engine onderzocht om te kijken welke makkelijker en efficiënt te gebruiken. Voor 
de template engine heb ik , pug, ejs en handlebars op mijn lijst gezet om straks te gaan onderzoeken 

**Gekozen template engine ejs**
* Na mijn onderzoek heb ik uiteindelijk kunnen kiezen voor ejs. Ik heb voor ejs gekozen om meerdere redenen. 
* Met ejs kun je minimaal code in html schrijven 
* Ejs wordt door de docent gebruikt in de les. Het wordt dus makkelijk om daarmee te werken en te begrijpen.
* Ik heb documentaties in ejs op github gekeken en ik zag er amper verschil tussen een html bestandje.


**Installaties**

* Om `Ejs` te downloaden heb ik eerst` express` geinstalleerd.
* Om express te installeren heb ik de commando `npm install express` gebruikt.
* ik heb daarna een server.js mapje aangemaakt via de vscode terminal met de command `touch `
* In het bestandje heb ik de code 
`var express = require('express');`
`var app = express();`

**Ejs installatie**

Met de command ``npm install` ejs `heb ik de ejs template engine ge installeerd die kwam automatisch in de `packagejson`  te staan. 
Daarna heb ik ejs bestandjes gemaakt . De bestandjes heb ik in een mapje gezet genoemd views. In de views mapje zitten alle ejs files die ik aangemaakt heb . In een apart folder (includes) zit de head, header en footer ejs files. Ik heb deze files aangemaakt zodat ik niet meer hoef de code in elke pagina te herhalen. Met een regel code  `<%- include('include/header.ejs') -%>` kan ik de head aan de pagina koppelen 



# Matching app - Hubby Buddy 
Hubby buddy is een matching applicatie die mensen met hetzelfde interesses of hobbies matchen aan de hand van de gekozen hobbie van de gebruiker. De gebruiker kan dus met de matches chatten, volgen en ook liken. 

##Feature 
Voor mijn feature ga ik de filter functie uitwerken. Op basis van de gekozen interesse , krijg de gebruiker een lijst van profielen met hetzelfde hobbies 

## Packages geinstallerd

Voor mijn applicatie heb ik de volgende packages geinstalleeerd":
* Express 
* Nodemon 
* Mongodb
* Ejs 
* dotenv

## Installatie 

**Git**

Zorg ervoor dat je git op je device gesinstalleerd is. Dat kun je doen door 

`$ sudo apt-get update`
`$ sudo apt-get install git`

##Clonen
Om de applicatie lokaal te laten draaien moet het project eerst worden gecloned aan je device . Om deit te laten doen 
moet je de volgende regel code in je terminal runnen.
$ git clone https://github.com/Whtneyas/blok-tech.git .

Database -MongodB 
MongoDb is een database waarin gegevens worden opgeslagen die lijken op een json objecten 
Maak eerst een account voor mongob 
Een link naar mongoDb https://account.mongodb.com/account/register
In de mongoDb kun je een nieuwe database aanmaken 
<img width="938" alt="image" src="https://user-images.githubusercontent.com/90154152/158024630-c9f7cfa0-a8f7-4dcf-ba70-d8243d111ef8.png">
ik heb al een database gemaakt. Als je geen data base hebt, dan krijg je optie om een database aan te maken door de "Add my data" knop te klikken.
<img width="611" alt="image" src="https://user-images.githubusercontent.com/90154152/158024706-4a0c5b2b-6e5e-4204-8b6c-a2216e078766.png">
Je krijgt een popup formulier daarin kun je je database en collectie naam invullen . Je datatbase naam is je de naam van je applicaties en je collectie naam is het bestandje 
die je straks in je database gaat uploaden.
Vervolgens heb ik de mongodb compass gedownload die helpt je om je database goed to analyseren. Op de website van mongodb kun je deze downloaden.
Je mongodb compass gaat zo eruit zien als je database aanmaakt.Je ziet je database en onderaan je collectie. 

<img width="964" alt="image" src="https://user-images.githubusercontent.com/90154152/158025009-155089ec-01f3-4d50-805f-b4de9b4e3208.png">




















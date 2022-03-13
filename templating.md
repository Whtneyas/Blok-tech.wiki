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



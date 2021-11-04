**Inhoudsopgave**


# Dag 1 
25-10-21

Vandaag was de introductie van het vak Functional Programming. Er werd uitgelegd wat er van ons wordt verwacht tijdens deze seminar. Tijdens de les werd er verteld dat we ons bezig gaan houden met een dataset. Deze dataset is door mij en mijn medestudenten ingevuld door middel van een enquete. Ik ben bezig geweest met het opzetten van m'n repository op Github en ook VScode geüpdate.  


Nadat de dataset was gedeeld was de opdracht om hem op te schonen. Ik had dit dus letterlijk gedaan in de JSON file, wat natuurlijk niet de bedoeling was. 


# Dag 2 
26-10-21

Vandaag werd een presentatie gegeven met een recap over blok tech. Hierin werd verteld er snel uitgelegd wat je met node kan doen. Veel developers kennen JavaScript, het is snel en is gebouwd op event-based(hover, click, etc) en non-blocking. Er werd uitleg gegeven over NPM. NPM is een package manager voor JavaScript. Het is de default package manager voor node.js. het bestaat uit een command line client en een online database van packages genaamd the npm registry. 

Vandaag heb ik onderzoek gedaan naar functional programming. Ook heb ik de dataset ingeladen en door middel van een console log alle data in de terminal uit laten lezen. 

```
const DATASET = require('./tech-track-dataset.json')
console.log(DATASET)
```

# Dag 3 
27-10-21

Vandaag ging de presentatie over de wiki tab op GitHub, documentatie is namelijk onderdeel van de rubric/beoordeling. Na de presentatie heb ik dit opgezet. Voor de rest van de dag heb ik een aantal artikelen gelezen over fetch en hoe je dit kan toepassen met een API. 
Het is mij niet gelukt om fetch te kunnen gebruiken met een lokaal json bestand. Ik had het toen een iemand in m'n support gropje gevraagd en werd mij verteld om een lokale server te laten draaien en om het zo te proberen. 


# Dag 4 
28-10-21

Vandaag was ik zelfstandig bezig in een ruimte op WBH. Ik heb geprobeerd om antwoorden uit de dataset te halen van een specifieke vraag.   
In eerste instantie werkte dit bij mij niet, als ik de function aanroepte in de console, kreeg ik undefined terug. M'n fout lag in de code van de console.log hoe ik dat had aangeroepen.

```
function getSpecificAnswer(key, value){
    return DATASET[key][value]
}
console.log(getSpecificAnswer2())
// undefined
```

Dit komt doordat ik twee parameters mee geef in de function, maar niet als ik het probeer aan te roepen.

```
function getSpecificAnswer(key, value){
    return DATASET[key][value]
}
console.log(getSpecificAnswer2(0,'Op welke verdieping van het TTH studeer je het liefst?'))
//Antwoord: 2
```
0 staat voor het eerste object en de key van de function, en de value dat ik eruit wil halen van de vraag 'Op welke verdieping van het TTH studeer je het liefst?'.  



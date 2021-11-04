**Inhoudsopgave**

* [Functional Programming](https://github.com/AllyssaA/Functional-Programming/wiki/Research#functional-programming)
  * [Pure functions](https://github.com/AllyssaA/Functional-Programming/wiki/Research#pure-functions)
  * [Immutability](https://github.com/AllyssaA/Functional-Programming/wiki/Research#immutability)
  * [First class functions](https://github.com/AllyssaA/Functional-Programming/wiki/Research#first-class-functions)
  * [Higher order functions](https://github.com/AllyssaA/Functional-Programming/wiki/Research#higher-order-functions)
  * [Function composition](https://github.com/AllyssaA/Functional-Programming/wiki/Research#function-composition)
* [Clean data](https://github.com/AllyssaA/Functional-Programming/wiki/Research#clean-data)
* [Bronnen](https://github.com/AllyssaA/Functional-Programming/wiki/Research#bronnen)


# Functional programming

Functional programming is een paradigma/style waarbij je grotendeels code schrijft en gebruik maakt van functions. 

## Pure functions
Pure functions werken onhafhankelijk van de status buiten de function, ze mogen dus niet afhankelijk zijn van de globale status of variabelen buiten zichzelf.


Voorbeeld impure function:

```JS
let number = 2;

function squareNumber() {
  number = number * number; // impure action: manipulating variable outside function
  console.log(number); // impure action: console log-ing values
  return number;
}

squareNumber();

```
In het voorbeeld hierboven staat de `number` variable buiten de function deze wordt dan weer gebruikt in de function. Dit is in strijd met het principe van Functional Programming. Als je afhankelijk bent van global variabelen dan zal de code onvoorspelbaar en moeilijk te traceren zijn. Het wordt dan moeilijker om erachter te komen waar bugs plaatsvinden en waarom bepaalde waarden veranderen. 

Voorbeeld pure function:
```JS
function squareNumber(number) {
  return number * number;
}

squareNumber(2);
```

## Immutability
Immutability leidt tot voorspelbaarheid, je kent de waarden van de gegevens en ze veranderen niet. Veel array methods in JavaScript wijzigen de array rechtstreeks. Het maakt de code eenvoudig, testbaar en in staat om te draairen op distributed en multi-threaded systemen.

```JS
// We are mutating myArr directly
const myArr = [1, 2, 3];
myArr.pop();
// [1, 2]
```


```JS
// We are copying the array without the last element and storing it to a variable
let myArr = [1, 2, 3];
let myNewArr = myArr.slice(0, 2);
// [1, 2]
console.log(myArr)
```
## First-class functions
Bij functional programming zijn functions first-class, dat betekent dat ze kunnen worden gebruikt zoals elke andere value. Hiermee kan je van arrays functions maken, ze als argumenten doorgeven aan andere functions and ze opslaan in variables.

```JS
let myFunctionArr = [() => 1 + 2, () => console.log("hi"), x => 3 * x];
myFunctionArr[2](2); // 6

const myFunction = anotherFunction => anotherFunction(20);
const secondFunction = x => x * 10;
myFunction(secondFunction); // 200
```

## Higher order functions
Higher order functions zijn functions 1 van de 2 dingen doen, ze nemen een function als een of meer van zijn parameters of ze returnen een function. Er zijn veel van de eerste type functions van higher order functions ingebouwd in JavaScript, zoals map, reduce en filter die kunnen worden gebruikt om met arrays te communiceren.

`filter` wordt gebruikt om een nieuwe array van een oude te returnen die alleen waarden bevat die passen bij een condition die wordt aangeboden.

```JS
const myArr = [1, 2, 3, 4, 5];

const evens = myArr.filter(x => x % 2 === 0); // [2, 4]

```

`map` wordt gebruikt om items in een array te doorlopen waarbij elk item wordt gewijzigd volgens de verstrekte logica. 

```JS
const myArr = [1, 2, 3, 4, 5];

const doubled = myArr.map(i => i * 2); // [2, 4, 6, 8, 10]
```

Het tweede type van higher order functions, functions die andere functions returnen wordt ook vaak gebruikt.

```JS
const createGreeting = greeting => person => `${greeting} ${person}`

const sayHi = createGreeting("Hi")
console.log(sayHi("Allyssa")) // "Hi Allyssa"

const sayHello = createGreeting("Hello")
console.log(sayHello("Allyssa")) // "Hello Allyssa"
```

## Function composition
Function composition is wanneer er meerdere eenvoudige functies gecombineerd wordt om complexe functions te creëren. Je zou dus een `averageArray` kunnen hebben combinerent met een `average` function met een `sum` function die de waarden van de array samenvat. 

```JS
const sum = arr => arr.reduce((i, runningSum) => i + runningSum);
const average = (sum, count) => sum / count;
const averageArr = arr => average(sum(arr), arr.length);
```


# Clean Data

Met een JavaScript-object kunnen uitvoerbare functies aan eigenschappen worden gekoppeld. Met JSON kunt u alleen een basisset typen en JSON-objecten gebruiken die string, number, array, boolean en null zijn. Hierdoor kunnen gebruikers die niet goed genoeg zijn, geen uitvoerbare functies rechtstreeks injecteren via de gegevens die via een op JSON gebaseerde API over de server gaan.



```JS
function removeCapitals(string) {
    // === (Triple equals) is a strict equality comparison operator in JavaScript,
    if(typeof string === 'string') {
        return string.toLowerCase()
    }
    else {
        return string;
    }
}
```


# Bronnen

_Spittel, A. (2019, October 29). What Is Functional Programming? - SitePoint. Sitepoint. https://www.sitepoint.com/what-is-functional-programming/_

_Biton, L. (2021, February 28). Don’t Trust Your Users – Data Cleaning in Node.js. SecureCoding. https://www.securecoding.com/blog/data-cleaning/_
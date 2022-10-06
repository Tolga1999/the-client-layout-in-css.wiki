## Analyseren
We hebben de opdracht gekregen om Grid te leren voor layouts + de 9 basic lay-outs en 9 advanced lay-outs te maken in html. Voordat ik ben begonnen met de opdracht heb ik eerst deze guide voor Grid bestudeerd: [Complete guide to grid](https://css-tricks.com/snippets/css/complete-guide-grid/), nadat ik klaar was met bestuderen ben ik begonnen met onwerpen in de ontwerpfase.

De 9 basic lay-outs worden op de volgende manieren opgelost:
1. 2 columns en 3 rows
2. 1 columns en 4 rows
3. 2 columns en 3 rows
4. 2 columns en 2 rows
5. 2 columns en 3 rows
6. 3 columns en 2 rows
7. 2 columns en 3 rows
8. 3 columns en 2 rows
9. 2 columns en 3 rows

De volgende advanced lay-outs worden op de volgende manieren opgelost:
1. 3 columns en 4 rows
2. 1 columns en 5 rows

Tot slot ben ik begonnen bij basic layout 1 om een makkelijke start te hebben. Ik heb de repository van [the-client-layout-in-css](https://github.com/fdnd-task/the-client-layout-in-css) geforked en heb alle stappen van de development lifecycle doornomen. 

## Ontwerpen
In de ontwerpfase heb ik 9 schetsen gemaakt van de 9 basic layout opdrachten die wij hebben gekregen, dit was handig om overzicht te krijgen van de mogelijke oplossingen. Hieronder de 9 schetsen:

- De posities van de elementen zijn benoemd in mijn breakdown schets
- De groene lijnen zijn de borders van de columns en rows

<img src="https://user-images.githubusercontent.com/112855878/194038688-8915c0dc-bd29-441a-b3f8-0ebafa7ee96e.jpg" width="24.75%">
<img src="https://user-images.githubusercontent.com/112855878/194038700-aa99211d-b656-43c0-8893-8b591bf4fb42.jpg" width="28%">
<img src="https://user-images.githubusercontent.com/112855878/194348956-561fa204-8b24-45d0-88ed-a20703c7f891.jpg" width="24.75%">
<img src="https://user-images.githubusercontent.com/112855878/194348975-4820b94d-fc6a-43d3-b199-3a6b2b37bd05.jpg" width="24.75%">

Basic Lay-out 1: 

_De layout van "Basic Lay-out 1" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'header header'
  'nav main'
  'footer footer';
}
```
_2 columns en 3 rows met de volgende waardes_
```
grid-template-columns: 1fr 2fr;
grid-template-rows: 0.5fr 2fr 0.25fr;
```
Basic Lay-out 2: 

_De layout van "Basic Lay-out 2" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'header'
  'nav'
  'main'
  'footer';
}
```
_1 columns en 4 rows met de volgende waardes_
```
grid-template-columns: 1fr;
grid-template-rows: 0.5fr 0.2fr 1.5fr 0.25fr;
```
Basic Lay-out 3: 

_De layout van "Basic Lay-out 3" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'main main'
  'footer footer'
  'header nav';
}
```
_2 columns en 3 rows met de volgende waardes_
```
grid-template-columns: 1fr 1fr;
grid-template-rows: 1.5fr 0.5fr 0.55fr;
```
Basic Lay-out 4: 

_De layout van "Basic Lay-out 4" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'main header'
  'footer nav'
}
```
_2 columns en 2 rows met de volgende waardes_
```
grid-template-columns: 3fr 1fr;
grid-template-rows: 1fr 1fr;
```
Basic Lay-out 5: 

_De layout van "Basic Lay-out 5" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'header header'
  'main nav'
  'main footer';
}
```
_2 columns en 3 rows met de volgende waardes_
```
grid-template-columns: 1fr 1fr;
grid-template-rows: 0.25fr 1fr 0.1fr;
```
Basic Lay-out 6: 

_De layout van "Basic Lay-out 6" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'header header footer'
  'nav main footer'
}
```
_3 columns en 2 rows met de volgende waardes_
```
grid-template-columns: 0.75fr 2fr 1fr;
grid-template-rows: 0.25fr 1fr;
```
Basic Lay-out 7: 

_De layout van "Basic Lay-out 7" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'nav header'
  'nav main'
  'nav footer';
}
```
_2 columns en 3 rows met de volgende waardes_
```
grid-template-columns: 0.3fr 0.7fr;
grid-template-rows: 1fr 3fr 0.5fr;
```
Basic Lay-out 8: 

_De layout van "Basic Lay-out 8" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'header header header'
  'nav main footer';
}
```
_3 columns en 2 rows met de volgende waardes_
```
grid-template-columns: 1fr 1fr 1fr;
grid-template-rows: 0.35fr 1fr;
```
Basic Lay-out 9: 

_De layout van "Basic Lay-out 9" van boven naar beneden_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'header nav'
  'main main'
  'footer footer';
}
```
_2 columns en 3 rows met de volgende waardes_
```
grid-template-columns: 0.5fr 1fr;
grid-template-rows: 0.55fr 1.9fr 0.55fr;
```
Advanced Lay-out 1: 

_De layout van "Advanced Lay-out 1" van boven naar beneden, de '.' wilt zeggen dat het leeg moet blijven_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  '. header header'
  'nav nav .'
  '. main main'
  '. footer footer';
}
```
_3 columns en 4 rows met de volgende waardes_
```
grid-template-columns: 1fr 3fr 2fr;
grid-template-rows: 1fr 1fr 1fr 1fr;
```
Advanced Lay-out 2: 

_De layout van "Advanced Lay-out 2" van boven naar beneden, de '.' wilt zeggen dat het leeg moet blijven_
```
grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  '.'
  'header'
  'nav'
  'main'
  'footer';
}
```
_1 columns en 5 rows met de volgende waardes_
```
grid-template-columns: 1fr;
grid-template-rows: 1fr 1fr 1fr 1fr 1fr;
```
_`<nav>` is stacked bovenop `<header>` met z-index, verder wordt er `transform: rotate(30deg)` en `transform: rotate(330deg)` gebruikt voor de rotation_
```
nav{
  grid-area: header;
  z-index: 1;
  transform: rotate(30deg);
}
```
```
header{
  grid-area: header;
  transform: rotate(330deg);
}
```

## Bouwen
Ik heb gebruikt gemaakt van grid met de volgende CSS properties:

- Met `grid-template-areas` zijn alle elementen binnen het grid gedefinieerd
- Met `grid-template-area` zijn de html document elementen op het grid toegepast
- Met `grid-template-columns` zijn de waardes van de kolommen aangepast (hoogte)
- Met `grid-template-rows` zijn de waardes van de rows aangepast (breedte)

_Hieronder een voorbeeld van basic layout 1:_
```css
body{
  gap: 0.25em;
  display: grid;
  grid-template-columns: 1fr 2fr;
  grid-template-rows: 0.5fr 2fr 0.25fr;
  grid-template-areas: 
  /* naar rechts = column, naar beneden = row */
  'header header'
  'nav main'
  'footer footer'
}
```
_De namen van de html documenten op het grid zijn in deze opdracht niet veranderd en is overal hetzelfde_
```css
header{
  grid-area: header;
}

nav{
  grid-area: nav;
}

main{
  grid-area: main;
}

footer{
  grid-area: footer;
}
```

## Integreren
Als eerste heb ik een commit en push gedaan naar Github zodat ik mijn voortgang binnen het project altijd online terug kan vinden, dit is gedaan voor elke lay-out. Ik heb de eerste 9 basic lay-outs met `grid-template-area` gemaakt. In het begin was het een beetje zoeken hoe `grid-template-area` eigenlijk werkt, na lay-out 1 ging het wel wat makkelijker, ik vind de advanced lay-outs nog steeds wel lastig (niet verder gekomen dan lay-out 2). 

Linkje naar mijn lay-outs:

[lay-outs](https://tolga1999.github.io/the-client-layout-in-css/src/)

## Testen
Voor de testfase heb ik de repository geopend via de directe link en heb een check gedaan of alles werkt (het werkt!). Verder heb ik mijn implementatie vergeleken met mijn klasgenoten Rosa en Badr. Bij het testen viel me op dat je de opdrachten op verschillende manieren kan oplossen (meer/minder columns en meer/minder rows).
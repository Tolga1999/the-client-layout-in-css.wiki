## Analyseren
We hebben de opdracht gekregen om Grid te leren voor layouts + de 9 basic layouts te maken in html. Voordat ik ben begonnen met de opdracht heb ik eerst deze guide voor Grid bestudeerd: [Complete guide to grid](https://css-tricks.com/snippets/css/complete-guide-grid/), nadat ik klaar was met bestuderen ben ik begonnen met onwerpen in de ontwerpfase.

De 9 layouts worden op de volgende manieren opgelost:
1. 2 columns en 3 rows
2. 1 columns en 4 rows
3. 2 columns en 3 rows
4. 2 columns en 2 rows
5. 2 columns en 3 rows
6. 3 columns en 2 rows
7. 2 columns en 3 rows
8. 3 columns en 2 rows
9. 2 columns en 3 rows

Tot slot ben ik begonnen bij basic layout 1 om een makkelijke start te hebben. Ik heb de repository van [the-client-layout-in-css](https://github.com/rosahoffer/the-client-layout-in-css) geforked en heb alle stappen van de development lifecycle doornomen. 

## Ontwerpen
In de ontwerpfase heb ik 9 schetsen gemaakt van de 9 basic layout opdrachten die wij hebben gekregen, dit was handig om overzicht te krijgen van de mogelijke oplossingen. Hieronder de 9 schetsen:

- De posities van de elementen zijn benoemd in mijn breakdown schets
- De groene lijnen zijn de borders van de columns en rows

<img src="https://user-images.githubusercontent.com/112855878/194038688-8915c0dc-bd29-441a-b3f8-0ebafa7ee96e.jpg" width="24.75%">
<img src="https://user-images.githubusercontent.com/112855878/194038700-aa99211d-b656-43c0-8893-8b591bf4fb42.jpg" width="28%">

## Bouwen
Ik heb gebruikt gemaakt van grid met de volgende CSS properties:

```
       body{
        gap: 0.25em;
        display: grid;
        grid-template-columns: 0.5fr 1fr;
        grid-template-rows: 0.55fr 1.9fr 0.55fr;
        grid-template-areas: 
        /* naar rechts = column, naar beneden = row */
        'header nav'
        'main main'
        'footer footer'
      }
```

```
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

## Testen
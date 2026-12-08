20261282112

Status: complete
Tags: [[LIMEC01.09 CSS]]



# CSS Grid
CSS Grid è un sistema di layout progettato per organizzare elementi in righe e colonne.
A differenza di Flexbox, che lavora principalmente lungo una singola direzione (orizzontale o verticale), Grid permette di gestire contemporaneamente righe e colonne, risultando particolarmente adatto per dashboard, gallerie e layout complessi.

## Container Grid

Per utilizzare CSS Grid è necessario trasformare un elemento in un contenitore grid.
```css

.container {
    display: grid;
}

```

```html

<div class="container">
    <div>Elemento 1</div>
    <div>Elemento 2</div>
    <div>Elemento 3</div>
</div>

```

L'elemento che possiede `display: grid` viene chiamato **grid container**, mentre gli elementi al suo interno vengono chiamati **grid item**.

## Colonne e righe
Una griglia viene definita specificando il numero e la dimensione delle colonne e delle righe.

### Definizione delle colonne
```css

.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}

```

Risultato:
```text

+------+ +------+ +------+
|      | |      | |      |
| Col1 | | Col2 | | Col3 |
|      | |      | |      |
+------+ +------+ +------+

```

### Utilizzo di frazioni

L'unità `fr` (fraction) permette di distribuire automaticamente lo spazio disponibile.

```css

.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}

```

Le tre colonne avranno la stessa larghezza.

### Colonne con dimensioni differenti
```css

.container {

    display: grid;
    grid-template-columns: 2fr 1fr;

}

```

La prima colonna occuperà una porzione doppia rispetto alla seconda.

```text

+------------------+----------+
|                  |          |
|                  |          |
+------------------+----------+

```

### Definizione delle righe

```css

.container {
    display: grid;
    grid-template-rows: 100px 100px;
}

```

In questo caso la griglia avrà due righe alte 100 pixel.

## Template
Le proprietà `grid-template-columns` e `grid-template-rows` permettono di definire la struttura della griglia.

### Esempio

```css

.container {

    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
    grid-template-rows: 100px 200px;

}

```

Risultato:

```text

+-----+-----------+-----+
|     |           |     |
+-----+-----------+-----+
|     |           |     |
|     |           |     |
+-----+-----------+-----+

```

Grid genera automaticamente le celle in cui verranno collocati gli elementi.

## Gap

La proprietà `gap` permette di creare spazi tra le celle della griglia.
```css

.container {

    display: grid;

    grid-template-columns: 1fr 1fr 1fr;

    gap: 20px;

}

```


È possibile specificare separatamente lo spazio tra righe e colonne.
```css

gap: 10px 20px;

```

dove:
```text

10px = spazio tra le righe

20px = spazio tra le colonne

```

Oggi `gap` è la soluzione preferita per gestire le spaziature nei layout Grid e Flexbox.

## Layout complessi

Uno dei principali vantaggi di Grid è la possibilità di realizzare layout articolati con poche righe di codice.

### Layout a due colonne
```css

.container {

    display: grid;
    grid-template-columns: 250px 1fr;

}

```

```text

+--------+------------------+
| Sidebar|                  |
|        |     Contenuto    |
|        |                  |
+--------+------------------+

```

### Layout a tre colonne

```css

.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;

}

```

```text

+------+------+------+
| Col1 | Col2 | Col3 |
+------+------+------+

```

### Dashboard

```css

.container {

    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;

}

```

La funzione `repeat()` permette di evitare ripetizioni inutili.
```css

grid-template-columns: repeat(3, 1fr);

```

equivale a:
```css

grid-template-columns: 1fr 1fr 1fr;

```

## Flexbox o Grid?
Entrambi gli strumenti sono molto utilizzati nello sviluppo moderno.

### Flexbox

Ideale per:
- Navbar
- Menu
- Toolbar
- Allineamenti
- Componenti in una singola direzione

### Grid

Ideale per:
- Dashboard
- Gallerie
- Layout di pagina
- Griglie di contenuti
- Strutture con righe e colonne

Una regola pratica è:
> Flexbox per una dimensione, Grid per due dimensioni.

## Proprietà principali da ricordare

| Proprietà               | Funzione                       |
| ----------------------- | ------------------------------ |
| `display: grid`         | Attiva CSS Grid                |
| `grid-template-columns` | Definisce le colonne           |
| `grid-template-rows`    | Definisce le righe             |
| `gap`                   | Definisce la spaziatura        |
| `repeat()`              | Evita la ripetizione di valori |

---
### Da ricordare





---
# References
[MDN Grid](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Grids)
[Grid playground](https://grid.layoutit.com/)

20261222212

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Il Box Model

Ogni elemento HTML può essere rappresentato come una scatola (box).
Quando il browser visualizza una pagina, ogni elemento occupa uno spazio composto da più aree concentriche. Comprendere il Box Model è fondamentale per controllare dimensioni, spaziature e disposizione degli elementi nella pagina.

## Struttura del Box Model
Un elemento HTML è composto da quattro parti principali:
```text

+---------------------------+
|          Margin           |
|  +---------------------+  |
|  |       Border        |  |
|  |  +---------------+  |  |
|  |  |    Padding    |  |  |
|  |  | +-----------+ |  |  |
|  |  | | Contenuto | |  |  |
|  |  | +-----------+ |  |  |
|  |  +---------------+  |  |
|  +---------------------+  |
+---------------------------+

```

Partendo dall'interno:

1. Contenuto (Content)
2. Padding
3. Border
4. Margin

## Contenuto

Il contenuto rappresenta la parte interna dell'elemento. Può contenere:

- Testo
- Immagini
- Tabelle
- Altri elementi HTML

Le proprietà `width` e `height` vengono normalmente applicate all'area del contenuto.
```css

div {
    width: 300px;
    height: 150px;
}

```

```html

<div>
    Contenuto del box
</div>

```

## Border

Il border rappresenta il bordo che circonda il contenuto e il padding.
```css

div {

    border: 2px solid black;

}

```

È possibile specificare:
- Spessore
- Stile
- Colore

Esempio:
```css

div {

    border: 3px dashed red;

}

```

Alcuni stili comuni:
- `solid`
- `dashed`
- `dotted`
- `double`

## Padding

Il padding definisce lo spazio tra il contenuto e il bordo.
```css

div {

    padding: 20px;

}

```

Maggiore è il padding, maggiore sarà lo spazio interno all'elemento.
Esempio:
```css

div {

    border: 1px solid black;

    padding: 20px;

}

```

```text

+-------------------+
|                   |
|   Contenuto       |
|                   |
+-------------------+

```

Il padding aumenta la distanza tra il contenuto e il bordo.

### Padding per singolo lato
```css

padding-top: 10px;

padding-right: 20px;

padding-bottom: 10px;

padding-left: 20px;

```

Versione abbreviata:
```css

padding: 10px 20px;

```

## Margin

Il margin definisce lo spazio esterno all'elemento.
Serve per separare un elemento dagli altri elementi presenti nella pagina.

```css

div {

    margin: 20px;

}

```

Esempio:
```css

.card {

    margin-bottom: 30px;

}

```

In questo caso verrà aggiunto uno spazio di 30 pixel sotto l'elemento.

### Margin per singolo lato
```css

margin-top: 10px;

margin-right: 20px;

margin-bottom: 10px;

margin-left: 20px;

```

Versione abbreviata:
```css

margin: 10px 20px;

```

## Differenza tra Padding e Margin
Una delle confusioni più comuni per chi inizia riguarda la differenza tra padding e margin.

### Padding
Aggiunge spazio all'interno dell'elemento.

```css

padding: 20px;

```

```text

Bordo

│
├── Spazio interno
│   └── Contenuto

```

### Margin

Aggiunge spazio all'esterno dell'elemento.
```css

margin: 20px;

```

```text

Elemento
│
└── Spazio verso gli altri elementi

```

Una regola pratica:

- **Padding = spazio interno**
- **Margin = spazio esterno**

## Esempio completo
```html

<div class="card">

    <h2>Prodotto</h2>

    <p>Descrizione del prodotto</p>

</div>

```

```css

.card {

    width: 300px;

    padding: 20px;

    border: 1px solid gray;

    margin: 20px;

}

```

L'elemento avrà:

- una larghezza di 300 pixel;
- uno spazio interno di 20 pixel;
- un bordo di 1 pixel;
- uno spazio esterno di 20 pixel rispetto agli altri elementi.


---
### Da ricordare






---
# References
[Box model 2](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)
[Box model 1](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Box_model)
20261222312

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Tipografia in CSS

La tipografia comprende tutte le proprietà che controllano l'aspetto del testo all'interno di una pagina web.
Una corretta gestione della tipografia migliora la leggibilità dei contenuti e contribuisce all'esperienza dell'utente.

## Famiglia di caratteri
La proprietà `font-family` permette di specificare il tipo di carattere da utilizzare.
```css

p {
    font-family: Arial, sans-serif;
}

```

È buona pratica fornire più font come alternativa nel caso in cui il primo non sia disponibile sul dispositivo dell'utente.

### Esempio
```css

body {
    font-family: Arial, Helvetica, sans-serif;
}

```

Alcune famiglie generiche molto utilizzate:
- `serif`
- `sans-serif`
- `monospace`
- `cursive`
- `fantasy`

## Dimensione del testo

La proprietà `font-size` controlla la dimensione del testo.
```css

p {
    font-size: 16px;
}

```

Esempio:
```css

h1 {
    font-size: 36px;
}

h2 {
    font-size: 24px;
}

p {
    font-size: 16px;
}

```

## Peso del carattere
La proprietà `font-weight` controlla lo spessore del testo.
```css

p {
    font-weight: bold;
}

```

Valori comuni:
```css

font-weight: normal;
font-weight: bold;

```

Oppure:
```css

font-weight: 100;
font-weight: 300;
font-weight: 400;
font-weight: 700;
font-weight: 900;

```

Maggiore è il valore, maggiore sarà lo spessore del carattere.

## Stile del testo
La proprietà `font-style` viene utilizzata principalmente per visualizzare il testo in corsivo.
```css

p {
    font-style: italic;
}

```

Valori comuni:
```css

font-style: normal;
font-style: italic;

```

## Allineamento del testo
La proprietà `text-align` controlla l'allineamento orizzontale del testo.

### Testo a sinistra
```css

p {
    text-align: left;
}

```

### Testo centrato
```css

p {
    text-align: center;
}

```

### Testo a destra

```css

p {

    text-align: right;

}

```

### Testo giustificato
```css

p {
    text-align: justify;
}

```

## Decorazione del testo

La proprietà `text-decoration` permette di modificare l'aspetto del testo.
### Testo sottolineato
```css

text-decoration: underline;

```

### Testo barrato
```css

text-decoration: line-through;

```

### Nessuna decorazione
```css

text-decoration: none;

```

Quest'ultimo valore viene spesso utilizzato per rimuovere la sottolineatura dai collegamenti.
```css

a {
    text-decoration: none;
}

```

## Altezza della riga
La proprietà `line-height` controlla lo spazio verticale tra le righe di testo.
```css

p {
    line-height: 1.5;
}

```

Un valore appropriato migliora notevolmente la leggibilità dei paragrafi.

### Confronto
```css

line-height: 1;

```
Testo molto compatto.

```css

line-height: 1.5;

```
Testo più leggibile.

## Trasformazione del testo
La proprietà `text-transform` modifica automaticamente il modo in cui vengono visualizzati i caratteri.

### Maiuscolo
```css

text-transform: uppercase;

```

### Minuscolo
```css

text-transform: lowercase;

```

### Iniziali maiuscole
```css

text-transform: capitalize;

```

Esempio:
```css

h1 {
    text-transform: uppercase;
}

```

## Proprietà shorthand

È possibile definire più proprietà tipografiche tramite una singola dichiarazione.
```css

p {

    font: italic bold 16px Arial, sans-serif;

}

```
Tuttavia, nei progetti reali spesso si preferisce dichiarare le proprietà separatamente per migliorarne la leggibilità.

## Esempio completo

```html

<h1>Titolo della pagina</h1>
<p>
    Questo è un paragrafo di esempio utilizzato per
    mostrare alcune proprietà tipografiche.
</p>

```

```css

body {
    font-family: Arial, sans-serif;
}

h1 {
    font-size: 36px;
    text-align: center;
}

p {
    font-size: 16px;
    line-height: 1.5;
}

```

---
### Da ricordare





---
# References
[font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)
[font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size)
[font-weight](https://developer.mozilla.org/en-US/docs/Web/CSS/font-weight)
[text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align)
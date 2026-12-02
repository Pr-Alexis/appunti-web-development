202611301711

Status: complete
Tags: [[LIMEC01.01 - HTML]]

# Div e Span
HTML mette a disposizione alcuni elementi generici che possono essere utilizzati per organizzare e raggruppare contenuti quando non esiste un elemento semantico più appropriato.
I due elementi più comuni sono `div` e `span`.

## Div
Il tag `div` (division) è un contenitore generico utilizzato per raggruppare elementi.
```html
<div>
    <h2>Prodotto</h2>
    <p>Descrizione del prodotto</p>
</div>
```
Il tag `div` non ha un significato semantico specifico e viene spesso utilizzato per organizzare il layout della pagina o applicare stili CSS a gruppi di elementi.

### Esempio
```html

<div class="card">
    <h2>Notebook</h2>
    <p>Computer portatile</p>
</div>

```

## Span
Il tag `span` è un contenitore generico utilizzato all'interno del testo.

```html

<p>
    Questo è un testo con una
    <span>parola evidenziata</span>.
</p>

```
A differenza di `div`, che raggruppa blocchi di contenuto, `span` viene normalmente utilizzato per modificare o identificare piccole porzioni di testo.

### Esempio
```html

<p>
    Prezzo:
    <span>99 €</span>
</p>

```

## Differenza tra div e span

### Div
Utilizzato per raggruppare elementi.

```html

<div>
    <h2>Titolo</h2>
    <p>Paragrafo</p>
</div>

```

### Span
Utilizzato per raggruppare porzioni di testo.

```html

<p>
    Testo con uno
    <span>span</span>
    al suo interno.

</p>

```

## Quando utilizzare div e span
Quando esiste un elemento semantico appropriato, è generalmente preferibile utilizzarlo.
Ad esempio:
```html
<header>
```
è preferibile a:

```html
<div class="header">
```
Tuttavia, `div` e `span` rimangono strumenti fondamentali e vengono utilizzati frequentemente insieme a CSS, Tailwind e JavaScript per organizzare e personalizzare il contenuto delle pagine.

---
### Da ricordare






---
# References
[HTML div element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/div)
[HTML span element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/span)

202611241011

Status: complete
Tags: [[LIMEC01.01 - HTML]]

# Testi e contenuti
Una pagina web è composta principalmente da contenuti testuali. HTML mette a disposizione diversi elementi che permettono di organizzare informazioni, creare una gerarchia visiva e migliorare la leggibilità della pagina. Utilizzando i tag appropriati è possibile distinguere titoli, paragrafi, elenchi e altre tipologie di contenuto.

## Titoli (h1-h6)
I titoli permettono di organizzare il contenuto della pagina in sezioni e sottosezioni. HTML mette a disposizione sei livelli di intestazione, dal più importante (`h1`) al meno importante (`h6`).

```html

<h1>Titolo principale</h1>

<h2>Sottosezione</h2>

<h3>Sottosezione di secondo livello</h3>

```

I titoli non devono essere scelti in base alla loro dimensione visiva, ma in base alla loro importanza all'interno del documento.

Ad esempio:

```html

<h1>Corso di Sviluppo Web</h1>

<h2>HTML</h2>

<h3>Struttura di una pagina</h3>

<h3>Form e input</h3>

<h2>CSS</h2>

```
Una corretta gerarchia facilita la lettura della pagina e aiuta motori di ricerca e tecnologie assistive a comprendere la struttura del contenuto.

## Paragrafi
Il tag `p` viene utilizzato per rappresentare un paragrafo di testo.
```html

<p>Questo è un paragrafo.</p>

<p>Questo è un altro paragrafo.</p>

```
Ogni paragrafo rappresenta una singola unità di contenuto. Separare il testo in paragrafi migliora la leggibilità e rende la pagina più ordinata.

```html

<p>HTML è il linguaggio utilizzato per strutturare le pagine web.</p>

<p>CSS viene utilizzato per definire l'aspetto grafico delle pagine.</p>

```

## Formattazione del testo
HTML mette a disposizione alcuni tag che consentono di evidenziare o caratterizzare parti di testo.

### Testo in grassetto
```html

<strong>Testo importante</strong>

```
Risultato:
**Testo importante**

### Testo in corsivo
```html

<em>Testo enfatizzato</em>

```
Risultato:
*Testo enfatizzato*

### Testo evidenziato
```html

<mark>Testo evidenziato</mark>

```
Risultato:
<mark>Testo evidenziato</mark>

### Testo barrato
```html

<s>Prezzo precedente</s>

```
Risultato:
~~Prezzo precedente~~

Questi elementi permettono di dare significato a specifiche porzioni di testo e migliorare la comprensione dei contenuti.

## Liste ordinate e non ordinate
Le liste sono utilizzate per raggruppare elementi correlati.
### Liste non ordinate
Le liste non ordinate utilizzano il tag `ul` (unordered list) e mostrano gli elementi con un simbolo grafico.
```html

<ul>

    <li>HTML</li>

    <li>CSS</li>

    <li>JavaScript</li>

</ul>

```

Risultato:
- HTML
- CSS
- JavaScript

### Liste ordinate
Le liste ordinate utilizzano il tag `ol` (ordered list) e numerano automaticamente gli elementi.
```html

<ol>

    <li>Installare un editor</li>

    <li>Creare un file HTML</li>

    <li>Aprire il file nel browser</li>

</ol>

```

Risultato:
1. Installare un editor
2. Creare un file HTML
3. Aprire il file nel browser

### Liste annidate
È possibile inserire una lista all'interno di un'altra lista per rappresentare informazioni gerarchiche.
```html

<ul>

    <li>Frontend

        <ul>

            <li>HTML</li>

            <li>CSS</li>

            <li>JavaScript</li>

        </ul>

    </li>

    <li>Backend</li>

</ul>

```
Le liste sono particolarmente utili per rappresentare passaggi operativi, menu di navigazione, categorie e raccolte di informazioni.

---
### Da ricordare




---
# References
[MDN Elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
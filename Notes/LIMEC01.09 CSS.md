202611301711

Status: complete
Tags: [[LIMEC01 - Frontend]]

# CSS - Cascading Style Sheets

## Cos'è CSS
HTML definisce la struttura e il contenuto di una pagina web. CSS (Cascading Style Sheets) viene invece utilizzato per controllarne l'aspetto grafico.
Attraverso CSS è possibile modificare colori, dimensioni, spaziature, layout e comportamento degli elementi presenti nella pagina.
In altre parole:
- HTML definisce cosa viene mostrato.
- CSS definisce come viene mostrato.

## Perché utilizzare CSS
Senza CSS una pagina web risulta generalmente poco accattivante e priva di una chiara organizzazione visiva.
Grazie ai fogli di stile è possibile:
- Personalizzare colori e font
- Migliorare la leggibilità dei contenuti
- Organizzare gli elementi nella pagina
- Creare layout responsive per smartphone e tablet
- Separare il contenuto dalla presentazione grafica

## Modalità di utilizzo
CSS può essere applicato in tre modi differenti.

### CSS Inline
Lo stile viene applicato direttamente all'interno dell'elemento HTML.

```html
<p style="color: red;">
    Testo rosso
</p>
```

### CSS Interno
Gli stili vengono definiti all'interno del tag `style`.
```html
<head>
    <style>
        p {
            color: red;

        }
    </style>
</head>
```

### CSS Esterno

Gli stili vengono salvati in un file separato.
```html
<head>
    <link rel="stylesheet" href="style.css">
</head>
```

e in un altro file
```css
p {
    color: red;
}
```

## Sintassi di una regola CSS

Una regola CSS è composta da un selettore e da una o più proprietà.
```css
p {
    color: blue;
    font-size: 18px;
}
```

In questo esempio:
- `p` è il selettore.
- `color` e `font-size` sono proprietà.
- `blue` e `18px` sono valori.

## Indice
- [[LIMEC01.09 CSS]]
	- [[LIMEC01.09.01 Colori]]
	- [[LIMEC01.09.02 Font]]
- [[LIMEC01.11 Selettori]]
- [[LIMEC01.12 Selettori avanzati]]
- [[LIMEC01.13 Box model]]
- [[LIMEC01.14 Box sizing]]
- [[LIMEC01.15 Tipografia]]
- [[LIMEC01.16 Unità di misura]]
- [[LIMEC01.17 inline vs block]]
- [[LIMEC01.18 Flex box]]
- [[LIMEC01.19 Grid]]
- [[LIMEC01.20 Elementi di responsive design]]
- [[LIMEC01.21 Finishing touches]]
	- [[LIMEC01.21.01 Background image]]


---
### Da ricordare





---
# References

[MDN Web Docs]( https://developer.mozilla.org/en-US/docs/Web/CSS)
[W3Schools](https://www.w3schools.com/css/)
202612111612

Status: complete
Tags: [[LIMEC01.21 Finishing touches]]


# Immagini di sfondo

CSS permette di utilizzare immagini come sfondo degli elementi HTML. Questa tecnica viene spesso utilizzata per:
- Hero section
- Landing page
- Banner
- Header
- Card
- Sezioni decorative

## Proprietà background-image
La proprietà `background-image` permette di specificare un'immagine di sfondo.
```css
.hero {
    background-image: url("img/sfondo.jpg");
}
```

L'immagine verrà utilizzata come sfondo dell'elemento.

## Dimensioni dell'elemento
Per visualizzare correttamente lo sfondo è necessario che l'elemento abbia delle dimensioni.
```css
.hero {
    height: 400px;
    background-image: url("img/sfondo.jpg");
}
```

## Ripetizione dell'immagine
Per impostazione predefinita l'immagine viene ripetuta.
```css
background-repeat: repeat;
```

Per evitare la ripetizione:
```css
background-repeat: no-repeat;
```

## Posizione dell'immagine
La proprietà `background-position` controlla la posizione dell'immagine.

### Centrata
```css
background-position: center;
```

### In alto
```css
background-position: top;
```

### In basso
```css
background-position: bottom;
```

### A sinistra
```css
background-position: left;
```

### A destra
```css
background-position: right;
```

## Dimensione dell'immagine
La proprietà `background-size` controlla il ridimensionamento dello sfondo.

### Cover
```css
background-size: cover;
```
L'immagine copre completamente l'elemento.

### Contain
```css
background-size: contain;
```

L'intera immagine viene mostrata senza ritagli. Potrebbero però rimanere spazi vuoti.

## Esempio completo
```css
.hero {
    height: 500px;

    background-image: url("img/sfondo.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}
```

## Hero section
Una delle applicazioni più comuni consiste nella creazione di una hero section.

### HTML
```html
<section class="hero">
    <h1>Benvenuti nel nostro sito</h1>
</section>
```

### CSS
```css
.hero {
    height: 100vh;

    background-image: url("img/sfondo.jpg");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
}
```

L'immagine occuperà tutto lo schermo.

## Gradiente come sfondo
CSS permette anche di creare sfondi senza utilizzare immagini.

### Gradiente lineare
```css
background: linear-gradient(
    to right,
    #3498db,
    #2c3e50
);
```


I gradienti sono molto utilizzati nelle interfacce moderne e non richiedono file esterni.

## Immagine con overlay
Per migliorare la leggibilità del testo è possibile sovrapporre un gradiente semi-trasparente all'immagine.

```css
.hero {
    background:
        linear-gradient(
            rgba(0, 0, 0, 0.5),
            rgba(0, 0, 0, 0.5)
        ),
        url("img/sfondo.jpg");

    background-size: cover;
    background-position: center;
}
```

## Proprietà principali da ricordare

| Proprietà | Funzione |
|------------|------------|
| `background-image` | Imposta l'immagine di sfondo |
| `background-repeat` | Gestisce la ripetizione |
| `background-position` | Posiziona l'immagine |
| `background-size` | Ridimensiona l'immagine |
| `cover` | Copre tutto il contenitore |
| `contain` | Mostra tutta l'immagine |


---
### Da ricordare





---
# References
[MDN Background image](https://developer.mozilla.org/en-US/docs/Web/CSS/background-image)
[Gradient Builder](https://cssgradient.io/)
[MDN Gradient](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Values/gradient/linear-gradient)

20261282212

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Font Web Safe e Google Fonts

La scelta del font influenza l'aspetto e la leggibilità di una pagina web. In CSS è possibile utilizzare:
- Font installati sulla maggior parte dei dispositivi (Web Safe Fonts)
- Font scaricati dinamicamente dal Web (Google Fonts)

## Web Safe Fonts
I Web Safe Fonts sono caratteri generalmente presenti sulla maggior parte dei sistemi operativi.
Possono essere utilizzati senza richiedere il download di file aggiuntivi.

### Esempi comuni
```css
font-family: Arial, sans-serif;
```

```css
font-family: Verdana, sans-serif;
```

```css
font-family: Tahoma, sans-serif;
```

```css
font-family: Georgia, serif;
```

```css
font-family: "Times New Roman", serif;
```

```css
font-family: Courier New, monospace;
```

### Elenco completo
Per consultare una lista aggiornata dei principali Web Safe Fonts:
- [Web safe fonts](https://www.w3schools.com/cssref/css_websafe_fonts.php)

## Font di fallback

È buona norma specificare più font nella proprietà `font-family`.
```css
body {
    font-family: Arial, Helvetica, sans-serif;
}
```

Se il browser non trova Arial utilizzerà Helvetica. Se non trova nemmeno Helvetica utilizzerà un font generico della famiglia `sans-serif`.

## Google Fonts

Google Fonts mette a disposizione centinaia di font gratuiti utilizzabili all'interno dei siti web. È uno dei servizi più utilizzati per la tipografia web.

### Catalogo
- https://fonts.google.com/

## Inserire un Google Font

### 1. Selezionare il font

Visitare il catalogo e scegliere il font desiderato.

Ad esempio:
```text
Roboto
```

### 2. Copiare il codice fornito

Google Fonts genera automaticamente il codice da inserire nella pagina. Esempio:

```html

<link
    rel="preconnect"
    href="https://fonts.googleapis.com">
<link
    rel="preconnect"
    href="https://fonts.gstatic.com"
    crossorigin>
<link
    href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap"
    rel="stylesheet">

```

Questo codice va inserito all'interno del tag `head`.

### 3. Utilizzare il font nel CSS
```css
body {
    font-family: "Roboto", sans-serif;
}
```

Il font verrà utilizzato automaticamente in tutta la pagina.

## Importare un font direttamente nel CSS
In alternativa è possibile utilizzare la direttiva `@import`.
```css

@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap');

```

Successivamente:
```css
body {
    font-family: "Roboto", sans-serif;
}
```

### Quale metodo utilizzare?
Entrambi funzionano correttamente. Nella pratica professionale è generalmente preferito l'utilizzo del tag:

```html
<link>
```

all'interno del documento HTML.

## Esempio completo

### HTML
```html

<head>
    <link
        rel="preconnect"
        href="https://fonts.googleapis.com">
    <link
        rel="preconnect"
        href="https://fonts.gstatic.com"
        crossorigin>

    <link
        href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap"
        rel="stylesheet">
</head>

```

### CSS
```css

body {
    font-family: "Roboto", sans-serif;
}

h1 {
    font-weight: 700;
}

p {
    font-weight: 300;
}

```

---
# References
[MDN font family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family)
20261222212

Status: complete
Tags: [[LIMEC01.09 CSS]]

## Selettore figlio diretto (>)
Il selettore `>` permette di selezionare esclusivamente gli elementi che sono figli diretti di un altro elemento.

### Sintassi
```css

nav > a {

    color: blue;

}

```

In questo esempio verranno selezionati solamente i tag `a` che si trovano direttamente all'interno di `nav`.

### Esempio
```html

<nav>

    <a href="#">Home</a>
    <a href="#">Contatti</a>
    <div>
        <a href="#">Link secondario</a>
    </div>
</nav>

```

```css

nav > a {

    color: red;

}

```

Verranno selezionati:
```html

<a href="#">Home</a>

<a href="#">Contatti</a>

```

Non verrà selezionato:
```html

<div>

    <a href="#">Link secondario</a>

</div>

```

perché il tag `a` non è figlio diretto di `nav`, ma di `div`.

### Differenza con il selettore discendente
```css

nav a {

    color: blue;

}

```

Questo selettore seleziona tutti i link contenuti all'interno di `nav`, indipendentemente dalla profondità.
```css

nav > a {

    color: red;

}

```

Questo selettore seleziona solo i figli diretti.

## Pseudo-classe :hover
La pseudo-classe `:hover` viene applicata quando il puntatore del mouse passa sopra un elemento.
È una delle tecniche più utilizzate per migliorare il feedback visivo e rendere l'interfaccia più interattiva.

### Sintassi
```css

button:hover {

    background-color: blue;

}

```

Quando l'utente passa con il mouse sopra il pulsante, il colore di sfondo verrà modificato.

### Esempio con un pulsante
```html

<button>

    Invia

</button>

```

```css

button {

    background-color: navy;

    color: white;

}

button:hover {

    background-color: royalblue;

}

```

### Esempio con un collegamento
```html

<a href="#">Scopri di più</a>

```

```css

a {

    color: blue;

}

a:hover {

    color: red;

}

```

Quando il puntatore passa sopra il collegamento, il colore cambia.

### Hover e transizioni
L'effetto hover viene spesso utilizzato insieme alle transizioni per rendere il cambiamento più graduale.
```css

button {

    background-color: navy;

    transition: 0.3s;

}

button:hover {

    background-color: royalblue;

}

```

L'utente percepirà una variazione fluida anziché un cambiamento immediato.

---
### Da ricordare





---
# References
[Child combinator](https://developer.mozilla.org/en-US/docs/Web/CSS/Child_combinator)
[:hover](https://developer.mozilla.org/en-US/docs/Web/CSS/:hover)
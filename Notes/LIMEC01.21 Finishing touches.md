20261282112

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Effetti e rifiniture
Dopo aver definito struttura, colori e layout, CSS mette a disposizione alcune proprietà che permettono di migliorare l'aspetto grafico e l'interattività di una pagina.
In questo capitolo vedremo alcune tecniche semplici ma molto utilizzate nello sviluppo web moderno.

## Border Radius
La proprietà `border-radius` permette di arrotondare gli angoli di un elemento.

### Esempio
```css

.box {

    border-radius: 10px;

}

```

Risultato:
```text

+----------+
|          |
|          |
+----------+

```

diventa:
```text

/----------\
|          |
|          |
\----------/

```

### Angoli completamente arrotondati
```css

.box {
    border-radius: 50px;
}

```

### Elementi circolari

```css

.avatar {
    width: 100px;
    height: 100px;
    border-radius: 50%;
}

```

Una tecnica molto utilizzata per immagini profilo e avatar.

### Applicazione a immagini

```css

img {
    border-radius: 10px;
}

```

Le immagini appariranno con angoli arrotondati.

## Ombre

Le ombre permettono di creare profondità e separazione visiva tra gli elementi.
La proprietà utilizzata è `box-shadow`.

### Sintassi
```css

box-shadow:
    offset-x
    offset-y
    blur
    colore;

```

### Esempio
```css

.card {
    box-shadow: 0 4px 10px gray;
}

```

### Ombra leggera
```css

.card {

    box-shadow: 0 2px 5px rgba(0,0,0,0.2);

}

```

### Ombra più marcata
```css

.card {

    box-shadow: 0 10px 20px rgba(0,0,0,0.3);

}

```

Le ombre vengono spesso utilizzate per:
- Card
- Modali
- Menu
- Pulsanti
- Dashboard

## Transition

La proprietà `transition` consente di rendere più fluide le variazioni di stile.
Senza transition:

```css

button:hover {
    background-color: blue;
}

```

Il cambiamento avviene immediatamente. Con transition:

```css

button {
    transition: 0.3s;
}

```

```css

button:hover {
    background-color: blue;
}

```

Il cambiamento avviene in modo graduale.

### Sintassi completa

```css

transition:
    proprieta'
    durata
    funzione;

```

Esempio:

```css

transition: background-color 0.3s ease;

```

### Cambio colore
```css

button {
    background-color: navy;
    transition: background-color 0.3s;
}

button:hover {
    background-color: royalblue;
}

```

### Ingrandimento di un elemento

```css

.card {
    transition: 0.3s;
}

.card:hover {
    transform: scale(1.05);
}

```

Quando il mouse passa sopra la card, l'elemento aumenta leggermente le proprie dimensioni.

## Un esempio completo

### HTML

```html

<button class="btn">
    Invia
</button>

```

### CSS

```css

.btn {
    background-color: steelblue;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 8px;
    transition: background-color 0.3s;
}

.btn:hover {
    background-color: royalblue;
}

```

Il pulsante presenta:
- angoli arrotondati;
- una transizione fluida;
- un effetto hover.

## Quando utilizzare questi effetti

Queste proprietà permettono di migliorare l'aspetto di una pagina senza introdurre complessità eccessive.
In generale:
- `border-radius` migliora l'aspetto degli elementi;
- `box-shadow` crea profondità visiva;
- `transition` rende l'interfaccia più fluida e piacevole da utilizzare.
È consigliabile utilizzare questi effetti con moderazione per mantenere l'interfaccia semplice e leggibile.

---
### Da ricordare





---
# References
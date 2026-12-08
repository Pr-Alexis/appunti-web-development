20261241512

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Flexbox

Flexbox (Flexible Box Layout) è un sistema di layout CSS che permette di organizzare e allineare elementi all'interno di un contenitore.
Prima dell'introduzione di Flexbox, la realizzazione di layout complessi richiedeva tecniche più macchinose e meno intuitive. Oggi Flexbox rappresenta uno degli strumenti più utilizzati per gestire la disposizione degli elementi nelle pagine web.

## Container flex
Per utilizzare Flexbox è necessario trasformare un elemento in un contenitore flex.
```css

.container {
    display: flex;
}

```

```html

<div class="container">
    <div>Elemento 1</div>
    <div>Elemento 2</div>
    <div>Elemento 3</div>

</div>

```

Per impostazione predefinita, gli elementi vengono disposti orizzontalmente.
```text

[Elemento 1] [Elemento 2] [Elemento 3]

```

L'elemento che possiede `display: flex` viene chiamato **contenitore flex**, mentre gli elementi al suo interno vengono chiamati **flex item**.

## Direzione
La proprietà `flex-direction` permette di controllare la direzione degli elementi.
### Riga (valore predefinito)
```css

.container {

    display: flex;

    flex-direction: row;

}

```

Risultato:
```text

[1] [2] [3]

```

### Colonna
```css

.container {

    display: flex;
    flex-direction: column;

}

```

Risultato:
```text

[1]
[2]
[3]

```

## Allineamento
Flexbox mette a disposizione diverse proprietà per controllare l'allineamento degli elementi.

### align-items
Allinea gli elementi lungo l'asse secondario.

```css

.container {
    display: flex;
    align-items: center;
}

```

Valori comuni:
```css

align-items: flex-start;
align-items: center;
align-items: flex-end;

```

### Esempio

```css

.container {

    display: flex;
    height: 200px;
    align-items: center;

}

```

Gli elementi verranno posizionati verticalmente al centro del contenitore.

## Distribuzione degli spazi
La proprietà `justify-content` controlla la distribuzione degli elementi lungo l'asse principale.

### Elementi all'inizio
```css

justify-content: flex-start;

```

### Elementi centrati

```css

justify-content: center;

```
### Spazio tra gli elementi

```css

justify-content: space-between;

```

### Spazio uniforme

```css

justify-content: space-around;

```

Valori utilizzati più frequentemente:

```css

justify-content: flex-start;
justify-content: center;
justify-content: space-between;

```

## Layout a colonne e righe
Flexbox permette di creare rapidamente strutture molto comuni.

### Colonne affiancate
```css

.container {

    display: flex;

}

```

```html

<div class="container">
    <div>Colonna 1</div>
    <div>Colonna 2</div>
</div>

```

Risultato:

```text

[Colonna 1][Colonna 2]

```

### Colonne con spazio tra gli elementi

```css

.container {
    display: flex;
    justify-content: space-between;
}

```

### Colonna verticale

```css

.container {
    display: flex;
    flex-direction: column;
}

```

## Spaziatura tra gli elementi

La proprietà `gap` permette di aggiungere spazio tra i flex item.
```css

.container {
    display: flex;
    gap: 20px;
}

```

Oggi `gap` è generalmente preferibile a margin quando lo scopo è semplicemente separare gli elementi di un layout.

## Navbar responsive

Una delle applicazioni più comuni di Flexbox è la realizzazione di barre di navigazione.

### HTML

```html

<nav>

    <a href="#">Home</a>

    <a href="#">Servizi</a>

    <a href="#">Contatti</a>

</nav>

```

### CSS

```css

nav {

    display: flex;

    justify-content: space-between;

    align-items: center;

}

```

Con poche proprietà è possibile ottenere una navigazione ordinata e facilmente adattabile a schermi differenti.

## Proprietà principali da ricordare

| Proprietà         | Funzione                  |
| ----------------- | ------------------------- |
| `display: flex`   | Attiva Flexbox            |
| `flex-direction`  | Definisce la direzione    |
| `justify-content` | Distribuisce gli elementi |
| `align-items`     | Allinea gli elementi      |
| `gap`             | Aggiunge spaziatura       |

---
### Da ricordare





---
# References
[MDN Flex](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox)
[CSS Tricks flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
[Flexbox playground](https://flexbox.tech/)
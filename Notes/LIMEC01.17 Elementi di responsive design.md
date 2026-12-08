20261282112

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Responsive Design

Oggi i siti web vengono visualizzati su dispositivi molto diversi tra loro: smartphone, tablet, notebook, monitor desktop e schermi di grandi dimensioni.
Un layout progettato esclusivamente per un monitor desktop potrebbe risultare difficile da utilizzare su uno smartphone. Per questo motivo i siti moderni vengono progettati seguendo i principi del Responsive Design.

## Cos'è il Responsive Design

Il Responsive Design è una tecnica di sviluppo che permette a una pagina web di adattarsi automaticamente alle dimensioni del dispositivo utilizzato.
L'obiettivo è garantire una buona esperienza utente indipendentemente dalle dimensioni dello schermo.

### Esempio
Un layout desktop potrebbe apparire così:

```text
+----------+----------+----------+
|           CONTENUTO            |
+----------+----------+----------+
```

Su smartphone lo stesso contenuto potrebbe essere visualizzato in verticale:
```text
+----------+
| CONTENUTO|
+----------+

+----------+
| CONTENUTO|
+----------+

+----------+
| CONTENUTO|
+----------+
```

L'utente non deve essere costretto a effettuare zoom o scorrimenti orizzontali.

## Principi del Responsive Design

### Utilizzare layout flessibili
È preferibile utilizzare unità di misura relative quando possibile. Ad esempio:

```css
width: 100%;
```

oppure
```css
width: 50%;
```

invece di:
```css
width: 1200px;
```

### Utilizzare immagini adattabili
```css
img {
    max-width: 100%;
}
```

In questo modo le immagini non superano mai la larghezza del loro contenitore.

### Utilizzare Flexbox e Grid

Flexbox e Grid consentono di creare layout che si adattano facilmente alle dimensioni dello schermo. Esempio:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

Successivamente, tramite media query, sarà possibile modificare il numero di colonne.

### Inserire il meta viewport

Ogni pagina responsive dovrebbe includere il seguente tag:
```html
<meta
    name="viewport"
    content="width=device-width, initial-scale=1.0">
```

Questo indica al browser di utilizzare la larghezza reale del dispositivo.

## Media Query
Le media query permettono di applicare regole CSS differenti in base alle caratteristiche del dispositivo.
La caratteristica più utilizzata è la larghezza dello schermo.

### Sintassi
```css
@media (max-width: 768px) {

}
```

Le regole contenute all'interno della media query verranno applicate solo quando la larghezza dello schermo sarà inferiore o uguale a 768 pixel.

### Esempio
```css
h1 {
    font-size: 40px;
}

@media (max-width: 768px) {
    h1 {
        font-size: 24px;
    }
}
```

Su dispositivi più piccoli il titolo verrà visualizzato con una dimensione ridotta.

### Esempio con Grid
```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}
```

```css
@media (max-width: 768px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

Desktop:

```text
+------+------+------+
|      |      |      |
+------+------+------+
```

Mobile:

```text
+------+
|      |
+------+
+------+
|      |
+------+
+------+
|      |
+------+
```

## Mobile First

L'approccio Mobile First consiste nel progettare inizialmente l'interfaccia per dispositivi mobili e aggiungere successivamente le regole per schermi più grandi.

Questo approccio è oggi considerato una buona pratica nello sviluppo web.

### Strategia tradizionale
```text
Desktop
    ↓
Tablet
    ↓
Smartphone
```

### Mobile First
```text
Smartphone
    ↑
Tablet
    ↑
Desktop
```

## Esempio Mobile First

### Stile base
```css
.container {
    display: grid;
    grid-template-columns: 1fr;
}
```

La regola viene applicata a tutti i dispositivi.

### Adattamento per schermi più grandi
```css
@media (min-width: 768px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

Su smartphone:

```text
+------+
|      |
+------+
```

Su desktop:
```text
+------+------+------+
|      |      |      |
+------+------+------+
```

## Breakpoint comuni

Non esistono valori obbligatori, ma alcuni breakpoint vengono utilizzati frequentemente.

| Dispositivo | Larghezza indicativa |
|------------|------------|
| Smartphone | fino a 767px |
| Tablet | da 768px |
| Desktop | da 1024px |
| Desktop grande | da 1280px |

Questi valori possono variare a seconda del progetto.

---
### Da ricordare





---
# References
[MDN Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
[Web Dev Responsive design](https://web.dev/articles/responsive-web-design-basics)
[MDN Media query](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Media_queries?source=post_page-----e7d902c63b61------------------------------------------)

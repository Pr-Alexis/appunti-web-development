20261241512

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Gestione degli elementi
Quando il browser visualizza una pagina HTML, ogni elemento viene posizionato seguendo alcune regole predefinite. Comprendere come gli elementi occupano lo spazio disponibile è fondamentale per costruire layout efficaci e prepararsi all'utilizzo di Flexbox e Grid.

## Elementi Block e Inline
Gli elementi HTML possono essere classificati principalmente in due categorie:
- Elementi **block**
- Elementi **inline**

### Elementi Block
Gli elementi block occupano tutta la larghezza disponibile del contenitore e iniziano sempre su una nuova riga.

Esempi comuni:
```html

<h1>

<p>

<div>

<section>

<article>

```

Esempio:
```html

<h1>Titolo</h1>
<p>Primo paragrafo</p>
<p>Secondo paragrafo</p>

```

Ogni elemento viene visualizzato su una riga separata.

### Elementi Inline
Gli elementi inline occupano solamente lo spazio necessario al loro contenuto.
Esempi comuni:
```html

<a>

<span>

<strong>

<em>

```

Esempio:
```html

<p>

    Questo è un <strong>testo importante</strong>.

</p>

```

L'elemento `strong` rimane sulla stessa riga del testo circostante.

### Confronto
#### Elemento Block
```html

<div>Elemento 1</div>

<div>Elemento 2</div>

```

Risultato:
```text

Elemento 1

Elemento 2

```

#### Elemento Inline
```html

<span>Elemento 1</span>

<span>Elemento 2</span>

```

Risultato:
```text

Elemento 1 Elemento 2

```

## La proprietà display
La proprietà `display` permette di modificare il comportamento predefinito degli elementi.

### display: block
Forza l'elemento a comportarsi come un elemento block.

```css

span {
    display: block;
}

```

```html

<span>Primo elemento</span>
<span>Secondo elemento</span>

```

Risultato:
```text

Primo elemento
Secondo elemento

```

### display: inline
Forza l'elemento a comportarsi come un elemento inline.
```css

div {
    display: inline;
}

```

Gli elementi verranno visualizzati sulla stessa riga se lo spazio disponibile lo consente.

### display: inline-block
Combina caratteristiche degli elementi block e inline.
```css

.card {
    display: inline-block;
}

```

L'elemento:
- rimane sulla stessa riga degli altri elementi;
- può avere larghezza e altezza personalizzate.

```css

.card {
    display: inline-block;
    width: 200px;
}

```

Per molti anni questa tecnica è stata utilizzata per creare layout prima dell'arrivo di Flexbox e Grid.

### display: none
Nasconde completamente un elemento.
```css

.banner {

    display: none;

}

```

L'elemento non viene visualizzato e non occupa spazio nella pagina.

### Esempio
```html

<p class="messaggio">
    Questo messaggio è nascosto.
</p>

```

```css

.messaggio {
    display: none;
}

```

---
### Da ricordare





---
# References
[Display](https://developer.mozilla.org/en-US/docs/Web/CSS/display)
20261222112

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Selettori CSS
I selettori permettono di indicare a quali elementi HTML devono essere applicate le regole CSS.
Ogni regola CSS inizia infatti con un selettore, seguito dalle proprietà che definiscono lo stile dell'elemento.

```css

p {

    color: blue;

}

```

In questo esempio il selettore è `p`, mentre `color: blue` rappresenta la proprietà applicata.

## Selettore per elemento
Il selettore più semplice utilizza direttamente il nome del tag HTML.
```css

p {

    color: blue;

}

```

Tutti gli elementi `p` della pagina verranno visualizzati in blu.
```html

<p>Primo paragrafo</p>

<p>Secondo paragrafo</p>

```

Anche altri elementi possono essere selezionati nello stesso modo.
```css

h1 {

    color: darkred;

}

img {

    width: 300px;

}

```

## Selettore per classe
Le classi consentono di applicare lo stesso stile a uno o più elementi.
In HTML una classe viene definita tramite l'attributo `class`.
```html

<p class="evidenza">

    Testo importante

</p>

```

In CSS le classi vengono selezionate utilizzando il carattere `.` (punto).
```css

.evidenza {

    color: red;

    font-weight: bold;

}

```

Risultato:
- Tutti gli elementi che possiedono la classe `evidenza` utilizzeranno queste regole CSS.
Una stessa classe può essere utilizzata più volte all'interno della pagina.
```html

<p class="evidenza">Primo testo</p>

<p class="evidenza">Secondo testo</p>

```

## Selettore per ID
L'attributo `id` identifica un elemento univoco all'interno della pagina.
```html

<h1 id="titolo-principale">

    Benvenuto

</h1>

```

In CSS gli ID vengono selezionati utilizzando il carattere `#`.
```css

#titolo-principale {

    color: green;

}

```

A differenza delle classi, un ID dovrebbe essere utilizzato una sola volta nella stessa pagina.

## Selettori multipli
È possibile applicare le stesse regole a più elementi contemporaneamente.
```css

h1,

h2,

h3 {

    color: navy;

}

```

In questo caso tutte le intestazioni selezionate utilizzeranno lo stesso colore.

## Selettori annidati
È possibile selezionare elementi presenti all'interno di altri elementi.
```css

nav a {

    color: black;

}

```

Questo selettore applica la regola a tutti i link presenti all'interno di un elemento `nav`. Esempio:
```html

<nav>

    <a href="#">Home</a>

    <a href="#">Contatti</a>

</nav>

```

## Selettore universale
Il selettore universale utilizza il simbolo `*` e seleziona tutti gli elementi della pagina.
```css

* {

    margin: 0;

}

```

Questo approccio viene spesso utilizzato per azzerare alcuni stili predefiniti applicati dal browser.

## Combinazione di selettori

È possibile combinare più selettori per ottenere risultati più specifici. Ad esempio:
```css

p.evidenza {

    color: red;

}

```

Questa regola verrà applicata solo agli elementi `p` che possiedono la classe `evidenza`.
```html

<p class="evidenza">

    Questo paragrafo sarà rosso.

</p>

<div class="evidenza">

    Questo elemento non verrà selezionato.

</div>

```

## Riassunto dei principali selettori

| Selettore      | Descrizione                                    |
| -------------- | ---------------------------------------------- |
| `p`            | Seleziona tutti gli elementi `p`               |
| `.nome-classe` | Seleziona tutti gli elementi con quella classe |
| `#nome-id`     | Seleziona l'elemento con quell'ID              |
| `nav a`        | Seleziona tutti i link all'interno di `nav`    |
| `*`            | Seleziona tutti gli elementi                   |
| `p.evidenza`   | Seleziona i paragrafi con classe `evidenza`    |

---
### Da ricordare





---
# References
[Selector Basic](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Basic_selectors)
[Selector Basics](https://www.w3schools.com/css/css_selectors.asp)
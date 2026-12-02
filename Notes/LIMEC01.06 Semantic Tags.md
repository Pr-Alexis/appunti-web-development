202611271511

Status: complete
Tags: [[LIMEC01.01 - HTML]]

# HTML semantico
Nei primi esempi HTML è comune utilizzare molti tag `div` per organizzare il contenuto della pagina. Tuttavia, HTML mette a disposizione elementi semantici che permettono di descrivere il ruolo delle diverse sezioni di una pagina web.

Utilizzare questi elementi rende il codice più leggibile, facilita la manutenzione del progetto e aiuta browser, motori di ricerca e tecnologie assistive a comprendere meglio la struttura del documento.

## Struttura tipica di una pagina
```html

<body>

    <header>
        Intestazione del sito
    </header>

    <nav>
        Menu di navigazione
    </nav>

    <main>
        <section>
            <h2>Sezione</h2>
            <article>
                Contenuto dell'articolo
            </article>
        </section>

        <aside>
            Contenuti secondari
        </aside>

    </main>
    <footer>
        Piè di pagina
    </footer>

</body>

```

## Header
Il tag `header` identifica la parte introduttiva della pagina o di una sezione.

Generalmente contiene:

- Logo
- Titolo del sito
- Menu di navigazione
- Informazioni introduttive

Esempio:
```html

<header>
    <h1>Corso di Sviluppo Web</h1>
</header>

```

Una pagina può contenere più elementi `header` se utilizzati all'interno di sezioni differenti.

## Nav
Il tag `nav` identifica un insieme di collegamenti utilizzati per la navigazione.
Esempio:
```html

<nav>

    <a href="#">Home</a>
    <a href="#">Corsi</a>
    <a href="#">Contatti</a>

</nav>

```

Non tutti i gruppi di link devono essere racchiusi in un elemento `nav`, ma soltanto quelli che rappresentano una parte significativa della navigazione del sito.

## Main
Il tag `main` rappresenta il contenuto principale della pagina.
Al suo interno troviamo le informazioni che costituiscono l'argomento principale del documento.
```html

<main>
    <h1>Benvenuto</h1>
    <p>Contenuto principale della pagina.</p>
</main>

```
In una pagina dovrebbe essere presente un solo elemento `main`.

## Section
Il tag `section` viene utilizzato per raggruppare contenuti correlati all'interno di una stessa area tematica.

Esempio:
```html

<section>
    <h2>HTML</h2>
    <p>Introduzione al linguaggio HTML.</p>
</section>

```

Una pagina può contenere più sezioni dedicate ad argomenti differenti.
```html

<section>
    <h2>HTML</h2>
</section>

<section>
    <h2>CSS</h2>
</section>

<section>
    <h2>JavaScript</h2>
</section>

```

## Article
Il tag `article` identifica un contenuto autonomo e indipendente dal resto della pagina.
Può rappresentare:
- Un articolo di blog
- Una notizia
- Un post
- Un prodotto
- Un commento

Esempio:
```html

<article>
    <h2>Nuova versione del corso</h2>
    <p>Contenuto dell'articolo...</p>
</article>

```
Un articolo dovrebbe poter essere letto e compreso anche se estratto dal contesto della pagina.

## Aside
Il tag `aside` contiene contenuti secondari o complementari rispetto al contenuto principale.

Può ospitare:
- Collegamenti correlati
- Pubblicità
- Informazioni aggiuntive
- Widget
- Sidebar

Esempio:
```html

<aside>
    <h3>Corsi consigliati</h3>
    <ul>
        <li>CSS avanzato</li>
        <li>Laravel</li>
    </ul>
</aside>

```

Il contenuto presente in un `aside` non è normalmente essenziale per comprendere l'argomento principale della pagina.

## Footer

Il tag `footer` identifica il piè di pagina.
Generalmente contiene:
- Informazioni sull'autore
- Copyright
- Contatti
- Link utili
- Informazioni legali

Esempio:
```html
<footer>
    <p>&copy; 2026 Corso Frontend</p>
</footer>
```

Come per `header`, una pagina può contenere più elementi `footer` associati a differenti sezioni del documento.

## Quando usare i tag semantici

Quando si sviluppa una pagina web è buona pratica chiedersi:
> Qual è il ruolo di questo contenuto?

Se il contenuto ha un significato specifico, è preferibile utilizzare un elemento semantico piuttosto che un generico `div`.
Ad esempio:
```html

<header>

```

è generalmente preferibile a:
```html

<div class="header">

```
perché descrive direttamente il ruolo dell'elemento all'interno della pagina.
```txt
┌───────────────────────┐
│        header         │
├───────────────────────┤
│         nav           │
├───────────────────────┤
│        main           │
│ ┌─────────┬─────────┐ │
│ │ section │  aside  │ │
│ │ article │         │ │
│ └─────────┴─────────┘ │
├───────────────────────┤
│        footer         │
└───────────────────────┘
```

---
### Da ricordare






---
# References
[MDN Semantics](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
[MDN Semantic elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)

202611241111

Status: complete
Tags: [[LIMEC01 - Frontend]]
# Link e risorse
Uno degli aspetti fondamentali del Web è la possibilità di collegare tra loro documenti e risorse. Attraverso i collegamenti ipertestuali è possibile passare da una pagina all'altra, mentre immagini e altri file permettono di arricchire il contenuto e migliorare l'esperienza dell'utente.

## Collegamenti ipertestuali
I collegamenti ipertestuali (o hyperlink) permettono di navigare tra pagine web, documenti e altre risorse. In HTML vengono creati tramite il tag `a` (anchor).

```html

<a href="https://www.example.com">Visita il sito</a>

```
Risultato:
<a href="#">Visita il sito</a>

L'attributo `href` specifica la destinazione del collegamento. È possibile collegare:
- Altre pagine web
- File da scaricare
- Indirizzi email
- Sezioni della stessa pagina

Esempio di collegamento a un indirizzo email:
```html

<a href="mailto:info@example.com">Contattaci</a>

```

## Link assoluti e relativi
Esistono due modalità principali per indicare la destinazione di un collegamento.
### Link assoluti
Un link assoluto contiene l'indirizzo completo della risorsa.
```html

<a href="https://developer.mozilla.org">MDN Web Docs</a>

```
Questi collegamenti vengono utilizzati per raggiungere risorse esterne al sito.

### Link relativi
Un link relativo indica la posizione di una risorsa rispetto alla pagina corrente.
```html

<a href="contatti.html">Pagina Contatti</a>

```
Oppure:
```html

<a href="prodotti/lista.html">Catalogo Prodotti</a>

```

I link relativi sono particolarmente utili per collegare tra loro le pagine dello stesso sito web.

## Immagini
Le immagini vengono inserite utilizzando il tag `img`.
```html

<img src="immagini/logo.png" alt="Logo aziendale">

```
L'attributo `src` specifica il percorso del file da visualizzare.
L'attributo `alt` contiene una descrizione testuale dell'immagine e dovrebbe essere sempre valorizzato quando l'immagine ha un significato per il contenuto della pagina.
È possibile impostare dimensioni personalizzate:
```html

<img src="foto.jpg" alt="Paesaggio" width="300">

```

oppure
```html

<img src="foto.jpg" alt="Paesaggio" width="300" height="200">

```

## Percorsi dei file
Quando si collega una pagina o una risorsa, è necessario indicarne correttamente il percorso.
Si consideri la seguente struttura:
```text

sito/

│

├── index.html

├── contatti.html

│

├── immagini/

│   └── logo.png

│

└── pagine/

    └── chi-siamo.html

```

### File nella stessa cartella
```html

<a href="contatti.html">Contatti</a>

```

### File in una sottocartella
```html

<a href="pagine/chi-siamo.html">Chi siamo</a>

```

```html

<img src="immagini/logo.png" alt="Logo">

```

### Tornare alla cartella superiore
```html

<a href="../index.html">Home</a>

```
I percorsi relativi sono utilizzati frequentemente nello sviluppo web e consentono di organizzare il progetto in cartelle mantenendo corretti i collegamenti tra le diverse risorse.

---
### Da ricordare




---
# References
[MND Struttura il cotenuto](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)
[MDN HTML images]( https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_images)
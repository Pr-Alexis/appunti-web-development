202611271411

Status: complete
Tags: [[LIMEC01.01 - HTML]]

# Form HTML

I form permettono agli utenti di inserire e inviare dati a un'applicazione web. Vengono utilizzati per registrazioni, accessi, ricerche, richieste di contatto e molte altre operazioni comuni nei siti e nelle applicazioni moderne.

## Form
Un form è definito tramite il tag `form` e contiene uno o più controlli con cui l'utente può interagire.

```html

<form>

    <!-- Campi del form -->

</form>

```

Nel corso ci concentreremo principalmente sulla struttura dei form. La gestione e l'elaborazione dei dati inviati verranno approfondite successivamente quando affronteremo il backend.

## Input testuali
Il tag `input` permette di raccogliere informazioni dall'utente.

### Campo di testo
```html

<input type="text">

```

### Campo email
```html

<input type="email">

```

### Campo password
```html

<input type="password">

```

### Campo numerico
```html

<input type="number">

```

Esempio completo:
```html

<label for="nome">Nome</label>

<input id="nome" type="text">

<label for="email">Email</label>

<input id="email" type="email">

```
L'utilizzo dell'attributo `for` nel tag `label` e dell'attributo `id` nell'input permette di associare correttamente l'etichetta al campo.

## Select

La select consente all'utente di scegliere un valore da una lista predefinita.
```html

<label for="paese">Paese</label>

<select id="paese">

    <option>Italia</option>

    <option>Francia</option>

    <option>Germania</option>

</select>

```

È particolarmente utile quando il numero di scelte disponibili è limitato e noto in anticipo.

## Checkbox
Le checkbox permettono di selezionare zero, una o più opzioni contemporaneamente.
```html

<label>

    <input type="checkbox">

    Accetto i termini e le condizioni

</label>

```

Esempio con più opzioni:
```html

<label>

    <input type="checkbox">

    HTML

</label>

<label>

    <input type="checkbox">

    CSS

</label>

<label>

    <input type="checkbox">

    JavaScript

</label>

```

## Radio button
I radio button permettono di selezionare una sola opzione tra quelle disponibili.
```html

<label>

    <input type="radio" name="livello">

    Principiante

</label>

<label>

    <input type="radio" name="livello">

    Intermedio

</label>

<label>

    <input type="radio" name="livello">

    Avanzato

</label>

```

Tutti i radio button che condividono lo stesso valore nell'attributo `name` appartengono allo stesso gruppo.

## Textarea
La textarea viene utilizzata per inserire testi più lunghi.
```html

<textarea></textarea>

```

Esempio:
```html

<label for="messaggio">Messaggio</label>

<textarea id="messaggio"></textarea>

```
È frequentemente utilizzata nei moduli di contatto, nei sistemi di supporto e nelle aree commenti.

## Pulsanti
I pulsanti consentono all'utente di eseguire azioni all'interno della pagina o del form.

### Pulsante di invio
```html

<button type="submit">

    Invia

</button>

```

### Pulsante generico
```html

<button type="button">

    Clicca qui

</button>

```
In un form il pulsante di tipo `submit` viene normalmente utilizzato per inviare i dati inseriti.

## Attributi principali
Molti elementi dei form condividono alcuni attributi particolarmente importanti.

### id
Identifica un elemento in modo univoco.

```html

<input id="email">

```

### name
Identifica il campo all'interno del form.

```html

<input name="email">

```

### placeholder
Mostra un suggerimento all'interno del campo.
```html

<input

    type="email"

    placeholder="Inserisci la tua email"

>

```

### value
Definisce un valore predefinito.

```html

<input value="Mario">

```

### required
Rende obbligatoria la compilazione del campo.
```html

<input

    type="email"

    required

>

```

### disabled
Disabilita l'interazione con l'elemento.
```html

<input

    type="text"

    disabled

>

```

## Validazione HTML base
HTML mette a disposizione alcuni strumenti che consentono di verificare i dati inseriti dall'utente prima dell'invio del form.
### Campo obbligatorio

```html

<input

    type="text"

    required

>

```

### Controllo email
```html

<input

    type="email"

    required

>

```

### Lunghezza minima

```html
<input

    type="password"

    minlength="8"

>

```

### Valori numerici minimi e massimi
```html

<input

    type="number"

    min="1"

    max="100"

>

```
Questi controlli aiutano a ridurre gli errori di inserimento e migliorano l'esperienza dell'utente.
È importante ricordare che la validazione effettuata dal browser non sostituisce quella lato server, che rimane sempre necessaria per garantire la correttezza e la sicurezza dei dati ricevuti.

## Esempio completo
```html

<form>

    <label for="nome">Nome</label>

    <input id="nome" type="text" required>

    <label for="email">Email</label>

    <input id="email" type="email" required>

    <label for="paese">Paese</label>

    <select id="paese">

        <option>Italia</option>

        <option>Francia</option>

        <option>Germania</option>

    </select>

    <label>

        <input type="checkbox">

        Accetto i termini e le condizioni

    </label>

    <button type="submit">

        Invia

    </button>

</form>

```

---
### Da ricordare




---
# References
[MDN Form](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
[MDN Form elements](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/form)


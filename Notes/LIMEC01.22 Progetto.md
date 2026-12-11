20261282112

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Esercizio Finale CSS - Dashboard Responsive
![[01 - Progetto CSS dashboard.png]]
## Esempio di risultato atteso
L'interfaccia finale non deve essere identica all'immagine proposta, ma deve contenere gli stessi elementi principali e dimostrare l'utilizzo delle tecniche CSS studiate durante il modulo.
- Header
- Navbar
- Card statistiche
- Tabella
- Footer
- Layout responsive
## Obiettivo
Trasformare una semplice pagina HTML in una dashboard moderna utilizzando CSS.
L'esercizio ha lo scopo di consolidare:
- Selettori
- Classi e ID
- Box Model
- Colori e tipografia
- Display
- Flexbox
- CSS Grid
- Responsive Design
- Media Query
- Effetti e rifiniture

---

## Traccia
Realizzare una dashboard amministrativa composta da:

### Header
Contenente:
- Titolo del sito
- Nome utente

### Navbar
Contenente almeno 4 collegamenti:
- Dashboard
- Utenti
- Ordini
- Impostazioni

### Sezione statistiche
Visualizzare quattro card:
- Utenti
- Ordini
- Fatturato
- Ticket aperti

### Tabella
Creare una tabella con almeno:
- Nome
- Email
- Ruolo
e almeno 4 record di esempio.

### Footer
Contenente copyright e anno corrente.

---

## Requisiti CSS

### Selettori
Utilizzare:
- almeno un selettore per tag
- almeno una classe
- almeno un ID

---

### Box Model
Applicare:
- width
- margin
- padding
- border
alle card e alle sezioni principali.

---

### Colori e tipografia
Scegliere:
- una combinazione di colori coerente
- un font per la pagina
- dimensioni differenti per titoli e testo

---

### Flexbox
Utilizzare Flexbox per:
- la navbar
- l'header

---

### Grid
Utilizzare Grid per:
- il contenitore delle statistiche

Esempio:
```text

+-------+-------+
| Card1 | Card2 |
+-------+-------+
| Card3 | Card4 |
+-------+-------+

```

---

### Responsive Design
Su schermi piccoli:
- la navbar deve disporsi verticalmente
- le card devono occupare una colonna

---

### Media Query
Utilizzare almeno una media query.
Esempio:

```css

@media (max-width: 768px) {

}

```

---

### Effetti e rifiniture
Applicare:
- border-radius alle card
- box-shadow alle card
- transition su link o pulsanti
- almeno un effetto hover

---

## Struttura suggerita

```html

<header>

</header>
<nav>

</nav>
<main>
    <section class="stats">

    </section>
    <section>

        <table>

        </table>
    </section>
</main>
<footer>

</footer>

```

---

Per chi termina in anticipo:

### Extra 1
Aggiungere un pulsante:
```text
Nuovo Utente
```

con effetto hover.

###  Extra 2
Aggiungere un'icona o un'immagine profilo.

### Extra 3
Migliorare il layout mobile.



---

## Consegna

Il progetto dovrà:
- utilizzare un file CSS esterno;
- essere leggibile su desktop e smartphone;
- utilizzare sia Flexbox che Grid;
- presentare un aspetto ordinato e coerente.


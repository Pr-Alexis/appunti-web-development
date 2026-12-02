202611241211

Status: complete
Tags: [[LIMEC01.01 - HTML]]

# Tabella
Le tabelle vengono utilizzate per rappresentare dati organizzati in righe e colonne. Sono particolarmente utili quando è necessario mostrare informazioni che possono essere confrontate facilmente, come elenchi di prodotti, report, calendari o dati statistici.
È importante ricordare che le tabelle devono essere utilizzate per rappresentare dati tabellari e non per creare il layout di una pagina web, pratica molto diffusa in passato ma ormai superata.

## Struttura di una tabella

Una tabella HTML viene definita tramite il tag `table`.
Al suo interno troviamo:

- `tr` (table row): rappresenta una riga
- `th` (table header): rappresenta una cella di intestazione
- `td` (table data): rappresenta una normale cella dati

Esempio:
```html

<table>

    <tr>

        <th>Nome</th>

        <th>Città</th>

    </tr>

    <tr>

        <td>Mario Rossi</td>

        <td>Milano</td>

    </tr>

    <tr>

        <td>Anna Bianchi</td>

        <td>Roma</td>

    </tr>

</table>

```

Risultato:

| Nome         | Città  |
| ------------ | ------ |
| Mario Rossi  | Milano |
| Anna Bianchi | Roma   |

## Intestazioni e celle
Le celle di intestazione vengono create con il tag `th` e identificano il significato delle colonne o delle righe presenti nella tabella.

```html

<th>Prodotto</th>

<th>Prezzo</th>

```

Le celle contenenti i dati vengono invece create con il tag `td`.
```html

<td>Notebook</td>

<td>899 €</td>

```

Una tabella tipica contiene una riga iniziale di intestazione seguita dai dati.
```html

<table>

    <tr>

        <th>Prodotto</th>

        <th>Prezzo</th>

    </tr>

    <tr>

        <td>Mouse</td>

        <td>25 €</td>

    </tr>

</table>

```

### Organizzazione avanzata

HTML mette a disposizione ulteriori elementi per organizzare meglio le tabelle:
- `thead` per l'intestazione
- `tbody` per il corpo della tabella
- `tfoot` per il piè di pagina

Esempio:
```html

<table>

    <thead>

        <tr>

            <th>Prodotto</th>

            <th>Prezzo</th>

        </tr>

    </thead>

    <tbody>

        <tr>

            <td>Mouse</td>

            <td>25 €</td>

        </tr>

        <tr>

            <td>Tastiera</td>

            <td>50 €</td>

        </tr>

    </tbody>

</table>

```

Sebbene per tabelle semplici non siano strettamente necessari, questi elementi rendono il codice più leggibile e saranno spesso presenti nelle applicazioni web reali.

## Tabelle responsive
Le tabelle funzionano molto bene su schermi ampi, ma possono creare problemi su smartphone e tablet quando il numero di colonne è elevato.

Ad esempio:

| ID | Nome | Cognome | Email | Telefono | Città |
|----|-------|----------|--------|----------|--------|

Una tabella di questo tipo potrebbe non entrare completamente nello schermo di uno smartphone.
Per questo motivo le applicazioni moderne adottano diverse strategie:
- scorrimento orizzontale della tabella
- riduzione del numero di colonne visualizzate
- trasformazione della tabella in elementi adattati ai dispositivi mobili


---
### Da ricordare




---
# References
 [HTML tables - MDN](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics)
 
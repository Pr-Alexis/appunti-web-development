202612111612

Status: complete
Tags: [[LIMEC01.01 - HTML]]

# Struttura di un documento HTML

Ogni pagina web è contenuta all'interno di un documento HTML. Sebbene il contenuto possa variare da pagina a pagina, la struttura di base rimane pressoché invariata.
Comprendere questa struttura è fondamentale perché rappresenta il punto di partenza di qualsiasi progetto web.

## Struttura minima di una pagina HTML
```html

<!DOCTYPE html>

<html>
	<head>
	    <meta charset="UTF-8">
	    <title>La mia pagina</title>
	</head>
	<body>
	    <h1>Ciao Mondo!</h1>
	</body>
</html>

```

## <!DOCTYPE html>
La dichiarazione `<!DOCTYPE html>` indica al browser che il documento utilizza la versione moderna di HTML (HTML5).
Deve essere la prima riga del documento.

```html

<!DOCTYPE html>

```

## html
Il tag `html` rappresenta l'elemento principale del documento.
Tutti gli altri elementi della pagina devono trovarsi al suo interno.

```html

<html>

</html>

```

Generalmente contiene due sezioni principali:
- `head`
- `body`

## head

Il tag `head` contiene informazioni sul documento che non vengono visualizzate direttamente all'interno della pagina. Ad esempio:
- Titolo della pagina
- Charset
- Metadati
- Fogli di stile CSS
- Font esterni

Esempio:
```html

<head>
    <title>Corso HTML</title>
</head>

```

## body

Il tag `body` contiene il contenuto effettivamente visualizzato dall'utente. All'interno di questa sezione troveremo:
- Titoli
- Paragrafi
- Tabelle
- Immagini
- Form
- Collegamenti

Esempio:
```html

<body>
    <h1>Corso HTML</h1>
    <p>Benvenuti nel corso.</p>
</body>

```

## Metadati e charset

I metadati forniscono informazioni aggiuntive sul documento.

### Charset
Uno dei metadati più importanti è il charset.

```html
<meta charset="UTF-8">
```

UTF-8 consente di utilizzare correttamente:
- lettere accentate;
- simboli;
- caratteri provenienti da lingue differenti.

### Viewport
Nelle pagine moderne è consigliabile includere anche il seguente meta tag:

```html
<meta
    name="viewport"
    content="width=device-width, initial-scale=1.0">
```

Questo permette al browser di adattare correttamente il layout ai dispositivi mobili.
Il meta viewport è uno degli elementi fondamentali per la realizzazione di pagine responsive.

---
### Da ricordare





---
# References
[MDN HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
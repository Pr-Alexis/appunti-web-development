20261282212

Status: complete
Tags: [[LIMEC01.09 CSS]]

# Rappresentazione dei colori in CSS

CSS mette a disposizione diversi modi per definire i colori. I metodi più utilizzati sono:
- Nome del colore
- RGB
- RGBA
- HEX

## Colori predefiniti
Alcuni colori possono essere indicati direttamente tramite il loro nome.
```css

color: red;

background-color: blue;

border-color: green;

```

Esempi comuni:
```css

red

blue

green

black

white

gray

orange

purple

```

Questo approccio è facile da leggere ma offre un numero limitato di colori.

## RGB
RGB è l'acronimo di:
- Red (Rosso)
- Green (Verde)
- Blue (Blu)

Ogni componente può assumere un valore compreso tra:
```text

0 e 255

```

Sintassi:
```css

color: rgb(255, 0, 0);

```

## RGBA

RGBA funziona come RGB ma aggiunge un quarto parametro chiamato Alpha. L'alpha controlla la trasparenza.
```css

rgba(255, 0, 0, 0.5);

```

Sintassi:
```css

rgba(rosso, verde, blu, alpha)

```

Dove:
```text
0   = completamente trasparente

1   = completamente opaco
```

## HEX

La notazione esadecimale è una delle più utilizzate nello sviluppo web. Sintassi:
```css

#RRGGBB

```

Ogni coppia di caratteri rappresenta una componente RGB.

## Versione abbreviata
Quando le coppie di valori sono uguali è possibile utilizzare una forma abbreviata.

### Esempio
```css

#FFFFFF

```

può essere scritto come:

```css

#FFF

```

## Confronto

Rosso in diversi formati:

```css
red
```

```css
rgb(255, 0, 0)
```

```css
rgba(255, 0, 0, 1)
```

```css
#FF0000
```

Tutti producono lo stesso risultato.

## Quale formato utilizzare?

Non esiste una scelta obbligatoria. In molti progetti moderni si utilizzano:
- HEX per i colori principali dell'interfaccia
- RGBA quando è necessaria la trasparenza
- RGB per esempi e test rapidi

### Esempio reale

```css

body {
    background-color: #F5F5F5;
}

.card {
    background-color: #FFFFFF;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}

```

---
# References
[Coloro picker](https://coolors.co/)
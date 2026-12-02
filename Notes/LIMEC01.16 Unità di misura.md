20261222312

Status:  complete
Tags: [[LIMEC01.09 CSS]]

# # Unità di misura in CSS

CSS utilizza diverse unità di misura per definire dimensioni, spaziature e layout.
Alcune unità fanno riferimento a dimensioni fisse, mentre altre si adattano alle caratteristiche del dispositivo o dell'elemento che le contiene.

## Pixel (px)
Il pixel è l'unità di misura più utilizzata e rappresenta una dimensione fissa.
```css

p {
    font-size: 16px;
}

```

```css

.box {
    width: 300px;
}

```

I pixel sono semplici e prevedibili, ma non si adattano automaticamente alle dimensioni dello schermo.

## Percentuale (%)

La percentuale rappresenta una dimensione relativa rispetto all'elemento contenitore.
```css

.box {
    width: 50%;
}

```

Se il contenitore ha una larghezza di 1000 pixel, l'elemento occuperà 500 pixel.

### Esempio
```css

.container {
    width: 1000px;
}

.box {
    width: 50%;
}

```

```text
Container = 1000px
Box = 500px
```

Le percentuali sono molto utilizzate nei layout responsive.

## Root EM (rem)
L'unità `rem` è relativa alla dimensione del font dell'elemento radice (`html`).
Per impostazione predefinita:
```css
1rem = 16px
```

Esempi:
```css

font-size: 1rem;

font-size: 2rem;

```

Utilizzare `rem` permette di creare interfacce più flessibili e facilmente scalabili.

### Esempio
```css

h1 {
    font-size: 2rem;
}

```

Con una dimensione base di 16px:
```text
2rem = 32px
```

## Viewport Width (vw)
L'unità `vw` rappresenta una percentuale della larghezza della finestra del browser.
```text

100vw = larghezza completa della finestra
50vw = metà della larghezza della finestra

```

Esempio:
```css

.hero {

    width: 100vw;

}

```

Su uno schermo largo 1200 pixel:
```text
100vw = 1200px
50vw = 600px
```

## Viewport Height (vh)
L'unità `vh` rappresenta una percentuale dell'altezza della finestra del browser.
```text
100vh = altezza completa della finestr
50vh = metà dell'altezza della finestra
```

Esempio:

```css

.hero {
    height: 100vh
}

```

Questa tecnica viene spesso utilizzata per creare sezioni che occupano l'intera altezza dello schermo.

## Confronto tra le principali unità

| Unità | Relativa a                |
| ----- | ------------------------- |
| `px`  | Dimensione fissa          |
| `%`   | Elemento contenitore      |
| `rem` | Font dell'elemento radice |
| `vw`  | Larghezza del viewport    |
| `vh`  | Altezza del viewport      |

## Quale unità utilizzare?
Una possibile regola pratica è:
- `px` per bordi e dimensioni molto specifiche;
- `rem` per tipografia e spaziature;
- `%` per elementi che devono adattarsi al contenitore;
- `vw` e `vh` per sezioni che devono adattarsi alle dimensioni dello schermo.
Non esiste una soluzione valida per ogni situazione; la scelta dipende dal tipo di layout che si desidera realizzare.


---
### Da ricordare





---
# References
[Unità di misura](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Values_and_units)
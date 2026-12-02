20261222212

Status: complete
Tags: [[LIMEC01.09 CSS]]

## Box Sizing
Per impostazione predefinita il browser considera la proprietà `width` come la larghezza del solo contenuto.
```css

.box {

    width: 300px;
    padding: 20px;
    border: 5px solid black;

}

```

La larghezza finale dell'elemento sarà maggiore di 300 pixel, poiché verranno aggiunti padding e bordo.
Per evitare questo comportamento è possibile utilizzare:
```css

.box {
    box-sizing: border-box;
}

```

Con `border-box` la larghezza e l'altezza dichiarate comprendono anche padding e bordo.
```css

.box {
    width: 300px;
    padding: 20px;
    border: 5px solid black;
    box-sizing: border-box;
}

```

La larghezza finale dell'elemento rimarrà pari a 300 pixel.

### Buona pratica
Molti sviluppatori applicano questa regola a tutti gli elementi del documento:
```css

* {

    box-sizing: border-box;

}

```

In questo modo il calcolo delle dimensioni risulta più prevedibile e semplice da gestire.


---
### Da ricordare






---
# References
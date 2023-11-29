## Code Conventies

1. Remove trailing white spaces

Geen onnodige spaties achterlaten!

✅
```html
<p>Wel goed!</p>
```
❌
```html
<p>Niet goed </p>
```

2. Class naming

Gebruik specifieke of generieke class names.

✅
```html
.gallery {}
.login {}
.aux {}
.alt {}
```
❌
```html
.hi {}
.hi2 {}
.random {}
.lol {}
```

3. Two space indents

gebruik 2 spaces. Geen tab!

✅
```html
<header>
  <p>Goed zo!</p>
</header>
```
❌
```html
<header>
      <p>Goed zo!</p>
</header>
```

CSS nesten

Bij css nesten kan je ervoor zorgen dat je in een keer een heel deel van je css kan 'collapsen' hier een voorbeeld:
```CSS
.marketplace { 
  & {
    display: flex;
    justify-content: center;
    align-items: center;
  }

  & h3 {
    font-family: var(--main-font);
    font-weight: lighter;
  }
}
```
In dit stukje is te zien dat de h3 in de class 'marketplace' is genest. Dit maakt het overzichtelijker en je treedt minder in herhaling op. Anders zou je telkens weer '.marketplace' moeten opschrijven en nu hoeft dat niet. Ook zit de 'h3' in de '.marketplace' waardoor je met een klik op de knop de hele css van '.marketplace' dicht kan klappen.

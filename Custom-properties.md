# DRY
 Het css bestand is volgens het principe 'Dry' en nu erg overzichtelijk zonder terugkomende elementen. 
```css
:root {
  --charcoal: #282a35;
  --light-green: #d9eee1;
  --light-rose: #f3ecea;
  --light-blue: #96d4d4;
  --magenta-donker: #B9005F;
  --magenata-licht: #E30059;
  --body-color: #eeeeee;
  --magenata-licht: #E30059;
  --licht-grijs: #DDDDDD;
  --turkoois: #25AE93;
  --grijs: #444444;
  --cyaan: #46BECD;
  --blauw: #606EB3;
  --bruin: #6A4955;
  --zand: #C9B5B2;
  --geel: #FFD05F;
  --zwart: #000;
  --wit: #FFF;
}
```css
Ik heb hier de custom properties in mijn CSS gebruikt:

https://github.com/amirdev98/fix-the-flow-interactive-website/blob/main/styles/styles.css#L5-L24

# Media Queries

```css
@media screen and (max-width: 850px)
  nav {
    flex-direction: column;
    height: auto;
    padding: 1em 0;
  }

}
```css
Ik ga elke week een idee van de [FDND concept roulette](https://conceptroulette.fdnd.nl/) maken en dit proces hieronder documenteren.
- [Week 1](https://github.com/kosterm14/back-to-static-creative-coding/wiki#week-1)
- [Week 2](https://github.com/kosterm14/back-to-static-creative-coding/wiki#week-2)
- [Week 3](https://github.com/kosterm14/back-to-static-creative-coding/wiki#week-3)

# Week 1

## Idee 1 - Een over the top cursor effect

### `Pretty` `maximalist` `cursor effect`

Ik kreeg meteen het idee om de [library](https://github.com/malik-tillman/Fluid-JS) te gebruiken die Justus ons heeft laten zien tijdens een college.  Ik heb hieronder een video van hoe dit effect eruit ziet.

De website waarop ik dit getest heb is [hier](https://paveldogreat.github.io/WebGL-Fluid-Simulation/) te vinden.

https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/15d970ce-fe8b-4b1c-88c9-d57900edddd5

Dit is het perfecte voorbeeld voor mij. Het is mooi, over the top, en het is bestuurbaar met de cursor. Perfect dus! Ik heb geprobeerd de library te downloaden maar het lukte me uiteindelijk niet deze werkend te krijgen.

Ik vond een [alternatief](https://github.com/mharrys/fluids-2d) maar deze was helemaal niet zo over the top als ik zou willen. Ik koos er dus voor deze niet te gebruiken en een nieuwe prompt te nemen op de roulette.

De website waarop ik deze getest heb is [hier](https://www.csc.kth.se/~mathar/fluids-2d/) te vinden.

https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/772babfc-0062-487a-b2f4-f4dae67a1e3f

## Idee 2 - Een hexagon page transition

### `Insane` `blurs and gradients` `page-transition`

Ik had meteen een idee voor deze prompt, Ik ik heb deze snel uitgewerkt in een Figma prototype om het zo beter te visualiseren. Het lukte me uiteindelijk jammer genoeg niet om dit idee werkelijkheid te maken. 

Het idee was dat er een hexagon grid spawnde om de knop heen die je ingedrukt had. Dit lege grid zou daarna ingevuld worden vanuit het midden. Het midden is de positie van de knop die je ingedrukt hebt. De kleur zou zich ook aanpassen aan de ingedrukte knop. Zodra dit grid gevuld was zou het proces reversen (van buiten naar binnen) en dan bevind je je op de andere pagina als het grid weer leeg is.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/c0d63ec3-9af2-4830-a443-c0e5badf4d2b)

https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/44f620b7-867c-4e29-b2c1-13af33e2e588

Ik koos er toen voor om te gaan voor een loading screen in plaats van een echte page-transition. Ik heb hier een snel ontwerp voor gemaakt.

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/cf7d95a4-8018-46be-bc37-06036286bddd" width= 50%>

Het idee is dat het ding in het midden het Visual Thinking logo is. Ik heb ervoor gekozen de letters eruit te laten omdat ik het minimalistisch wou laten.

Ik heb na wat googlen [dit codepen voorbeeld](https://codepen.io/uiswarup/pen/ExjZrdQ) gebruikt als inspiratie om de hexagons te krijgen.

### Resultaat

https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/5afce62a-4c80-4286-af8c-1c50567904b2

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/b9b5e2c9-c224-47ef-acef-63236b752714" width= 50%>

```css
background: radial-gradient(circle, transparent, var(--vtDarkBlue) 40%);
background: radial-gradient(circle, transparent, var(--vtYellow) 90%);

@keyframes blur {
        0% {
            opacity: 75%;
        }

        25% {
            opacity: 100%;
        }

        50% {
            opacity: 75%;
        }

        100% {
            opacity: 0%;
        }
    }
```
Ik heb radial-gradients gebruikt om een soort effect te creëren waardoor er een illusie komt die ervoor zorgt dat het lijkt alsof er diepte is in het midden van het scherm. Zo let de gebruiker meer op het Visual Thinking logo in het midden.

Ik heb hiernaast een animatie gebruikt doormiddel van keyframes die ervoor zorgt dat de loading screen langzaam weg blurred om zo de echte content te tonen.
### Web Storage API

```svelte
<script>
    import { onMount } from 'svelte';

    let loading = true;

    onMount(() => {
        if (sessionStorage.getItem('alreadyLoaded')) {
            loading = false;
        } else {
            sessionStorage.setItem('alreadyLoaded', 'true');
            setTimeout(() => {
                loading = false;
            }, 3000);
        }
    });
</script>
```

Ik heb gebruik gemaakt van de [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) om de data van de huidige sessie op te slaan. Zo kan ik ervoor zorgen dat de loading screen alleen de eerste keer dat de pagina geladen wordt getoond wordt en niet bij elke refresh van de home page.

Ik heb hiervoor sessionStorage gebruikt. sessionStorage werkt een beetje als cookies, het maakt een storage area die de data van de huidige sessie bewaart. Deze data wordt bewaart tot de tab gesloten wordt.

Je hebt ook localStorage, dit doet hetzelfde maar bewaart het zelfs als de tab gesloten wordt. Het voordeel van deze is dat deze een veel grotere storage heeft dan sessionStorage.

### Presentaties
- 06/12

We hebben vandaag onze voortgang van de creative coding opdracht aan elkaar laten zien in een groepje maar ik had nog niet echt iets om te laten zien.

- 08/12

Ik heb vandaag een code/design review gehad met wat eerstejaars en hier [issues op mijn pagina](https://github.com/kosterm14/back-to-static-creative-coding/issues) van gekregen en ook heb ik wat [issues aan hun gegeven](https://github.com/lisagjh/fix-the-flow-interactive-website/issues/6).

### Verbeterpunten
1. Hoewel ik gebruik heb gemaakt van het blurs and gradients en page-transition gedeelte van de prompt, is het niet echt insane geworden.
2. Ik gebruik nu een onMount delay van 3000ms voor mijn loadingscreen, er wordt niet echt iets geladen dus een loading screen is niet eens echt nodig.

# Week 2

## Idee - Paint splash black hole toggle

### `Gravitational` `abstract gradient` `toggle`

Ik heb een snel Figma ontwerp gemaakt om mijn idee wat beter te visualiseren.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/458c9c87-94fc-429b-8128-033150a844f3)

Het idee is dus dat je de toggle drukt, er komt dan een abstracte gradient paint splash die de achtergrond vult. Na een tijdje komt er een gravitational black hole die de pagina opzuigt. Je komt dat in de black hole en eindigt op een nieuwe pagina. 

Ik begon door met behulp van [deze](https://www.youtube.com/watch?v=PNbgkJZWPmo&ab_channel=CodeInstinct) tutorial een paint splash te maken als de switch is aangeklikt.

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/5134b9d2-9d25-416e-98f0-38a787963978" width= 50%>

```css
    img {
        -webkit-mask-image: url("assets/mask.png");
        mask-image: url("assets/mask.png");
        -webkit-mask-repeat: no-repeat;
        mask-repeat: no-repeat;
        -webkit-mask-size: 95%;
        mask-size: 95%;
        -webkit-mask-position: 50px, 0px;
        mask-position: 50px 0px;
    }
```
Ik kwam er toen achter dat dit non standard property's zijn en dat ik ze eigenlijk niet moest gebruiken.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/0f4bd938-b96e-4280-9b02-bfbbfa637c85)

Ik heb toen met behulp van [dit voorbeeld](https://codepen.io/alvaromontoro/pen/abGMZbz) en [repeating-conic-gradients](https://developer.mozilla.org/en-US/docs/Web/CSS/gradient/repeating-conic-gradient) een nieuw idee bedacht voor een abstract gradient

```css
.splash {
        background:
            repeating-conic-gradient(var(--color-purple) 0 1%, #0000 0 11%),
            repeating-conic-gradient(#0000 0 7%, var(--color-cyan) 0 9%) 50% /
                100% 500%,
            repeating-conic-gradient(#0000 0 5%, var(--color-gold) 0 7%) 50% /
                500% 800%;
        animation: ripple 5s infinite;
        mix-blend-mode: color-burn;
    }
```

Ik heb hiernaast gebruik gemaakt van [mix-blend-mode: color burn](https://developer.mozilla.org/en-US/docs/Web/CSS/blend-mode#color-burn) met als inspiratie stefan's website van vorige week

Dit heb ik met een css animatie laten bewegen

```css
@keyframes ripple {
        0%,
        100% {
            transform: scale(1.5) rotate(0deg);
        }
        10%,
        90% {
            transform: scale(0.8) rotate(-36deg);
        }
        20%,
        80% {
            transform: scale(0.6) rotate(-72deg);
        }
        30%,
        70% {
            transform: scale(0.4) rotate(-108deg);
        }
        40%,
        60% {
            transform: scale(0.2) rotate(-144deg);
        }
    }
```

Ik heb een blackhole gemaakt met een `radial-gradient` en deze met css animaties geanimeerd.

```css
background: radial-gradient(
            circle,
            rgba(0, 0, 0, 1) 70%,
            rgba(0, 0, 0, 0.7) 80%,
            rgba(0, 0, 0, 0.5) 85%,
            rgba(0, 0, 0, 0.3) 90%,
            transparent 100%
        );
```

```css
@keyframes blackHole {
        0% {
            transform: translate(-50%, -50%) scale(0);
        }
        33% {
            transform: translate(-50%, -50%) scale(0.3);
        }
        66% {
            transform: translate(-10%, -10%) scale(0.6);
        }
        100% {
            transform: translate(-50%, -50%) scale(1);
        }
    }

@keyframes swirl {
        0%,
        100% {
            transform: rotate(0deg);
        }
        50% {
            transform: rotate(360deg);
        }
    }
```
## Toegankelijkheid

### Mobile
<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/11f61aa2-1a25-4677-9209-752523b4463f" width= 20%>
<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/4b8f83cb-a744-4a92-ab91-d61159a7b51d" width= 50%>
<br>
<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/fd8c88c0-fae0-4045-a944-4a7024a75c1a" width= 20%>
<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/51c4417a-0548-4cac-9f72-4a56078e8e16" width= 50%>

### Reduced motion
Mijn pagina zit vol met animaties en bewegende kleuren. Ik heb hierdoor gekozen gebruik te maken van [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) om een css animatie te veranderen en `animation: none` en `transition: none` toe te voegen.

```css
@media (prefers-reduced-motion: reduce) {
        .splash,
        .splash2,
        .splash3,
        .splash4 {
            animation: none;
        }
        .slider.round,
        .slider.round:before {
            -webkit-transition: none;
            transition: none;
        }
        @keyframes blackHole {
            0%,
            100% {
                transform: translate(-50%, -50%) scale(1);
            }
        }
    }
```

### Tabben
De hele website is bruikbaar zonder een muis. Ik heb dit gedaan door een `input: focus` toe te voegen aan mijn slider als feedback voor de gebruiker. Ook kun je de pagina resetten door op r te klikken op je toetsenbord.

```js
onMount(() => {
        const handleKeyDown = (event) => {
            if (event.key === "r") {
                color = false;
                blackHole = false;
            }
        };
```

```css
input:focus + .slider {
        box-shadow: 0 0 10px #2196f3;
    }
```

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/a986ed49-8644-4433-bf01-29a6f9a6965d)
![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/adcd8505-5d63-40b2-b7af-fd82a40838d9)

## Best practices/Code conventies

### DRY
```css
    .splash,
    .splash2,
    .splash3,
    .splash4 {
        width: 100%;
        height: 100%;

        background: radial-gradient(var(--color-pink) 22%, #0000 0),
            linear-gradient(to right, var(--color-green), var(--color-orange));
        background-repeat: no-repeat;
        filter: blur(20px) contrast(50);
        box-shadow: 0 0 0 50px var(--color-white);
        position: absolute;
        z-index: 0;
        align-items: center;

        mix-blend-mode: color-burn;
        animation-timing-function: ease-in-out;
    }
```
Ik heb herhalende waarden gecombineerd in mijn css om mezelf zo niet te hoeven repeaten.

### Custom properties
```css
:root {
        --color-pink: #ee82ee;
        --color-green: #00ff1a;
        --color-orange: #feb47b;
        --color-purple: #ff00ff;
        --color-cyan: #00ffff;
        --color-gold: #ffd700;
        --color-light-green: #adff2f;
        --color-red-orange: #ff4500;
        --color-dodger-blue: #1e90ff;
        --color-deep-pink: #ff1493;
        --color-deep-sky-blue: #00bfff;
        --color-tomato: #ff6347;
        --color-chartreuse: #7fff00;
        --color-dark-orange: #ff8c00;
        --color-indigo: #4b0082;
        --color-white: #fff;
        --color-light-grey: #ccc;
        --color-blue: #2196f3;
        --color-black: rgba(0, 0, 0, 1);
        --color-black-70: rgba(0, 0, 0, 0.7);
        --color-black-50: rgba(0, 0, 0, 0.5);
        --color-black-30: rgba(0, 0, 0, 0.3);
    }
```
Om mezelf niet te hoeven herhalen heb ik de kleuren ook in custom properties gezet.

### Code refactoring
```html
<body role="application" on:mousemove={handleMouseMove}>
    <div id="container">
        <label class="switch">
            <input type="checkbox" on:click={handleClick} />
            <span class="slider round"></span>
        </label>

        {#if color}
            <div class="splash"></div>
            <div class="splash2"></div>
            <div class="splash3"></div>
            <div class="splash4"></div>
        {/if}

        {#if blackHole}
            <div class="blackHole"></div>
            {#each stars as star (star.id)}
                <div
                    class="star"
                    style="top: {star.top}%; left: {star.left}%; width: {star.size}px; height: {star.size}px"
                ></div>
            {/each}
        {/if}
    </div>
</body>
```
Ik heb consistente indentaties in mijn code om het zo leesbaar mogelijk te houden.

## W3C Validator
### HTML
![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/e73e76ab-fb7c-4d2a-a1fd-de7160218307)
![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/df530322-26a1-483f-8b4d-284044cdd298)
![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/9fe81ebc-722b-46bd-b69d-d8783e172b1e)

### CSS
<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/a6dc4292-ac56-4587-befe-ec5cdb1fbf1e" width= "100%">

### JS
<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/a9928e6f-32d4-480c-b0f3-b882783319cf" width= "50%">

# Week 3

## Idee 1 - Grayscale mystical tiles

### `Sad` `mystic` `mosaic layout`

Ik heb om mijn mosaic layout te kunnen maken [een tutorial](https://medium.com/@axel/mosaic-layouts-with-css-grid-d13f4e3ed2ae) gevonden waarmee ik makkelijk tile's kan maken in de mosaic layout.

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/e8da90a7-e87c-4186-972a-546877875639" width= 50%>

In het voorbeeld hierboven wat ik gemaakt heb met behulp van de tutorial is zien dat de eerste tile 4 columns inneemt en 2 rows (4 breed 2 hoog). De tweede en derde tile nemen beiden 2 colums in (2 breed). Omdat de eerste tile al 2 hoog is zullen deze twee dus ook twee hoog zijn tenzij anders aangegeven.

```html
<div class="container">
    <div class="tile">
        <img src="http://via.placeholder.com/800x600/C72B41/800834" alt=""/>
    </div>
    <div class="tile">
        <img src="http://via.placeholder.com/800x600/C72B41/800834" alt=""/>
    </div>
    <div class="tile">
        <img src="http://via.placeholder.com/800x600/C72B41/800834" alt=""/>
    </div>
</div>
```

```css
    .container {
        display: grid;
        grid-template-columns: repeat(6, 1fr);
        grid-gap: 1rem;
    }

    .tile:nth-child(1) {
        grid-column: span 4;
        grid-row: span 2;
    }

    .tile:nth-child(2),
    .tile:nth-child(3) {
        grid-column: span 2;
    }
```

Hiermee is het dus makkelijk om een eigen design te maken.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/2ce98918-2a84-4ee7-9480-189a0ba47f8d)

Mijn plan was dus om een soort cirkel mosaic layout te maken waarin de tile's allemaal apart animeren. Ik zou proberen puzzle pieces te gebruiken en dan zou alles in elkaar klikken enzo. Ik dacht er toen aan om in plaats van tile's, hexagons te gebruiken omdat ik die wel mooi vond en toch al steeds hexagons gebruikte bij Visual Thinking.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/a1e32324-3b8d-4c45-8107-1d36c8e7008e)

Ik had een design gemaakt en deze in grijze tinten gemaakt om het sad te houden maar het werd uiteindelijk saai in plaats van sad. Ook ben ik niet zon grootte fan van het ontwerp. Omdat ik eigenlijk wel kleur wil gaan gebruiken besloot ik gewoon het hele idee weg te gooien en opnieuw te draaien in de roulette.

## Idee 2 - 50's Bar retro vibe

### `Syzygal` `retro line art` `mosaic layout`

Oke dus ik kreeg syzygal retro line art carousel maar ik wil eigenlijk mosaic layout nog een kans geven dus ik heb die gewoon zelf toegevoegd.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/9cc16bc5-adb6-4f3e-baad-0f9de9774b60)

Ik begon met het maken van een ontwerp. Ik probeerde het een retro gevoel te geven dat past bij de retro line art. Ook heb ik de zon, de aarde en de maan in vinyls gezet omdat syzygal te maken heeft met de posities van die drie planeten. Dit vinyl idee kwam van Ivar, ik had eerst planeten daar staan maar hij gaf aan dat vinyl's beter zouden passen bij de rest van de pagina. Het plan is om de vinyl's en de auto te animeren. Ook wil ik de line art animeren onMount.

### Mosaic Layout
Ik heb gebruik gemaakt van [deze tutorial](https://medium.com/@axel/mosaic-layouts-with-css-grid-d13f4e3ed2ae) om mijn mosaic layout te realiseren. Voor een betere uitleg zie: [Idee 1](https://github.com/kosterm14/back-to-static-creative-coding/wiki#idee-1---grayscale-mystical-tiles)

```js
<script>
    let tiles = Array(10);
</script>
```

```svelte
<main>
    <img src="assets/retrogirl.png" alt="" />
    <section class="container">
        {#each tiles as tile}
            <section class="tile"></section>
        {/each}
    </section>
</main>
```

Ik heb er een array van gemaakt zodat ik niet 10 keer een tile hoefte aan te maken. Ik geef hieronder de posities van de tiles aan zoals in het voorbeeld in [Idee 1](https://github.com/kosterm14/back-to-static-creative-coding/wiki#idee-1---grayscale-mystical-tiles)

```css
.container {
        display: grid;
        grid-template-columns: repeat(10, 1fr);
        grid-template-rows: repeat(5, 1fr);
        grid-gap: 1rem;
    
        border-radius: 2rem;
        border: 20px solid var(--color-lineRed);
        background: var(--color-lineOrange);
    }

.tile {
        border-radius: 2rem;
        border: 3px solid var(--color-linePurple);
        background: var(--color-background);
    }

.tile:nth-child(1) {
        grid-column: span 4;
        grid-row: span 2;
    }

    .tile:nth-child(2) {
        grid-column: span 4;
        grid-row: span 4;
    }

    .tile:nth-child(3) {
        grid-column: span 2;
        grid-row: span 2;
    }

    .tile:nth-child(4) {
        grid-column: span 2;
        grid-row: span 1;
    }

    .tile:nth-child(5) {
        grid-column: span 2;
        grid-row: span 1;
    }

    .tile:nth-child(6) {
        grid-column: span 2;
        grid-row: span 1;
    }

    .tile:nth-child(7) {
        grid-column: span 4;
        grid-row: span 3;
    }

    .tile:nth-child(8) {
        grid-column: span 2;
        grid-row: span 1;
    }

    .tile:nth-child(9) {
        grid-column: span 2;
        grid-row: span 2;
    }

    .tile:nth-child(10) {
        grid-column: span 4;
        grid-row: span 2;
    }
```
Resultaat: 

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/1b26df0d-81af-4bf9-871a-912cfb2aeb15" width= 50%>

### SVG Paths
Ik heb de retro art lijnen gemaakt door een svg path te gebruiken. Ik kwam op dit idee omdat Justus tijdens een les een keer had gezegd dat je svg paden zelf kon schrijven en dit was me bijgebleven.

```html
 <svg height="15" xmlns="http://www.w3.org/2000/svg">
      <path
         d="M0 0 L1500 0"
         stroke="var(--color-linePurple)"
         stroke-width="20"
         fill="transparent"
      />
 </svg>
```

Met de bovenstaande code geef ik aan dat er eerst naar 0x, 0y moet worden gegaan (M = Move to), hierna moet er een lijn getrokken worden van de startpositie (in dit geval dus 0x, 0y) naar de aangegeven eindpositie van 1500x, 0y (L =  Line to).

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/dda63e94-0785-4d5f-be03-d3b0beb51651)

Hiermee teken je een lijn in je aangegeven stroke-width, kleur en height.

Ik heb hiermee alle lijnen unieke posities gegeven en creëer zo de retro line art.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/00d33524-09c4-4655-af66-c0e1db19f287)

Hier kwam ik op het probleem van het curven van de lijnen. Dit is ingewikkelder dan je zou denken en koste me erg veel tijd. Ik heb gebruik gemaakt van de [W3S svg path docs](https://www.w3schools.com/graphics/svg_path.asp) en de [MDN web svg curve commands docs](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#curve_commands) om een basic understanding te krijgen van hoe ik dit aan moet pakken.

Ik kwam erachter dat ik gebruik moest maken van een Q (Quadratic bézier curve). Hieronder is een uitleg van W3S:

> Bézier curves are used to model smooth curves that can be scaled indefinitely. Generally, the user selects two endpoints and one or two control points. A Bézier curve with one control point is called a quadratic Bézier curve and the kind with two control points is called cubic.
The following example creates a quadratic Bézier curve, where A and C are the start and end points, B is the control point:

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/c9742cdf-87aa-43bc-99c7-90fb65e2ad34" width= 30%>

Je geeft aan waar de lijn begint (punt A), waar de lijn eindigt (punt C) en je geeft aan hoe de lijn moet curven (punt B).

Ik heb mijn idee daarna uitgeschreven in een [svg path visualizer](https://svg-path-visualizer.netlify.app/#M1300%200%20Q%201350%2035%2C%201300%2070)

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/5b00723a-df6a-436b-aa6d-e9941fb82e98" width= 70%>

Hier krijg je een visualisatie van je curve met een uitleg van wat je code doet.

`M1300 0 Q 1350 35, 1300 70`

Move to 1300x 0y want dit is de eindpositie van de rechte lijn en dus de startpositie van de curve. 1300x 70y is het eindpunt. Dus startpunt: 1300x 0y, eindpunt: 1300x 70y. De Q geeft aan hoe de lijn moet curven, de curve gaat 50 pixels naar rechts en dus zetten we voor de x positie 1350, de curve is in het midden van de lijn dus neem ik de average van de Y posities. 0+70/2=35.

Zoals je ziet geeft dit ongeveer de curve die ik wou.

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/28812d14-87ff-4d90-90a4-3c38c84550ba" width= 50%>

Ik heb hierna paths geschreven met andere quadratic bézier curve's voor elke lijn.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/2fa0ba72-a663-4d06-ae53-2f998e657e9e)

Het is uiteindelijk gelukt maar dit ziet er naar mijn gevoel best lelijk uit.

Ik stelde mezelf de vraag, kan het niet anders? Ik was zo lang bezig met quadratic bézier curve's en nu het eindelijk gelukt is ben ik er niet eens blij mee. Waarom gebruik ik eigenlijk geen normale bezier curve (C) in plaats van de Q? Ik kon geen antwoord vinden op deze vraag. Ik gebruikte Q alleen omdat ik hem eerst vond, misschien was C wel precies wat ik nodig had. Maar 1 manier om hier achter te komen.

Ik herschreef mijn Q curve in een C formaat in de [svg path visualizer](https://svg-path-visualizer.netlify.app/#M1300%2C0%20C%201350%2C0%201350%2C70%201300%2C70) en kwam zo op een nieuwe path `M1300,0 C 1350,0 1350,70 1300,70`

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/0e8bc9bb-602a-442c-94a4-144f1d9e864b" width= 70%>

Ik herschreef met dit nieuwe path als basis mijn quadratic bezier curves naar bezier curves.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/9e4ec5db-17e1-4611-a599-94df11974309)

Precies wat ik wou!

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/d752b5c4-dc68-4381-ba02-0c84933a540f)

Nu de moeilijkste curve nog

Omdat deze curve wat complexer is heb ik er nu wel voor gekozen een quadratic bezier curve te gebruiken

Zoals altijd begon ik door hem in de [svg path visualizer](https://svg-path-visualizer.netlify.app/#M170%2C10%20Q10%2C10%2010%2C170) te maken.

<img src= "https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/219cf80b-2bc2-48cb-ac50-48ec31f0b83c" width= 70%>

Na zoveel trial en error weet ik ook echt wat ik doe nu, ik kan nu redelijk makkelijk Q en C curves schrijven.

Ik schreef ze hierna uit in code.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/bbf59255-0f33-4ccb-84c2-ebbdbf897d5f)

### Optimalisatie

Ik heb op dit moment mijn lijnen in 5 secties gemaakt met 5 lijnen in elke sectie. Dit zorgt ervoor dat ik 25 svg's heb die de lijnen tekenen.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/60a45c5d-830c-45bd-bb8f-bb8d83cf94e1)

Ik ga proberen dit te doen met 5 lange svg paths die de hele lijn bevatten (1 voor elke kleur).

Ik begon eerst door dit te maken in de [svg path visualizer](https://svg-path-visualizer.netlify.app/#M0%200%20L1500%200%20C%201600%2C0%201600%2C168%201500%2C168%20L400%20168%20Q100%2C170%20100%2C500%20L100%2C%201000)

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/d9d1f682-7b2f-40c4-8e1f-ad5789fd1f0c)

Ik kwam hiermee op deze path

`M0 0 L1500 0 C 1600,0 1600,168 1500,168 L400 168 Q100,170 100,500 L100, 1000`

Ik heb hiermee 5 lange lijnen getekent in mijn code, 1 per kleur (ipv 25 korte wat ik eerst had)

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/c12c16b8-83dc-481c-80f0-1f4d1b3c2257)

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1700 1100">
            <path
                d="M0 50 L1500 50 C 1700,50 1700,318 1500,318 L400 318 Q195,310 200,550 L200, 1000"
                stroke="var(--color-linePurple)"
                stroke-width="15"
                fill="transparent"
            />
            <path
                d="M0 70 L1500 70 C 1673,70 1673,298 1500,298 L400 298 Q180,290 180,530 L180, 1000"
                stroke="var(--color-lineGreen)"
                stroke-width="15"
                fill="transparent"
            />
            <path
                d="M0 90 L1500 90 C 1646,90 1646,278 1500,278 L400 278 Q160,275 160,510 L160, 1000"
                stroke="var(--color-lineYellow)"
                stroke-width="15"
                fill="transparent"
            />
            <path
                d="M0 110 L1500 110 C 1619,110 1619,258 1500,258 L400 258 Q140,260 140,490 L140, 1000"
                stroke="var(--color-lineOrange)"
                stroke-width="15"
                fill="transparent"
            />
            <path
                d="M0 130 L1500 130 C 1592,130 1592,238 1500,238 L400 238 Q125,245 120,470 L120, 1000"
                stroke="var(--color-lineRed)"
                stroke-width="15"
                fill="transparent"
            />
        </svg>
```

Ik heb hieronder nog een keer duidelijk proberen te maken wat het pad precies tekent.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/2e087040-0ca6-4498-8788-64e3f2ac552e)

### Car animation

Ik probeerde eerst de auto te laten animeren doormiddel van css animaties.

``` css
@keyframes skrrt {
    0% {
        transform: translateX(0) translateY(0) rotate(0);
    }
    70% {
        transform: translateX(-380%) translateY(0) rotate(0);
    }
    72% {
        transform: translateX(-382%) translateY(2%) rotate(-18deg);
    }
    74% {
        transform: translateX(-384%) translateY(4%) rotate(-36deg);
    }
    76% {
        transform: translateX(-386%) translateY(6%) rotate(-54deg);
    }
    78% {
        transform: translateX(-388%) translateY(8%) rotate(-72deg);
    }
    80% {
        transform: translateX(-390%) translateY(10%) rotate(-90deg);
    }
    100% {
        transform: translateX(-390%) translateY(30%) rotate(-90deg);
    }
}
```

Maar om een smooth animation te krijgen kwam ik al snel op heel veel keyframes en het was toen nog heel choppy. Ik zat toen te denken, dit kan vast wel anders.

Ik kwam toen op [animateMotion](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/animateMotion). Hiermee kon ik een image een svg path laten volgen. Perfect voor dit dus aangezien ik al helemaal svg paths heb uitgeschreven.

```html
        <path id="racePath"
            class="animatePurple"
            d="M0 50 L1500 50 C 1700,50 1700,318 1500,318 L400 318 Q195,310 200,550 L200, 1000"
            stroke="var(--color-linePurple)"
            stroke-width="15"
            fill="transparent"
        />

        <image
            href="assets/car2.svg"
            id="raceCar"
            x="70"
            y="-80"
            height="100px"
            width="100px"
         >
            <animateMotion
                xlink:href="#raceCar"
                dur="10s"
                repeatCount="indefinite"
                rotate="auto"
            >
                <mpath xlink:href="#racePath" />
            </animateMotion>
        </image>
```

Ik heb hierboven dus een animateMotion gezet op de paarse lijn. Je moet in een animateMotion ook een path aangeven om te volgen maar als je al een existing path hebt, in dit geval de paarse lijn, kun je mpath gebruiken om daar naar te verwijzen. Met het mpath element verwijs ik naar de id= "racepath" van de path om zo aan te geven dat ze bij elkaar horen. 

Dit is een simpele animatie van 10 seconden die oneindig door blijft gaan waarin de image het aangewezen pad volgt en automatisch meerotate met de curves (in dit geval de quadratic bezier curve en bezier curve).

### Syzygy
Een [Syzygie](https://nl.wikipedia.org/wiki/Syzygie_(astronomie)) is blijkbaar als de maan, aarde en zon op een lijn staan. 

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/4dbc6c36-c58f-4320-a89a-86c297c78132)

Ik heb daarom vinyl's in de kleuren van die planeten gemaakt om de planeten te representeren in de stijl van de rest van de website. Deze geef ik een css animatie zodat ze op een lijn komen te staan en toon hiermee een syzygie.

![image](https://github.com/kosterm14/back-to-static-creative-coding/assets/61830362/d6f18866-17e4-4534-ac41-508bc06dfcc5)

```css
    @keyframes syzygal1 {
        0%, 100% {
            transform: translateX(-30%);
        }
        50% {
            transform: translateX(-300%);
        }
    }

    @keyframes syzygal2 {
        0%, 100% {
            transform: translateX(-10%);
        }
        50% {
            transform: translateX(-150%);
        }
    }

    @keyframes syzygal3 {
        0%, 100% {
            transform: translateX(-10%);
        }
        50% {
            transform: translateX(0%);
        }
    }

    @keyframes move {
        0%, 100% {
            scale: 1;
        }
        50% {
            scale: 1.2;
        }
    }

    .gray {
        animation: syzygal1 9s infinite, move 9s cubic-bezier(0.47, 0, 0.745, 0.715) infinite;
    }

    .orange {
        animation: syzygal2 9s infinite, move 9s cubic-bezier(0.47, 0, 0.745, 0.715) infinite;
    }

    .blue {
        animation: syzygal3 9s infinite, move 9s cubic-bezier(0.47, 0, 0.745, 0.715) infinite;
    }
```

Dit was opzich een beetje een meh idee naar mijn mening, het was gewoon moeilijk iets leuks te bedenken voor dit.

Ik heb het uiteindelijk wat opgeleukt door er een mooie gradient box-shadow aan toe te voegen.

```
        @keyframes vinyl {
        0%,
        100% {
            scale: 1;
            border-radius: 50%;
            box-shadow:
                -5px -5px 5px 0px var(--color-linePurple),
                5px -5px 5px 0px var(--color-lineGreen),
                -5px 5px 5px 0px var(--color-lineYellow),
                5px 5px 5px 0px var(--color-lineOrange),
                -5px -5px 5px 0px var(--color-lineRed);
        }
        50% {
            scale: 1.2;
            border-radius: 50%;
            box-shadow: none;
        }
    }
```

### Jukebox

Ik heb music notes toegevoegd aan de jukebox doormiddel van [deze codepen](https://codepen.io/MaryG/pen/wJMMdw) ik heb deze de kleuren gegeven van de retro line art.

```css
    @keyframes notes {
        0% {
            transform: scale(1) translate(0, 0);
            opacity: 0;
        }
        50% {
            opacity: 1;
            transform: scale(1.5) translate(70%, -90%);
        }
        80% {
            opacity: 1;
            transform: scale(1.5) translate(140%, -180%);
        }
        100% {
            transform: scale(1.5) translate(140%, -180%);
            opacity: 0;
        }
    }
```

Ook heb ik de jukebox een shake animatie gegeven

```
        @keyframes shake {
        0%,
        100% {
            transform: translateX(0) rotate(0);
        }
        10%,
        30%,
        50%,
        70%,
        90% {
            transform: translateX(-20px) rotate(-5deg);
        }
        20%,
        40%,
        60%,
        80% {
            transform: translateX(20px) rotate(5deg);
        }
    }
```
Dit begint met een zware shake en deze shake wordt langzaam en rustiger.

### Performance
Omdat ik zoveel css animaties heb zocht ik naar iets om de performance te verbeteren. Ik kwam toen op [will-change](https://developer.mozilla.org/en-US/docs/Web/CSS/will-change). Zo geef je vooraf aan je browser aan wat je mogelijk gaat veranderen zodat het zich daarop voor kan bereiden.

```css
    .animateGreen,
    .animateYellow,
    .animateOrange,
    .animateRed {
        will-change: stroke-dashoffset, visibility;
    }

    .animatePurple {
        will-change: stroke-dashoffset;
    }

    main,
    .girl1,
    .girl2,
    .blue,
    .orange,
    .gray,
    .jukebox,
    #raceCar,
    .tile,
    .music {
        will-change: visibility, opacity;
    }

    .gray:hover,
    .orange:hover,
    .blue:hover,
    #raceCar:hover,
    .tile:hover {
        will-change: filter;
    }

    .gray,
    .blue,
    .orange {
        will-change: transform, animation-play-state, box-shadow, border-radius;
    }

    .container {
        will-change: box-shadow;
    }

    .noot-1,
    .noot-2,
    .noot-3,
    .noot-4,
    .noot-5 {
        will-change: transform, opacity;
    }

    .noot-1:hover,
    .noot-2:hover,
    .noot-3:hover,
    .noot-4:hover,
    .noot-5:hover {
        will-change: filter, animation-play-state;
    }

    .jukebox {
        will-change: transform;
    }

    .jukebox:hover {
        will-change: filter;
    }
```
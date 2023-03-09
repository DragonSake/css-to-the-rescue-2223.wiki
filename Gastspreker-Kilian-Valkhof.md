# Donderdag 16 februari 2023

## Wie?

Kilian Valkhof is een maker van de Polypane browser.

* Hij is een onderdeel van het electron governance team. 

* Hij heeft in de afgelopen 20 jaar, websites gebouwd.

* Hij houdt van HTML, CSS en JS.

***

### Quote

De wet van de meeste macht: "choose the least powerful language suitable for a given purpose".

***

Als je iets in HTML kan doen, doe het dan ook. Als het kan in CSS, doe het dan in CSS. Kijk daarna pas naar JS.

***

### Quote

"Browser makers are listening and are implementing the stuff we build by hand".

***

## Verschillende HTML en CSS elementen die uitgevonden zijn in de laatste jaren om websites te bouwen zonder JS

### Een label koppelen aan de input/checkbox

```HTML
<label>
    <input type="checbox"/>
    My awesome feature
</label>

<!-- of gebruik een for attribuut op de label -->
```

![image](https://user-images.githubusercontent.com/40611000/224138675-1904e031-02e0-477d-83e1-9d10995c284e.png)

***

### Input elementen stylen

```CSS
input{
    appearance:none; /* Met dit zeg je tegen de browser dat jij de styling regelt */
    position:relative;
    display:inline-block;
    background:lightgray;
    height:1.5rem;
    width:2.7rem;
    verticle-align:middle;
    border-radius:2rem;
    box-shadow: 0 1px 3px #000;
    transition: .25s ease;
```

***

### Focus-visible

```CSS
input:focus-visible{
    /* voor als je gaat tabben. */
}
input::before{
    /* je styling */
}
input:checked::before{
    /* je styling als het gechecked is.  */
}
```

***

### Data list

```HTML
<input list="frameworks"/>
<datalist id="frameworks">
    <option>Bootstrap></option>
    <option>Bootstrap2></option>
    <option>Bootstrap3></option>
</datalist>
```
![image](https://user-images.githubusercontent.com/40611000/224141254-8ba5c871-3743-414d-ac93-c448816738fa.png)

***

Je kan input elementen hebben in een browser die een pre-configured dark mode, dit kan je aanzetten met

```CSS
input{
    color-scheme: dark;
}
```
***

### Page transitions

Scroll-behaviour: smooth zorgt ervoor dat je browser smooth naar een element scrollt.

***

### Accessibility

```CSS
@media( prefers-reduces-motion: no-preference ){
    html{
    scroll-behavior:smooth;
    }
}
```

***

### Scrollen naar een ID met extra ruimte bovenin

```CSS
#myTarget{
    Scroll-margin-top:100px;
    /* Scroll-padding-top:100px; */
}
```

***

### Extra aandacht aan gescrollde element

```CSS
#myTarget:target{
    outline: 1em solid red;
    transition: 1s ease-in-out outline;
}
```

***

### Position sticky is om elementen vast te zetten en responsive te houden

```CSS
.sticky{
    position:sticky;
    top:2em;
}
```

***

### Carousel

Met scroll-snap kan je de browser vertellen waar het moet stoppen

```CSS
.container{
    scroll-snap-type: x mandatory;
}
.item{
    scroll-snap-align: center; /* Scroll-snap-align is een logical property */
}
```

![image](https://user-images.githubusercontent.com/40611000/224143759-2557a577-e0c0-4a72-baad-038aa7328657.png)

Extra demo: youtu.be/34zcWFLCDlc

***

### Masonry layout

```CSS
.container{
    display:grid;
    grid-template-columns:repeat(4, 1fr);
    grid-template-rows: masonry;
}
```

![image](https://user-images.githubusercontent.com/40611000/224144294-a4584637-0953-4add-9ad3-5be462abd19f.png)

***

### Selectmenu (is niet stylebaar)

Selectmenu komt binnenkort uit als preview. (Het kan wel even duren voordat het word geimplementeerd in de meeste browsers).

Dan word ieder onderdeel stylebaar

```CSS
selectmenu::part(button){}
selectmenu::part(listbox){}
selectmenu option){ }
```
***

### Container queries

In plaats van media query heb je container query. Dan kijk je naar de breedte van het element in plaats van het scherm

```CSS
@container(max-width:4em){}
```

***

### The parent selector :has()

```CSS
form:has(#other:checked) #other-text{
    display:block;
}
```

Extra bron: https://polypane.app/where-is-has

***

### Scroll linked animation

Binnenkort kan je een keyframe koppelen aan de positie van ieder scrollbaar element.

Dit is te koppelen met scroll-snap-type.

![image](https://user-images.githubusercontent.com/40611000/224147614-8c244f4e-a932-4b76-9ccc-6f49d7688752.png)

***

### Lazyloading

```HTML
<img src="" alt="" loading="Lazy">
```

***

### Download attribuut (verplicht om het document te downloaden om het te bekijken)

```HTML
<a href="asd.pdf" download></a>
```

***

### Accordions en toggles

Met details en summary element, heb je een native oplossing hiervoor

```HTML
<details> <!-- of <details open> om het standaard open te hebben -->
    <summary>here is my title</summary>
    <p>Here is my paragraph</p>
</details
```

Het pijltje kan je weghalen met het marker element

```CSS
summary::marker{
    content:'';
}
[open] summary::marker{
    content:'>'
}
```

Voeg een indicatie toe om het klikbaar te maken

```CSS
summary:hover{
    cursor:pointer;
}
```

***

### Dialog element (niet geheel zonder JS)

Dialog zit in de top-layer van de pagina. 

Het lijkt op een error pop-up van JS, maar dit werkt zonder JS.

Het blokkeert ook niet je hele pagina.

Daarnaast heeft de dialog een top-level z-index en ook een backdrop.

![image](https://user-images.githubusercontent.com/40611000/224150187-4d5eb5ba-2a0a-4103-aecd-ff321f4852ae.png)

```HTML
<dialog>
    <form method="dialog">
        <h1>Test</h1>
        <button type="submit">Close</submit>
    </form>
<dialog>
```

Dit kan je laten zien met JS

```JS
<button onclick="$$('dialog).showModal()'"
```

Als je mensen een keuze wil geven

```HTML
<dialog>
    <form method="dialog">
        <h1>Test</h1>
        <button type="submit" value="wrong">Close</submit>
        <button type="submit" value="right">Close</submit>
    </form>
<dialog>
```

De values kan je in JS gebruiken

Dialog heeft een backdrop dat op de 1 na hoogste laag heeft.

Hierdoor kan je het achtergrond donkerder maken of blur geven.

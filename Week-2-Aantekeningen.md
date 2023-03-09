# Woensdag 15 februari 2023

### Aantekeningen

* Je kan lettertypes gebruiken om afbeeldingen te maken, door middel van meerdere letters over elkaar te doen (letter spatiëring 0px)

* Je kan transitions toevoegen als je de browser gaat vergroten/verkleinen.

* Je kan tekst vervangen als je de website gaat printen.

***

### Bronnen

* https://alvaromontoro.com/blog/68002/creating-a-firework-effect-with-css

* https://codepen.io/hmaw/pen/qBEMLxV

***

# Woensdag 15 februari 2023

https://codepen.io/shooft/pen/zYJYmGJ

### Workshop interactie

Vormen van interactie
buttons
links
radiobuttons
checkboxen

buttons voor als je op de webite blijft
link als je naar een andere website gaat

:active
als er iets actief is

:focus
daar kan je mee interacteren
voor screenreaders

:hover
als je met je muis eroverheen gaat
kan niet echt met touch device

:checked
als er iets gecheckt is, voor checkboxen

:focus-visible
als je daadwerkelijk tabs

:focus-within
parent selector

:indeterminate
radiobutton als je nog geen keuze hebt gemaakt

:target

:valid
werkt op input
field kan dan een kleur krijgen

```CSS
body:has(checked) p
```

```HMTL
<li><a href="#section 1">Sectie 1</a></li>

<section id="section 1">Dit is section 1</section>
```

```CSS
html{
scroll-behavior: smooth;

section:target{
```

```CSS
<details>
<summary>Lorem ipsum</summary<details>Hier komt de onderstaande tekst
```

***

### Workshop vormpjes maken

vh viewheight
dvh dynamic viewheight (voor mobile, geen rekening met de zoekbalk)

width: grootte
aspect-ratio: 1/1 (blokje) 2/1 (rechthoek)

box-shadow: x y spread kleur;

als je gebruik maakt van een clip path dan kan je geen box shadow gebuiken

***

# 16 februari

### :has()

```HTML
<figure>
	<img src= ""/>
</figure>

<figure>
	<img src= ""/>
	<figcaption></figcaption>
</figure>

<figure>
	<img src= ""/>
	<figcaption><strong class="closed">gesloten</strong></figcaption>
</figure>
```

```CSS
figure:has(figcaption){
padding 1em;
background-color: #fff;
}

figure:has(figcaption .closed){
padding 1em;
background-color: #000;
}

figure:has(figcaption .closed) figcaption{
color: #666;
}

figure:has(figcaption .closed) figcaption .closed{
color: #c00;
}
```

```HTML
<section>
<h1>Tekst 1</h1>
<p>tekst 1<p>
</section>

<section>
<h1>Tekst 2</h1>
<time datetime="2023-02-15">vandaag<time>
<p>tekst 2<p>
</section>

<section>
<h1>Tekst 3</h1>
<p><time datetime="2023-02-15">vandaag<time></p>
<p>tekst 3<p>
</section>
```

```CSS
h1:has(+time){
margin-bottom:0;
}

h1:has (+ p time){
margin-bottom:0;
}

h1 + p:has(time){
margin-top:0;
}
```
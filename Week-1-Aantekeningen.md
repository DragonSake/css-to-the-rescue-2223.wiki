# Woensdag 8 februari 2023

Handige links:

* https://a.singlediv.com

* https://lynnandtonic.com

* https://lynnandtonic.com/archive/

***

### Selector

h1{}

### Properties

color: red;

### Architectuur

Cascade, inheritance, specificity

***

### Quiz

https://codepen.io/shooft/pen/gOLpypR

Verschil tussen nth of type(2) en nth child(2), type is type en child is gwn de tweede element na de parent

```HTML
<section>
   <h1>Hallo</h1>
   <p>Hoi</p>
   <p>Hey</p>    <!-- We want this one -->
</section>
```

```CSS
p:nth-child(2) { color: red; } /* Dit pakt Hoi */

p:nth-of-type(2) { color: red; } /* Dit werkt */
```
### 1/9 2e li selecteren

![image](https://user-images.githubusercontent.com/40611000/222200324-8bb08855-f82b-4745-940e-88a9174b3fab.png)

```CSS
li:nth-child(2){
  background-color: crimson;
}
```

of

```CSS
li:nth-of-type(2){
  background-color: crimson;
}
```

***

### 2/9 Om en om rood

![image](https://user-images.githubusercontent.com/40611000/222200731-a070f3a7-8a85-4ad9-9161-83198ee82341.png)

```CSS
li:nth-of-type(2n){
  background-color: crimson;
}
```

of

```CSS
li:nth-of-type(even){
  background-color: crimson;
}
```

***

### 3A/9 Eerste niet selecteren (grijs)

![image](https://user-images.githubusercontent.com/40611000/222201945-85d307bb-f8dd-48bf-8250-06f6d1fc025b.png)

```CSS
li:not(:first-child){
  background-color:crimson;
}
```

```CSS
li + li{
  background-color:crimson;
}
```

of

```CSS
* + li{
  background-color:crimson;
}
```

of

```CSS
li:is( *+ li){
  background-color:crimson;
}
```

***

### 3B/9 Laatste niet selecteren

![image](https://user-images.githubusercontent.com/40611000/222203663-36db75b5-68cf-46b0-98b2-2994a1d543a1.png)

```CSS
li:not(:last-child){
  background-color:crimson;
}
```

of

```CSS
li:has(+ li){
  background-color:crimson;
}
```

***

Eerste en laatste niet
li + li:has(+ li){
  background-color:crimson;
}

li ~ li:has(+ li) {
  background-color:crimson;
}

li:not(:last-child):not(:first-child) {
  background-color:crimson;
}

Elke 3e
li:nth-child(3n) {
  background-color:crimson;
}

li:nth-child(3n - 2)

li:nth-child(3n + 1)

Eerste 3 niet daarna alles rood
li:nth-child(n + 4)

Eerste 5
li:nth-child(-n + 5)

li:nth-child(n + 6)

Vanaf de 10e
li:nth-child(n + 10)

li:nth-last-child(-n + 3)

Eerste niet, 4 erna rood en dan de rest niet
li+li:nth-child(-n+5) {
  background-color:crimson;
}

Eerste en laatste rood
li:not(:nth-child(n+2):nth-last-child(n+2)

li:not(li + li:not(:last-child))

Wanneer de checkbox aanstaat (eerste en laatste rood)
form:has(input:checked) + ul > li:not(:nth-child(n+2):nth-last-child(n+2))

Wanneer de checkbox aanstaat (alles rood)
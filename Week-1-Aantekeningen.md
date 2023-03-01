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
  background-color: crimson;
}
```

```CSS
li + li{
  background-color: crimson;
}
```

of

```CSS
* + li{
  background-color: crimson;
}
```

of

```CSS
li:is( *+ li){
  background-color: crimson;
}
```

***

### 3B/9 Laatste niet selecteren

![image](https://user-images.githubusercontent.com/40611000/222203663-36db75b5-68cf-46b0-98b2-2994a1d543a1.png)

```CSS
li:not(:last-child){
  background-color: crimson;
}
```

of

```CSS
li:has(+ li){
  background-color: crimson;
}
```

***

### 3C/9 Eerste en laatste niet

![image](https://user-images.githubusercontent.com/40611000/222204193-7aa5e04c-e345-443a-832b-53c6646b4469.png)

```CSS
li + li:has(+ li){
  background-color: crimson;
}
```

of

```CSS
li ~ li:has(+ li){
  background-color: crimson;
}
```

of

```CSS
li:not(:last-child):not(:first-child){
  background-color: crimson;
}
```

of

```CSS
li + li:not(:last-child){
  background-color: crimson;
}
```

***

### 4A/9 Elke 3e

![image](https://user-images.githubusercontent.com/40611000/222205085-c1055ae3-d0ef-47b9-bace-6b77a60db5d8.png)

```CSS
li:nth-child(3n){
  background-color: crimson;
}
```

***

### 4B/9 Elke 3 vanaf begin

![image](https://user-images.githubusercontent.com/40611000/222205642-c19f95a4-2959-4efa-8cc1-03c58e45ff16.png)

```CSS
li:nth-child(3n - 2){
  background-color: crimson;
}
```

of

```CSS
li:nth-child(3n + 1){
  background-color: crimson;
}
```

***

### 5/9 Eerste 3 niet daarna alles rood

![image](https://user-images.githubusercontent.com/40611000/222206154-564a078a-c6a1-40cb-9e6f-476be5c93ea6.png)

```CSS
li:nth-child(n + 4){
  background-color: crimson;
}
```

of

```CSS
li:nth-child(3) ~ li{
  background-color: crimson;
}
```

***

### 6/9 Eerste 5

![image](https://user-images.githubusercontent.com/40611000/222207464-266be708-b341-47f3-89da-5375be99d67c.png)

```CSS
li:nth-child(-n + 5){
  background-color: crimson;
}
```

of

```CSS
li:nth-child(n + 6){
  background-color: crimson;
}
```

***

### 6B/9 Vanaf de 10e

![image](https://user-images.githubusercontent.com/40611000/222207725-1242248e-40de-4996-9c42-255617fa7992.png)

```CSS
li:nth-child(n + 10){
  background-color: crimson;
}
```

of

```CSS
li:nth-last-child(-n + 3){
  background-color: crimson;
}
```

***

### 7/9 Eerste niet, 4 erna rood en dan de rest niet

![image](https://user-images.githubusercontent.com/40611000/222208119-f6bd24ae-5818-4e61-ae5e-2a479cfa2cfd.png)

```CSS
li + li:nth-child(-n + 5){
  background-color:crimson;
}
```

of

```CSS
li:nth-child(-n + 5):not(:first-child){
  background-color: crimson;
}
```

***

### 8/9 Eerste en laatste rood

![image](https://user-images.githubusercontent.com/40611000/222208788-1dec80df-895f-4e3e-877f-c9cacf311214.png)

```CSS
li:not(:nth-child(n+2):nth-last-child(n+2)){
  background-color: crimson;
}
```

of

```CSS
li:not(li + li:not(:last-child)){
  background-color: crimson;
}
```

***

### 9/9 Wanneer de checkbox aanstaat (eerste en laatste rood)

![image](https://user-images.githubusercontent.com/40611000/222210443-62c4a3c0-02a0-46c8-ab4c-81eab9180760.png)

```CSS
form:has(input:checked) + ul > li:not(:nth-child(n+2):nth-last-child(n+2)){
  background-color: crimson;
}
```

of

```CSS
:has(:checked)+ul li:not(li+li:not(:last-child)){
  background-color: crimson;
}
```

of

```CSS
:valid+ul li:not(li+li:not(:last-child)){
  background-color: crimson;
}
```

of

```CSS
:has(:checked) li:not(li + li:not(:last-child)){
  background-color: crimson;
}
```
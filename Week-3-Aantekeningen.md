### Bronnen
https://projects.verou.me/css3patterns/

### Woensdag 22 februari 2023

Gradient workshop

Bij linear gradient, kan je de angle bepalen
Als je met graden werkt is het graden, maar to left bottom gaat precies naar die plek.

```CSS
background-image:
linear-gradient(
45 deg, (to left, to bottom, deg)
deeppink 50%,
dodgerblue 0 75%,
);

background-image:
radial-gradient(
circle, (closest-side, closest-corner, farthest-side, farthest-corner, 
farthest-corner circle at left, farthest-corner at 40px 40px, 
circle at center bottom)
deeppink,
dodgerblue,
);

background-image:
conic-gradient(
from 45 deg at 50% 50%;
deeppink 25%,
dodgerblue 0 50%,
deeppink 0 75%,
dodgerblue 0,
);

^(hoort samen bij de laatste)
background-size:
2em 2em;
}

background-image:
conic-gradient(
from 45deg at 50% 50%,
#ccc 24%,
#ddd 26% 49%,
#999 52% 74%,
#666 76%
);
	
background-size:
2em 2em;
}
```

https://codepen.io/shooft/pen/oNPxEGp


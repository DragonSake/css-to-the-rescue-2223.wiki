### Feedback

Je kan in plaats van 2 aparte animations, een delay toevoegen aan de tweede animation.

```CSS
@keyframes star1 {
0% { opacity: 1; }
50% { opacity: 0; }
100% { opacity: 1; }
}

@keyframes star2 {
0% { opacity: 0; }
50% { opacity: 1; }
100% { opacity: 0; }
}
```

https://developer.mozilla.org/en-US/docs/Web/CSS/animation-delay
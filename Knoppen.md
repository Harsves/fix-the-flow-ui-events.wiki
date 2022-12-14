De knoppen heb ik standaard animaties gegeven. Draaien, flippen, kleur veranderen, tekst veranderen en bewegen. Dit heb ik gedaan met verschillende keyframes 

Voor de flip:
Javascript;
```
let flipY = document.querySelector('a:nth-of-type(1)')


flipY.addEventListener("click", () => {
  flipY.classList.toggle('flipY')
})
```
CSS;
```
.flipY {
  animation-name: flipY;
  animation-timing-function: ease-in-out;
  animation-duration: 5s;
}

@keyframes flipY {
  0% {
     transform: rotateY(0);
}
  50% {
    transform: rotateY(180deg);
  }
  100% {
    transform: rotateY(0);
}
}
```
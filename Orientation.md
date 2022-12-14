De orientatie is een standaard if else. Als hij in portrait mode is geeft hij een alert met een melding en als hij in landscape mode is geeft hij een ander alert

```
window.matchMedia("(orientation: portrait)").addEventListener("change", e => {
  var portrait = e.matches;
  
  if (portrait) {
      alert("Wow vet cool je bent in portrait")
  } else {
      alert("Super gaaf je bent in landscape")
  } 
})
```
<img width="383" alt="Schermafbeelding 2022-12-14 om 12 03 59" src="https://user-images.githubusercontent.com/112931845/207580104-4058669e-7c56-4710-9b21-83c58a4f2221.png">

<img width="1581" alt="Schermafbeelding 2022-12-14 om 12 03 46" src="https://user-images.githubusercontent.com/112931845/207580114-de88d069-ab0f-4ab5-910c-85b4906b2b8d.png">

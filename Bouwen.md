**Dit was het voorbeeld van de UI events code:**

`let interaction = document.querySelector('a:nth-of-type(12)')`

`interaction.addEventListener('click', jumpHandler)`
`interaction.addEventListener('animationend', jumpHandler)`

`function jumpHandler() {`
  `interaction.classList.toggle('jump')`
`}`

**Daar heb ik dit van gemaakt:**

`let design = document.querySelector('a:nth-of-type(2)')`

`design.addEventListener('dblclick', RainbowAnimation)`
`design.addEventListener('animationed', RainbowAnimation)`

`function RainbowAnimation() {`
  `design.classList.toggle('rainbow-bg')`
}

**Ik heb meerdere soorten events:**

* keyup

`let and = document.querySelector('a:nth-of-type(3)')`

`document.addEventListener('keyup', rotateAnimation)`
`and.addEventListener('animationed', rotateAnimation)`

`function rotateAnimation() {`
  `and.classList.toggle('rotate')`
`}`

* wheel

`let events = document.querySelector('a:nth-of-type(11)')`

`events.addEventListener('wheel',scale)`

`function scale() {`
  `events.classList.toggle('scale')`
`}`


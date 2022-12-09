## Hamburgermenu animatie 🍔
In de eerste week wilde ik een hamburgermenu animatie maken. Ik liep eerst tegen problemen aan omdat ik een SVG image probeerde te animeren. Het is mogelijk om een SVG te animeren maar dit is mij niet gelukt. Omdat een hamburgermenu een simpel icoon is en maar uit drie strepen bestaat heb ik gebruik gemaakt van drie `spans` in een div container. Vervolgens heb ik een `.active` class gemaakt voor die spans met een transform property. De `.active` class wordt op de `spans` gezet zodra je op de div container klikt.
```
        let text;
	let open = false;
	let active = false;

	const toggleMenu = function () {
		active = !active;
		if (active) {
			active = true;
			open = true;
			text.style.visibility = 'hidden';
		} else {
			active = false;
			open = false;
			text.style.visibility = 'visible';
		}
	};
```
In eerste instantie heeft de active variable de waarde false. Zodra je op de div met class container klikt wordt de `toggleMenu` function aangeroepen. In toggleMenu wordt gekeken naar de waarde van de active variable. Als active true is wordt het menu opengeklapt en krijgt de text variable de property `hidden`. Als Active false is verandert `open` naar false en wordt het menu weer dichtgeklapt.

```
	<section>
		<div class="container" on:click={toggleMenu}>
			<span class:active />
			<span class:active />
			<span class:active />
		</div>

		<p bind:this={text}>Menu</p>
	</section>
```
De active class van de eerste span element.
```
span:nth-child(1).active {
		transform: translateY(18px) rotate(45deg);
		transform-origin: center;
	}
```

## Feedback

Vrijdag heb ik feedback gevraagd aan eerstejaarsstudenten over mijn hamburgermenu animatie. Ik heb als feedback gekregen om de animatie sneller te laten verlopen en om gebruik te maken van custom properties. De gehele animatie heeft nu een duration van 1 seconde. Ik heb dit veranderd naar 0.4s. Ook heb ik als feedback gekregen om meer witruimte te plaatsen tussen de links zodat er minder witruimte is onder en bovenin het menu.
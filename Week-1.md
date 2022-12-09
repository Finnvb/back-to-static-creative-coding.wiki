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

```
span:nth-child(1).active {
		transform: translateY(18px) rotate(45deg);
		transform-origin: center;
	}
```
# On scroll animation

In week 3 heb ik in de les alle creative coding concept ideeën in een roullete gezet. Bij mij kwam 'on scroll animation' uit de roullete wheel. Zodra je omhoog of omlaag scrolt moet er een animatie te zien zijn. 

![20221219_131958](https://user-images.githubusercontent.com/26089533/209109658-7feb8bc8-1b62-41f7-b927-ea1367fe4995.jpg)

<img src='https://user-images.githubusercontent.com/26089533/209109658-7feb8bc8-1b62-41f7-b927-ea1367fe4995.jpg' width='100px'>

Een manier om dit te doen is om gebruik te maken van `Intersection Observer`. Intersection observer detecteert of een bepaald element zichtbaar is in de viewport, elementen die in de viewport verschijnen wordt iets mee gedaan zoals een animatie. Als eerste heb ik met NPM de `svelte-intersection-observer` package geinstalleerd. En met een import bovenin de script geef ik aan dat ik er gebruik van wil maken. Vervolgens roep ik de `IntersectionObserver component` aan. Met `element={p1}` geef ik aan aan welke element de IntersectionObserver component zich moet binden. Zodra de intersecting variable een waarde van true krijgt wordt de paragraaf weergegeven. Verder staat op de paragraaf een fly-transition waardoor die rechts van het scherm naar het midden beweegt.
```
	import IntersectionObserver from 'svelte-intersection-observer';
```
```
      <IntersectionObserver element={p1} let:intersecting >
		<div bind:this={p1}>
			{#if intersecting}
				<p transition:fly={{ x: 1000, duration: 1700 }}>
					Lorem ipsum dolor sit amet consectetur adipisicing elit. Maiores nam atque sequi autem
					itaque. Quas, libero asperiores. Dolorem quasi quaerat magni ea, facere repellendus quo
					facilis nemo mollitia deserunt fugiat voluptatem laboriosam dignissimos incidunt nisi
					nobis? Ipsum quidem unde vel accusamus facilis beatae eos sunt, aperiam vitae, nisi quasi.
					Amet, reiciendis! Ex tenetur, odit quod quibusdam facilis eos debitis nobis optio quos
					soluta nostrum! Esse sit eveniet repudiandae consequuntur quam maiores reiciendis, dicta
					similique nam qui fuga, perspiciatis autem at illum? Accusantium temporibus, quasi dolorum
					cupiditate doloribus blanditiis voluptatem architecto veniam maxime a rem sunt asperiores
					fugit quia laboriosam aspernatur!
				</p>
			{/if}
		</div>
      </IntersectionObserver>
```

## Feedback
Ik heb van Justin als feedback gekregen om de animatie later te laten triggeren rond het midden van het scherm. Nu wordt de animatie getriggerd zodra het element in de viewport verschijnt.
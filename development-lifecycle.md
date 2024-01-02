# Analyseren

Na het opzetten van het project hebben wij gelijk gekeken wat de DoD waren voor deze sprint:

<img width="1063" alt="image" src="https://github.com/MokhtarAkle/back-to-static-site-generation/assets/34092733/2ca69625-3dca-423e-9680-a88730f59393">


Wij zijn daarna begonnen met het maken van de team canvas. Ook hebben hebben wij de code conventies in een apart bestand aangemaakt. Zodat wij allemaal de zelfde structuur hanteren. En hebben wij verder een collaboration conventies bestand aangemaakt voor algemene afspraken zoals de standups die wij elke maandag woensdag en vrijdag doen.

Hierbij een link naar onze team canvas: https://miro.com/app/board/uXjVNMqkvNg=/




# Ontwerpen
>Mohamed

Ik heb voor het maken van de SDG's op de wens pagina's een breakdown schets gemaakt. Deze ziet er zo uit:

<img width="458" alt="image" src="https://github.com/MokhtarAkle/back-to-static-site-generation/assets/34092733/943415ca-0125-4ad5-8a29-a7a3a0b8689a">

De data wordt straks opgehaald uit Hygraph en de rij wordt maximaal 4 svg's breed. Als het scherm kleiner wordt dan worden het rijen van 2.

Ik en David hebben een schets gemaakt voor de filter en sorteer functie:

<img width="342" alt="image" src="https://github.com/MokhtarAkle/back-to-static-site-generation/assets/34092733/da9ca56b-6613-4910-84b8-b59df43e7e4e">


# Bouwen
>Mohamed

Ik heb de menu knop aangepast zodat je een X ziet wanneer de menu open is en het woord "Menu" Ziet wanneer het menu niet te zien is. Dit heb ik gedaan met een one line if statement. Als mobileDropdownActive true is dan zie je een X en anders "Menu":

```HTML
<button class="Menu" on:click={openMobileMenu}> {mobileDropdownActive ? 'X' : 'Menu'}</button>
			{#if mobileDropdownActive}
				<!-- {#each Link as Item} -->
				<Link href="/berichten" title="berichten"></Link>
				<Link href="/activiteiten" title="Activiteiten"></Link>
				<Link href="/Over strandeiland" title="Over strandeiland"></Link>
				<Link href="/planning" title="Planning"></Link>
				<Link href="/participatieteam" title="participatieteam"></Link>
				<Link href="/personen" title="Personen"></Link>
				<Link href="/organisaties" title="Organisaties"></Link>
				<Link href="/Wensen" title="Wensen"></Link>
				<!-- {/each} -->
			{/if}
```

Ook heb ik de sdg's uit de hygraph cms opgehaald. Hier zie je hoe ik de query heb aangepast zodat ik de images meekrijg:

```js
let query = gql`
		query getWish($id: ID!) {
			wish(where: { id: $id }) {
				id
				heading
				description
				date
				label
				image {
					url
					image {
						url
					}
				}
			}
			statusUpdates {
				date
				comment {
					text
				}
				uid
				id
			}
		}
	`;
```

En met deze regel haal ik de image op:

```html
<img src={data.wish.image.image.url} />
```


# Integreren
# Testen
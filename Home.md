## Analyseren
Aan het begin van de analyse zijn we gestart met het onderzoeken van de huidige componenten die zich op de website bevinden. Ik heb op elke pagine gekeken wat componenten waren of nog componenten konden worden.

## Ontwerpen
### Morphological chart
Ik heb een Morphological chart gemaakt. Met mijn Morphological chart kan ik verschillende variaties van mijn component samenstellen.

### Schetsen
Tijdens het schetsen kan ik mijn Morphological chart gebruiken. Door te kijken naar mogelijke veriaties heb ik een paar schetsen gemaakt.

###Breakdownschets
Na het schetsen heb ik uiteindelijk een breakdownschets gemaakt van mijn component. Hiermee heb ik alvast wat code in kaart gebracht en kan dit gebruiken tijdens de bouwfase.


## Bouwen
In de bouwfase heb ik een component gebouwt met Svelte. 

### HTML
Een lijst van de vier principes. Elk principe heeft een link, titel, tekst en voortgangsbalk.
```html
<section class="container-principes">
    <ul>
        {#each principes as principe}
        <li>
            <a href="/">
                <div class="principe">
                <section>
                    <h3><span>{principe.titel}. </span> Principe {principe.index}</h3>
                    <p>
						{principe.titel}
					</p>
                </section>
                <Progressbar />
            </div>
            </a>
        </li>
        {/each}
    </ul>
</section>
```

### CSS

Een responsieve grid-layout voor een lijst met de vier principes, waarbij de kolombreedtes dynamisch worden aangepast.
```css
    .container-principes ul {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(40em, 1fr));
		gap: 1em;

		list-style-type: none;
		margin: 0 1em;
		margin-bottom: 1em;
	}
```

### JAVASCRIPT
Hiermee haal ik de data op uit hygraph.
```js
import { gql } from "graphql-request";
import { hygraph } from "$lib/utils/hygraph.js";

import getQueryToolboard from "../lib/queries/checklist";

export async function load() {
  let query = getQueryToolboard(gql);

  return await hygraph.request(query);
}
```

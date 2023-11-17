## Analyseren
Aan het begin van de analyse zijn we gestart met het onderzoeken van de huidige componenten die zich op de website bevinden. Ik heb op elke pagine gekeken wat componenten waren of nog componenten konden worden.

## Ontwerpen
### Morphological chart
Ik heb een Morphological chart gemaakt. Met mijn Morphological chart kan ik verschillende variaties van mijn component samenstellen.

![image](https://github.com/WesleySchorel/dont-repeat-yourself-component-building-block/assets/112857487/13bd71b3-6cd8-4ec3-b73c-b305e02b35ce)


### Schetsen
Tijdens het schetsen kan ik mijn Morphological chart gebruiken. Door te kijken naar mogelijke veriaties heb ik een paar schetsen gemaakt.

![image](https://github.com/WesleySchorel/dont-repeat-yourself-component-building-block/assets/112857487/ee928210-c076-4415-9fc0-c9350a314be5)


### Breakdownschets
Na het schetsen heb ik uiteindelijk een breakdownschets gemaakt van mijn component. Hiermee heb ik alvast wat code in kaart gebracht en kan dit gebruiken tijdens de bouwfase.

![image](https://github.com/WesleySchorel/dont-repeat-yourself-component-building-block/assets/112857487/0d7dbfcc-ef51-433f-908e-1217b8842dd4)


## Bouwen

### Component
In de bouwfase heb ik een component gebouwt met Svelte. Ik heb het component opgehaald naar de homepage door de code hieronder.
```js
<script>
import Toolboard from '../lib/components/toolboard.svelte';
</script>
```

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

## Testen
Ik heb samen met Anouk een gebruikerstest gedaan. Je kan moeiteloos door de website heen tabben. De screenreader heeft nog wat moeite met door de website heen gaan.

Ik heb ook een test gedaan met lighthouse. De performance en toegankelijkheid gaven hoge scores. Hieronder zie je de bevindingen van de test.
![image](https://github.com/WesleySchorel/dont-repeat-yourself-component-building-block/assets/112857487/fafaff7b-1855-4a6c-878a-7649fe686cea)


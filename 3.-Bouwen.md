## Wat voor deployement zal er gebruikt worden?
Ik heb gekozen voor Vercel.

## Form (Progressively Enhanced)
Ik heb een form gebouwd die progressive enhanced is om zo de belangen van de eindgebruiker te bewaren.

### Client side code
Ik heb een simpele HTML form gemaakt op de client side en daar een aantal extra functies aan toegevoegd zodat de gebruiker beter snapt wat er gebeurt in het proces. De volgende code heb ik gebruikt op de client side:
```svelte
<script>
	import { PrismicRichText } from '@prismicio/svelte';
	import { enhance } from '$app/forms';
	import { page } from '$app/stores';

	/** @type {import("@prismicio/client").Content.ContactFormSlice} */
	export let slice;

	let submitted = false;
	let loading = false;
	let formFeedback = '';

	async function handleSubmit() {
		loading = true;
		submitted = true; // Zet submitted op true zodra het formulier is ingediend

		// Reset submitted en loading na een korte vertraging (bijvoorbeeld 1 seconde)
		setTimeout(() => {
			loading = false;
			submitted = false;
			formFeedback = 'Bedankt! Het formulier is succesvol verzonden.';
		}, 1000);
	}

	function closePopup() {
		formFeedback = ''; // Sluit de pop-up door de feedback te verwijderen
	}
</script>
```
Boven aan de script import ik een aantal modules zodat ik gebruik kan maken hiervan later in de code. Enhance is een module die aangeboden wordt vanuit sveltkit om zo je form te kunnen optimaliseren.
``` svelte
import { PrismicRichText } from '@prismicio/svelte';
import { enhance } from '$app/forms';
import { page } from '$app/stores';
```
Daarna export ik slice zodat ik te werk kan gaan met de data vanuit prismic. Dit is het zelfde als `export let data;` wat je gebruikt wanneer je hygraph gebruikt.

```svelte
export let slice;
```

Daarna definieer ik een aantal variabeles wat mij zal helpen bij het progressive enhancen van deze form. Ik zet de variabelen submitted en loading op 'false' als een soort boolean variabeles. De formFeedback variabele is een string die ik leeg laat zodat ik hier later text in kan zetten.
```svelte
let submitted = false;
let loading = false;
let formFeedback = '';
```

Daarna maak ik 2 functies aan. Bij de functie van handleSubmit worden de variabeles loading en submitted naar true omgezet. Vervolgens gaat er een een soort van timer in die ervoor zorgt dat loading en submitted terug naar false gaan en formFeedback een gevulde string krijgt met feedback naar de gebruiker toe na het uitvoeren van een taak. Na 1 seconde zal dit gebeuren. Vervolgens heb ik een functie genaamd closePopup en hierin wordt de variabele formFeedback terug gezet naar een lege string. Deze functie zal ik aanroepen nadat de handleSubmit functie is uitgevoerd. 
```svelte
	async function handleSubmit() {
		loading = true;
		submitted = true; // Zet submitted op true zodra het formulier is ingediend

		// Reset submitted en loading na een korte vertraging (bijvoorbeeld 1 seconde)
		setTimeout(() => {
			loading = false;
			submitted = false;
			formFeedback = 'Bedankt! Het formulier is succesvol verzonden.';
		}, 1000);
	}

	function closePopup() {
		formFeedback = ''; // Sluit de pop-up door de feedback te verwijderen
	}
```

De volgende code is mijn form met wat extra's om deze progressive te enhancen.
```svelte
<section data-slice-type={slice.slice_type} data-slice-variation={slice.variation}>
	<PrismicRichText field={slice.primary.title} />
	<PrismicRichText field={slice.primary.description} />
	{#if formFeedback}
		<section class="popup">
			<article class="popup-content">
				<p>{formFeedback}</p>
				<button on:click={closePopup}>Sluiten</button>
			</article>
		</section>
	{/if}
	<form method="POST" action="/" on:submit={handleSubmit} use:enhance>
		<input type="hidden" name="access_key" value="4d59ea0f-13b8-4119-b6b8-b5cb5c38e663">
		<section class="group">
			<label for="email">Email</label>
			<input required type="email" id="email" name="email" />
		</section>
		<section class="group">
			<label for="message">Message</label>
			<input required type="text" name="message" id="message" minlength="4" maxlength="500" />
		</section>
		<section class="group">
			<button class:submitted class:loading disabled={submitted}>
				{loading ? 'Loading' : 'Submit'}
			</button>
		</section>
	</form>
</section>
```
In de volgende code maak ik gebruik van prismic components en zet ik daar de data in die ik mee krijg vanuit het CMS.
```svelte
<PrismicRichText field={slice.primary.title} />
<PrismicRichText field={slice.primary.description} />
```

Daarna heb ik een if statement die een pop up laat zien als die true is. Dus wanneer formFeedback geen lege string is, wordt deze popup vertoond met de inhoud van de formFeedback variabele. In deze popup is er een button die de functie closePopup uitvoert wanneer je erop klikt. Deze functie hebben we eerder vormgegeven in onze clientside javascript. Het leegt de formFeedback en dat zorgt ervoor dat de popup verdwijnt omdat de string leeg is.
```svelte
	{#if formFeedback}
		<section class="popup">
			<article class="popup-content">
				<p>{formFeedback}</p>
				<button on:click={closePopup}>Sluiten</button>
			</article>
		</section>
	{/if}
```
In de volgende code heb ik een form met de method "post" en een functie die uitgevoerd wordt wanneer de form gesubmit wordt en maak ik gebruik van de "use:enhance" feature van sveltekit. De method post geeft aan dat de form data opstuurt. De on:submit zorgt ervoor dat een functie wordt getriggerd op het moment dat de form wordt ingedient door de eindgebruiker. Daarmee kunnen we dus bepaalde dingen uitvoeren zoals het vertonen van feedback aan de gebruiker, dat is dan ook de reden waarom ik het gebruik in deze instantie. Daarna wordt er aan het einde een "use:enhance" gebruikt om de form te enhancen. Wat de "use:enhance" property doet, is dat het ervoor zorgt dat de formdata opgestuurd wordt zonder dat het een pagina reload nodig heeft en maakt het ook nog eens de form leeg.

```svelte
	<form method="POST" action="/" on:submit={handleSubmit} use:enhance>
		<input type="hidden" name="access_key" value="4d59ea0f-13b8-4119-b6b8-b5cb5c38e663">
		<section class="group">
			<label for="email">Email</label>
			<input required type="email" id="email" name="email" />
		</section>
		<section class="group">
			<label for="message">Message</label>
			<input required type="text" name="message" id="message" minlength="4" maxlength="500" />
		</section>
		<section class="group">
			<button class:submitted class:loading disabled={submitted}>
				{loading ? 'Loading' : 'Submit'}
			</button>
		</section>
	</form>
```
Ik maak gebruik van een plugin die ervoor zorgt dat ik de inhoud van forms kan sturen naar mijn eigen mail. Hiervoor heb ik een token nodig om dit mogelijk te maken.
```svelte
<input type="hidden" name="access_key" value="4d59ea0f-13b8-4119-b6b8-b5cb5c38e663">
```


Aan het einde van de form heb ik nog een button die wat speciaals doet als javascript aan staat bij de eindgebruiker. Wanneer er op de button gedrukt wordt, worden de classes submitted en loading toegevoegd aan de button element. Deze classes heb ik gestyled in de css. De button heeft ook een property disabled. Dit is een boolean en deze kan true of false zijn. De submitted variabele is ook een boolean en staat standaard op "false". Als de form gesubmit werd, werd er een functie getriggerd waarbij de variabele submitted true werd. Dat betekend dus dat als de form ingediend werd, deze button op dissabled werd gezet zodat de gebruiker niet nogmaals op de button kan drukken. Vervolgens krijgt de button een text op basis van de status van de status van de form. Als de form succesvol is ingediend "$page.form?.success" = true, dan laat je de tekst "thank you" zien. Als deze false is wordt er naar de volgende status gekeken. Als Loading = true, dan laat de tekst "loading" zien. Als beide false zijn, laat dan gewoon de tekst "submit" zien.

```svelte
<button class:submitted class:loading disabled={submitted}>
	{$page.form?.success ? 'Thank you ✨' : loading ? 'Loading' : 'Submit'}
</button>
```


### Server side code

En voor het afhandelen van de form en opsturen heb ik de volgende code (server side). Het afhandelen van de form op de server zorgt ervoor dat deze request altijd door zal komen (mits de eindgebruiker een redelijke internetverbinding heeft). Het afhandelen van een form is voornamelijk javascript en wanneer de javascript uit staat bij de eindgebruiker zou deze eigenlijk niet werken als dit clientside afgehandeld zou worden. Nu zullen de verzoeken altijd afgehandeld worden ondanks de situatie van de eindgebruiker.

```javascript
export const actions = {
	default: async ({ request, fetch }) => {
		const data = await request.formData();
		const email = data.get('email');
		const message = data.get('message');
		const access_key = data.get('access_key');

		console.log('Received form data:', { email, message, access_key });

		const response = await fetch('https://api.web3forms.com/submit', {
			method: 'POST',
			headers: {
				'Content-Type': 'application/json'
			},
			body: JSON.stringify({
				access_key,
				email,
				message
			})
		});

		if (dev) {
			await new Promise((resolve) => setTimeout(resolve, 1000));
		}

		if (!response.ok) {
			const error = await response.json();
			console.error('Error from Web3Forms API:', error);
			return fail(response.status, { error: error.message || 'An error occurred' });
		}
 
		console.log('Form submitted successfully');
		return {
			success: true
		};
	}
};
```

## Popover API
Tijdens CSS day heb ik geleerd over de Popover API. Dit is soort modal die opent doormiddel van een knop. Toen ik dit zag wist ik dat deze perfect zou zijn voor de filter op mobile. Dit is een manier van "progressive disclosure", dat is een term die ik heb geleerd bij CMD. Ik heb de Popover API als volgt gebruikt:

```svelte

```

## Accessability
Ik heb de volgende materie toegepast voor accessability

### Focus state
Om een duidelijke focus state te maken heb ik een extra dikke rode outline gebruikt zodat de gebruiker duidelijk ziet waar hij/zij is op de pagina. Hieronder is een voorbeeld te zien:

```css
.grid > :global(a):focus {
	outline: 0.5rem solid #ff0000;
}
```

### Inline image sizing
Door inline in de image de height en width mee te geven zal de browser die exacte ruimte reserveren voor dat de content ingeladen wordt. Dit houdt in dat er geen sprake zal zijn van layout shifting en dat zal de performance ook weer verbeteren.
```svelte
<PrismicLink field={navigation.data.home_link} class="text-xl font-semibold tracking-tight">
	<PrismicImage field={navigation.data.logo} width="200px" height="100%" />
</PrismicLink>
```

### View transition API feature detection
Ik heb gebruik gemaakt van de view transition api. De view transition API zorgt ervoor dat je een smooth transition hebt van pagina naar pagina. Omdat een transition een beweging is, kan dit voor wat ongemak zorgen bij mensen die heel gevoelig zijn bij zulke bewegingen op het scherm. Wat ik hiervoor heb bedacht als oplossing is het gebruik van een feature detection. De feature detection merkt op of de gebruiker gebruikt maakt van de setting "reduced motion". Als de gebruiker deze aan heeft staan worden de view transitions gedeactiveerd.
```svelte
@media (prefers-reduced-motion) {
	::view-transition-group(*),
	::view-transition-old(*),
	::view-transition-new(*) {
		animation: none !important;
	}
}
```

### Form (html css) validation
Op mijn website heb ik een form gemaakt. Deze heb ik progressively enhanced en daar vertel ik ook over [een stukje terug op de pagina](https://github.com/Trisjan/Freago/wiki/Bouwen/_edit#form-progressively-enhanced). Wat ik als eerst heb gedaan om de form client side accessible te maken is door de form te laten valideren met html en css elementen/properties. Ik zorg ervoor dat de velden die verplicht zijn een `required` property mee te geven in het html element. Daarnaast geef ik de html elementen een `type` mee zodat het element weet wat er in de `input` moet komen. Daarnaast geef ik het bij de input veld met de `type=text` een minimum lengte en een maximum lengte zodat gebruikers geen lege forms opsturen en ze ook niet een te lange bericht versturen. Daarnaast heb ik gebruik gemaakt van de `:valid` css property op de inputs. De inputs heeft nu een aantal vereisten waaraan het moet voldoen en op basis daarvan kan herkend worden of de input "valid" is. Als deze valid is kan ik een styling meegeven. Dit heb ik als volgt gedaan:
```css
	#email:invalid,
	#message:invalid {
		outline: #ff0000 solid 2px;
	}

	#email:valid,
	#message:valid {
		outline: #00ff15 solid 2px;
	}
```

### Fonts lokaal
Voor de performance heb ik de fonts gedownload en lokaal staan in een directory. Door de fonts te downloaden en lokaal te laten draaien scheelt dit de website tijd bij het moeten ophalen wanneer je deze importeert vanaf het internet. De fonts heb ik als volgt geimplementeerd in de code:
```svelte
:root {
    --primary-font-family: "Poppins", sans-serif;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: var(--primary-font-family);
}

@font-face {
    font-family: "Poppins-Black";
    src: local("Poppins Black"), local("Poppins-Black"), 
        url("/fonts/static/fonts/Poppins-Black.ttf");
}

@font-face {
    font-family: "Poppins-Regular";
    src: local("Poppins Regular"), local("Poppins-Regular"), 
        url("/fonts/static/fonts/Poppins-Regular.ttf");
}

@font-face {
    font-family: "Poppins-Medium";
    src: local("Poppins Medium"), local("Poppins-Medium"), 
        url("/fonts/static/fonts/Poppins-Medium.ttf");
}

@font-face {
    font-family: "Poppins-Bold";
    src: local("Poppins Bold"), local("Poppins-Bold"), 
        url("/fonts/static/fonts/Poppins-Bold.ttf");
}
```

## Live preview CMS
Met prismic heb je de optie om tijdens het maken van een page een live preview te zien. Dit is handig voor een content manager wanneer hij/zij een nieuwe page wilt maken en zien hoe deze eruit ziet voordat deze live gaat. Deze heb ik ingesteld door de volgende stappen te ondernemen:

### 1. Tutorial volgen van prismic
Prismic biedt een tutorial aan om de live preview aan te zetten. Deze heb ik gevolgd om te zien hoe dit werkt.

![image](https://github.com/Trisjan/Freago/assets/74552944/2f89f4a1-ed8c-4e7b-b307-1a675ea30adf)

### 2. Vercel deployement
Om gebruik te mogen maken van de live preview moet je de website eerst live hebben staan. Ik maak gebruik van vercel dus ik deploy mijn repository op vercel voor een live URL.

![image](https://github.com/Trisjan/Freago/assets/74552944/0f12fc81-870e-480c-8a6a-d8bd97ce3323)

### 3. Link kopiëren
Daarna kopieer ik de link met "/slice-simulator" in de slug. Deze exacte slug is nodig om de live preview mogelijk te maken in prismic. De normale url support hij niet.

![image](https://github.com/Trisjan/Freago/assets/74552944/66ae8074-6e4d-4829-abce-9865266297fe)

### 4. Link zetten in prismic
Door de link in prismic te zetten voor de live preview kunnen we nu zien hoe de website eruit ziet als we te werk gaan in het CMS!

![image](https://github.com/Trisjan/Freago/assets/74552944/28712773-4831-4664-b8ac-bf1452f461a0)

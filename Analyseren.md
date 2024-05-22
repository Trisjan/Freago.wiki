# Analsyseren
Voor dit project ga ik een debriefing aan met de opdrachtgever en zal ik voornamelijk een techstack onderzoek doen.

## Debriefing
Op de dag van 17 April heb ik een debriefing gehad met de opdrachtgever.

## Techstack
Ik ga voor mijn meesterproef de techstack Sveltekit (als framework) met Prismic (als headless CMS) gebruiken.

### Sveltekit
Voor dit project voor de meesterproef ga ik Sveltekit gebruiken als framework. Dit heb ik al van te voren besloten omdat ik het ZELF ook een hele fijne framework vind om mee te werken en het heeft duidelijke documentatie en een grote community die met de dag mee blijft groeien.

### Headless CMS
Ik heb 2 CMS'en uitgekozen bij het onderzoeken tijdens de analyse fase. Deze 2 content management systemen zijn Hygraph en Prismic. Uiteindelijk heb ik voor Prismic gekozen en ik zal vertellen waarom.

#### Compatibility
Beide content management systemen zijn compatibel met het framework Sveltekit. Wat ik zo goed vind aan Prismic is dat er een uitgebreide documentatie wordt aangeboden vanuit prismic wanneer je deze wilt gebruiken met sveltekit. Deze documentatie is [hier](https://prismic.io/docs/svelte) te vinden en ze hebben ook een hele crash course op hun youtube kanaal met sveltekit. De documentatie van hygraph met sveltekit daarin tegen is wat aan de magere kant. Ik heb alleen een video kunnen vinden en een [blog](https://hygraph.com/blog/sveltekit-starter-blog-with-hygraph).

#### Userfriendly UI
Wanneer ik klaar ben het product kan overdragen aan de opdrachtgever, zullen ze zelf of iemand die ze inhuren de CMS moeten beheren. Prismic heeft een hele gebruiksvriendelijke UI wat dat betreft. Wat Prismic heel slim doet, is dat het onderscheid maakt van de developer gedeelte van het CMS en de management gedeelte. Wanneer ik het eindproduct oplever kan ik heel makkelijk een link sturen met de inloggegevens van de headless CMS. De management kant van Prismic ziet er zo uit:

![image](https://github.com/Trisjan/Freago/assets/74552944/89d9994f-d487-4ff2-96ec-de399a28c872)

Je ziet heel duidelijk wat voor pagina's er zijn en als je op een pagina drukt zie je duidelijk wat er op de pagina te zien is en wat je kan veranderen: 

![image](https://github.com/Trisjan/Freago/assets/74552944/322b063e-cbc7-4908-84c8-6547c094e24d)

Je kan live zien aan de linkerkant wat je veranderd en hoe dit eruit komt te zien wanneer ik vercel configureer in de repo en dat maakt de UI super gebruiksvriendelijk en makkelijk te begrijpen.

Hygraph daarin tegen is niet veelzeggends op het eerste oog. Je ziet duidelijk wat je pagina's zijn en welke content daarbij hoort.

![image](https://github.com/Trisjan/Freago/assets/74552944/76d848fc-563c-4135-9000-8ecf60f1facb)


#### Overdraagbaarheid
In prismic heb je zogeheten slices. Slices zijn als het ware components van een website. Als ik deze slices als developer zodanig goed configureer en netjes opzet, dan is de overdraagbaarheid van dit CMS een sterk punt. Waarom is dit dan een sterk punt vraag je je af? Nou als content manager van de CMS kan je gemakkelijk nieuwe pagina's aanmaken op basis van de slices die ik heb geconfigureerd. Dit houdt in dat het aanmaken van nieuwe pagina's mogelijk is zonder een developer. Daarnaast kan je de link dan ook nog toevoegen naar deze pagina in de navigatie of doormiddel van een andere button. Dit is hoe de UI er uit ziet wanneer je een nieuwe pagina maakt:

![image](https://github.com/Trisjan/Freago/assets/74552944/7b3afac3-cf6d-403d-8b11-399faa44a819)

In Hygraph heb je geen duidelijke pages en dat je zonder een developer een pagina kan toevoegen. Wanneer je een pagina wilt toevoegen moet je in de code duiken en een nieuwe directory aanmaken.


## Projectboard



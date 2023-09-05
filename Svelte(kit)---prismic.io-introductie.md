# Wat is Svelte

Svelte is een omgeving die is bedoeld als basis voor een website(of te wel een framework). Met Svelte kun je verschillende dingen maken zoals applicaties en websites. Het grootste verschil tussen Svelte en anderen frameworks is dat bij frameworks zoals React vaak extra code wordt toegevoegd. Svelte wordt gezien als code compiler, dit houdt in dat Svelte de (al) geschreven code comprimeert met als resultaat een snellere website.

## Het verschil tussen Svelte en Sveltekit

Sveltekit kan gezien worden als de achterkant van Svelte. Sveltekit houdt zich bezig met de serverkant en zorgt ervoor dat er routes zijn van de server naar Svelte. Code komt in Svelte te staan en Sveltekit zorgt voor de afhandeling naar de server. Ook kan Sveltekit alle andere dingen die je normaal serverside doet (zoals een fetch).

## Wat is Prismic.io

Prismic is een CMS. CMS staat voor content management system. Dit houdt in dat de content manager in prismic content kan toevoegen. Door prismic aan je website te koppelen komt de informatie uit prismic direct op de gemaakte pagina te staan. Een voordeel van Prismic (en eigenlijk elke cms) is dat het makkelijk te gebruiken is voor mensen die geen verstand hebben van code. Wanneer een ontwikkelaar het bestand heeft opgezet is het simpel voor iemand zonder code kennis om nog steeds de content te managen.

Een repository in Prismic is een (kleine) database waar jouw content in komt te staan.
Met de slice-machine kan je templates maken voor het invullen van de content. In Prismic kan je nieuwe slices maken en de content hier invullen. Slices zijn de individuele blokken met content op een pagina. De slice-machine veranderd de ingevulde content naar json en javascript voor de website. Daarnaast heeft slice-machine de functie om mock data te genereren. Wanneer er een slice is gemaakt kan de content manager deze toevoegen (of verwijderen) van de site. Deze slices worden via de API aan de website toegevoegd.

"custom types" zijn standaard modellen voor je content.custom types zijn ook de herhalende elementen op een website zoals bijvoorbeeld de titel. 

## Hoe prismic met Svelte werkt

Content wordt gecreëerd in Prismic. Vervolgens wordt het via de API naar de Svelte omgeving gestuurd. SvelteKit regelt hierbij de afhandeling van de data. 

## Bronnen
* https://www.youtube.com/watch?v=mDQy0NsBrwg

* https://prismic.io/blog/svelte-sveltekit-tutorial

* https://prismic-docs-v3-git-aa-codespan-labels-as-code-prismic.vercel.app/docs/slice-machine

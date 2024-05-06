## Analyseren 

Ik heb op mijn website en op codepen geprobeerd om een popover formulier te maken met het <dialog> element. Hierbij is het alleen niet mogelijk om zonder JavaScript de dialog te openen, hiervoor heb ik een docent om hulp gevraagd voor een mogelijke oplossing. 

Als oplossing hebben we bedacht dat als de browser/device geen JavaScript ondersteund dat het gewoon een normale `<section`> is of een `<details>` element die je open en dicht kan klappen zonder JS. Als de browser/device dan wel JS ondersteund kunnen we daarmee de `<section>` of `<details>` elementen veranderen naar een `<dialog>` met daarmee `<buttons>` waarmee je ze kan openen en sluiten. 

Dit zorgt ervoor dat het maken van notities voor de website nogsteeds mogelijk is voor gebruikers die geen JS ondersteunen/toelaten.




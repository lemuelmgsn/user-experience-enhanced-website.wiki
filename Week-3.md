## Analyseren - fase 1

Ik heb op mijn website en op codepen geprobeerd om een popover formulier te maken met het <dialog> element. Hierbij is het alleen niet mogelijk om zonder JavaScript de dialog te openen, hiervoor heb ik een docent om hulp gevraagd voor een mogelijke oplossing. 

Als oplossing hebben we bedacht dat als de browser/device geen JavaScript ondersteund dat het gewoon een normale `<section`> is of een `<details>` die je open en dicht kan klappen zonder JS. Als de browser/device dan wel JS ondersteund kunnen we daarmee de `<section>` of `<details>` elementen veranderen naar een `<dialog>` met daarmee `<buttons>` waarmee je ze kan openen en sluiten. 

Dit zorgt ervoor dat het maken van notities voor de website nogsteeds mogelijk is voor gebruikers die geen JS ondersteunen/toelaten.


***

# Sprintreview 7-5-24

Feedback voor ons allemaal:

Zorg dat alle posts werken, dat is nu prioriteit.

Eigen feedback:

Geen scroll voor de profielen want het is minder goed voor User Experience.

een oplossing daarvoor is om de ruimte tussen profielen misschien kleiner te maken. Of dat je alleen het icoontje ziet en dan erover kan hoveren en je de naam kan zien. 

***

## Integreren - fase 1

De website staat live op: https://user-experience-enhanced-website-xcbz.onrender.com


***

## Bouwen - fase 1

Tijdens deze fase heb ik de volgende dingen gebouwd:

* Nieuwe routes
* Nieuwe pagina
* Nieuwe titels

Hierbij heb ik zoals de opdrachtgever eerst wilde een overzicht gemaakt van alle lijsten van alle gebruikers en dat je vanuit daar op een lijst kan klikken van een gebruiker. hiervoor had ik eerst alleen een lijst met alle huizen maar nu heb ik er meerdere lijsten van gemaakt.

Hiervoor heb ik eerst de routes klaargezet:

https://user-experience-enhanced-website-xcbz.onrender.com/favorieten

https://user-experience-enhanced-website-xcbz.onrender.com/lijst/10

```
app.get('/favorieten', function(request, response) {
  fetchJson('https://fdnd-agency.directus.app/items/f_list').then((apiData) => {
    response.render('favorieten', {data: apiData.data})
  });
})

app.get('/lijst/:id', function(request, response) {
    fetchJson('https://fdnd-agency.directus.app/items/f_users').then((users) => {
      fetchJson('https://fdnd-agency.directus.app/items/f_list/' + request.params.id + '?fields=*.*.*,houses.f_houses_id.poster_image.id,houses.f_houses_id.poster_image.width,houses.f_houses_id.poster_image.height').then((lists) => { 
      response.render('fav-lijst.ejs', {
        list: lists.data,
        users: users.data
      })  
     })
    });
  });

```
Hiernaast had ik ook een titel gemaakt met de bijbehorende data:

```
    <section class="lijst-titel">
        <h1 class="fav-h1"><%= list.title %></h1>
        <h2 class="fav-h2">"<%= list.description %>"</h2>
    </section>
```

![image](https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/f901d2aa-8c0f-4633-81f0-57d927c46d37)

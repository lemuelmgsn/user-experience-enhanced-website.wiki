## Ontwerpen:

Hieronder heb ik een schets gemaakt voor de pagina waar je je eigen beoordeling kan geven. 

Daarnaast hebben we met het groepje van Funda een soort analyse/ontwerp gemaakt voor de UI states en hoe we met client-side JavaScript de website kunnen enhancen.

<img src="https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/86ddaa32-527d-4636-88b1-125672cf958e" width="500" height="600">

<img src="https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/3002d4ce-3a90-47ef-b983-4bbd55d78cc5" width="500" height="600">


***


## Analyseren 22-2-2024

Deze dag hebben we een update/nieuwe date gekregen voor onze database zodat we data kunnen ophalen voor de komende componenten zoals: gebruikers, notities, en ratings.

Hierbij hebben we voor de ratings in de database getallen gekregen van 1-5 om een rating te maken. De waarde hiervan kunnen we dan gebruiken in om in JavaScript de sterretjes een value te geven en werkend te maken. Ik had toevallig met een ander project ongeveer hetzelfde gemaakt maar dan voor een slider. 

[Link naar de website](https://lemuelmgsn.github.io/look-and-feel-corporate-identity/)

[Link naar de repo](https://github.com/lemuelmgsn/look-and-feel-corporate-identity/blob/main/scripts/script.js)



```
let rangevalue = document.getElementById("myRange");
            let setvalue = document.getElementById("rangevalue");
            let imgchangevalue = document.getElementById("imgchange")
                //setvalue.innerHTML = rangevalue.value;
                //console.log(rangevalue.value)
    
            //Now will use oninput event.
            rangevalue.oninput = function() {
                let getvalue = rangevalue.value;
                setvalue.innerHTML = this.value;
                if (getvalue > 0 && getvalue < 26) {
                    imgchangevalue.setAttribute("src", "assets/b-RAIN landing page v3 1 (Gemiddeld).png")
                } else if (getvalue >= 27 && getvalue <= 49) {
                    imgchangevalue.setAttribute("src", "assets/b-RAIN landing page v3 2 (Gemiddeld).png")
                } else if (getvalue >= 50 && getvalue <= 73) {
                    imgchangevalue.setAttribute("src", "assets/b-RAIN landing page v3 3 (Gemiddeld).png")
                } else if (getvalue >= 74 && getvalue <= 97) {
                    imgchangevalue.setAttribute("src", "assets/b-RAIN landing page v3 4 (Gemiddeld).png")
                } else if (getvalue >= 98 && getvalue <= 99) {
                    imgchangevalue.setAttribute("src", "assets/b-RAIN landing page v3 5 (Gemiddeld).png")
                }
            };

            var button = document.querySelector("button");
            var element = document.querySelector("span");

            button.addEventListener("click", function() {
            element.classList.toggle("show");
            });
```

***


## Testen - Performance Audit

We hebben de opdracht gekregen om een performance audit te doen op je eigen project waar je images hebt staan. Dit doen we om de user experience te verbeteren. 

### Dit zijn de resultaten vóór de verbetering:

<img src="https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/afffaf81-9544-4ed5-bb3b-8f54fdd9c8d1" width="500" height="400">

<img src="https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/8a0b8e5c-9d7f-4f24-90da-f20ccb38e3f2" width="500" height="400">

### Dit zijn de resultaten na de verbetering:

<img src="https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/b52bb723-91d3-42e5-9059-2c0e1513b7cb" width="500" height="400">

<img src="https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/6532c983-cc44-4804-8141-d54b3716c2d4" width="500" height="400">

Hiervoor heb ik de ondestaande code toegepast:
```
            <div class="image">
                <picture>
                    <source srcset="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>?format=avif" type="image/avif"> 
                    <source srcset="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>?format=webp" type="image/webp"> 
                    <img class="house-image" src="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>" alt="image house"> 
                </picture>
```

***


## Bouwen - profielen met avatars

Ik heb met de nieuwe data in de database profielen gemaakt voor verschillende accounts. Hierbij heb ik de naam en avatar opgehaald uit de database zoals je hieronder kunt zien.


```
            <div class="beoordelingen">
                <p>Beoordelingen van: </p>
                <br>
                <ul>
                    <% users.forEach(user => { %>
                        <div class="user-list">
                            <img class="avatar-image" src="https://fdnd-agency.directus.app/assets/<%=user.avatar%>"> 
                        <li class="user-li"><%= user.name %></li>
                        </div>
                    <% }); %>
                </ul>
            </div>
```
![image](https://github.com/lemuelmgsn/user-experience-enhanced-website/assets/144004180/1c5e3f10-a676-4d39-9db4-db28229280d7)










# Analyseren
Binnen het groepje hebben we onderwerpen bedacht waarop je zou kunnen filteren. Deze hebben we onderverdeeld in exact en ambigue. Eerst begonnen we met gegevens die al in de API van whois.fdnd.nl staan. Vervolgens hebben we nog onderwerpen bedacht die hier niet in stonden.

<img src="https://user-images.githubusercontent.com/112859814/221125223-f1f9f603-29ca-421d-bfcb-2319b16fc413.jpg" alt="Verdeling onderwerpen" height=400px>


# Ontwerpen
Iedereen uit het groepje heeft een onderwerp gekozen en hiervoor zes schetsen gemaakt. Ik heb gekozen voor 'leeftijd'. Hier zijn mijn schetsen:

<img src="https://user-images.githubusercontent.com/112859814/221129126-b17a0358-88a2-4c94-b63b-ced1dee2d36e.jpg" alt="Eerste schetsen" height=400px>

## Schets 1
Eerst wilde ik de kalender maken. Hier had ik ook in Figma een design voor gemaakt. Uiteindelijk bleek dit helaas te moeilijk. Hier het design uit Figma:

<img src="https://user-images.githubusercontent.com/112859814/221129784-30516be9-1d1a-4f30-b773-117c17a08cfa.jpg" alt="Kalender in Figma" height=600px>

## Schets 2
Vervolgens ben ik dus een nieuwe schets gaan maken en daarna heb ik deze ook uitgewerkt in Figma:

<img src="https://user-images.githubusercontent.com/112859814/221130820-fe7ddc8d-3723-4aa8-88cd-34d61c4ba8e6.jpg" alt="Schetsen deel 2" height=400px><br>

<img src="https://user-images.githubusercontent.com/112859814/221131195-80d3bcaa-f1da-4729-aa6c-8eb1a70ac2eb.jpg" alt="Schets 2in Figma" height=600px>

# Bouwen
Als eerste heb ik `node.js` geïnstalleerd. Vervolgens heb ik het `index.js` bestand van de profile-card gekopieerd. Dit aangezien ik nog niet helemaal snap hoe ik dit zelf moet opbouwen.

Ik ben begonnen met de standaard style aanpassingen en de kleuren in variabelen te zetten in mijn css document.

Verder ben ik mobile-first gaan bouwen.

## Kaartje per student
Ik ben gestart met een heel simpel kaartje te maken voor elke student. Dit heb ik op de volgende manier gedaan:

```
<% squad.members.forEach(member => { %>
			<article>
				<% if (member.avatar) { %>
				<img src="<%- member.avatar %>" alt="Avatar van <%= member.name %>" />
				<% } else { %>
				<img src="images/placeholder.jpg" alt="Placeholder avatar" />
				<% } %>
				<div class="info-card">
					<h2><%= member.name%> <%= member.prefix %> <%= member.surname%></h2>
					<a href="https://github.com/<%= member.gitHubHandle %>"><%- member.gitHubHandle %></a>
				</div>
			</article>
		<% }) %>
```
Voor elke student (member) wordt een article gemaakt. Daarin zit een img, een naam en de link naar diegene zijn GitHub. De h2 en de a heb ik in een div gezet zodat ik deze samen kon stylen en bij elkaar kon houden.

Bij de img zit een if-else. Dit zorgt ervoor dat er een placeholder komt als iemand geen avatar heeft ingesteld. Dit heb ik overgenomen uit het voorbeeld van de uitleg.

## Sorteer menu
Aangezien ik begonnen met met de mobiele versie, heb ik een uitklap menu gemaakt. Dit heb ik gedaan met behulp van js.

```
let sort = document.querySelector(".options-title")
let menu = document.querySelector(".sort-filter")

sort.addEventListener("click", menuToggle)

function menuToggle() {
    menu.classList.toggle("sort-filter-show")
}
```

Als er genoeg ruimte is op het scherm, verdwijnt de uitklap functie en staan de sorteeropties al in beeld. De opties gebruiken hiervoor de link uit het `index.js` bestand en voegen daar vervolgens nog wat aan toe.

```
<a href="/?orderBy=name">Voornaam A-Z</a>
<a href="/?orderBy=name&direction=DESC">Voornaam Z-A</a>
<a href="/?orderBy=surname">Achternaam A-Z</a>
<a href="/?orderBy=surname&direction=DESC">Achternaam Z-A</a>
```

Er zit geen animatie in het opnieuw sorteren. Hierdoor oogt het misschien wat statisch, maar helaas had ik geen tijd meer om dit verder uit te zoeken.

## Media query's
Ik heb 3 breakpoints gemaakt. Elk breakpoint zorgt ervoor dat er een extra kolom komt met kaartjes. Dit heb ik gedaan door `grid-template-columns` te gebruiken. Bij elke breakpoint kwam er 1fr bij. Ik heb er hierbij voor gezorgd dat de kaartjes in de breedte meegroeien tot er een nieuwe kolom bij komt.

# Integreren
Ik heb weer gebruik gemaakt van cyclic aangezien we server side werken nu.

# Testen
Tijdens het bouwen ben ik continu al aan het testen of iets werkt. Bij aanpassingen in de lay-out, maar ook bij de sorteerfunctie in dit geval. Verder kijk ik ook altijd of mijn breakpoints goed werken.

Vanwege tijdsgebrek heb ik deze keer geen usertest kunnen doen.

Ik doe ook standaard nog een aantal testen op het gebied van toegankelijkheid.

## Lighthouse test
De lighthouse test gaf een score van 100.

<img src="https://user-images.githubusercontent.com/112859814/223148187-d24fa61f-7066-4fca-89cd-960b6c89a057.jpg" alt="Resultaten lighthouse test" height=400px>


## Contrast
Het contrast van de kleuren slaagt voor de AA criteria. En bijna alles voor de AAA.

<img src="https://user-images.githubusercontent.com/112859814/223148161-06a3b4cc-5d06-40a8-a22a-cded8c739458.png" alt="Resultaten contrast test paars op blauw" height=400px>
<img src="https://user-images.githubusercontent.com/112859814/223148166-0ca83ba3-da3e-4d5b-b0bc-f8e8f547f595.png" alt="Resultaten contrast test blauw op groen" height=400px>


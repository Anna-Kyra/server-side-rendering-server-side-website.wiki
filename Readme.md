> _Fork_ deze leertaak en ga aan de slag. Onderstaande outline ga je gedurende deze taak in jouw eigen GitHub omgeving uitwerken. De instructie vind je in: [docs/INSTRUCTIONS.md](docs/INSTRUCTIONS.md)

# Handprint foodprint calculator sprint 8
Dit project bestaat uit het maken van een web-applicatie, zodat kleine bedrijven hun handprint en footprint overzichtelijk kunnen zien. Hierbij moet de feitelijke situatie op een zo goed mogelijke manier worden gevisualiseerd.


## Inhoudsopgave

  * [Beschrijving](#beschrijving)
  * [Gebruik](#gebruik)
  * [Kenmerken](#kenmerken)
  * [Installatie](#installatie)
  * [Bronnen](#bronnen)
  * [Licentie](#licentie)

## Beschrijving
Deze webapplicatie is in opdracht van CrossmarX. Bij deze hand- footprint calculator moet de klant een goed overzicht hebben hoe milleuvriendelijk zijn bedrijf daadwerkelijk is. Hierbij zijn de volgende betrokkenen belangrijk om te vergelijken: medewerkers, aandeelhouders, leveranciers, klanten en de omgeving. Website op desktop is een pre, mobile niet.

Heb mij meer verdiept in het begrijpen hoe het back-end gedeelte werkt en de HTML structuur.

![MacBook Pro 16_ - 1](https://github.com/Anna-Kyra/server-side-rendering-server-side-website/assets/144000242/f1ed21da-be3a-4ded-b21d-525892272ee6)
![BODY2](https://github.com/Anna-Kyra/server-side-rendering-server-side-website/assets/144000242/f676abf6-6d94-4351-a83c-b4580cb886ff)
![BODY](https://github.com/Anna-Kyra/server-side-rendering-server-side-website/assets/144000242/eac9f3fa-0e60-4f19-ac76-74fefab0ecc0)
<!-- In de Beschrijving staat kort beschreven wat voor project het is en wat je hebt gemaakt -->
<!-- Voeg een mooie poster visual toe 📸 -->
<!-- Voeg een link toe naar Github Pages 🌐-->

### Backlog
* [Backlog klein](https://github.com/orgs/fdnd-agency/projects/26)
* [Backlog uitgebreid](https://github.com/users/KaanKalmi/projects/5/views/1)

### Userstories
* [Als consument wil ik een overzicht van alle bedrijven die ingevuld zijn](https://github.com/fdnd-agency/crossmarx/issues/16)
* [Als bedrijf wil ik een stakeholder kunnen toevoegen bij mijn eigen bedrijf](https://github.com/fdnd-agency/crossmarx/issues/19)
* [Als bedrijfseigenaar wil ik graag in 1 oogopslag kunnen zien hoe milieuvriendelijk mijn bedrijf is](https://github.com/fdnd-agency/crossmarx/issues/7)

## Gebruik
<!--Bij Gebruik staat hoe je project er uit ziet, hoe het werkt en wat je er mee kan. -->

## Kenmerken

De aangemaakte pagina's in node

```JS
// Home
app.get('/', function(request, response) {
    fetchJson(apiUrl + '/hf_sdgs').then((sdgData) => {
        // console.log(sdgData.data)
        response.render('index', {
            sdgs: sdgData.data,
            stakeholders: stakeholdersData.data,
            scores: scoresData.data,
            companies: companiesData.data
        })
    })
})
// Stakeholder pagina's
app.get('/dashboard', function(request, response) {
	response.render('dashboard')
})

app.get('/medewerkers', function(request, response) {
	response.render ('medewerkers')
})

app.get('/financiers', function(request, response) {
	response.render('financiers')
})

app.get('/leveranciers', function(request, response) {
	response.render('leveranciers')
})

app.get('/klanten', function(request, response) {
    fetchJson(apiUrl + '/hf_sdgs').then((sdgData) => {
        response.render('klanten', {
            sdgs: sdgData.data 
        })
    })
})

app.get('/omgeving', function(request, response) {
	response.render('omgeving')
})
```
<!-- Bij Kenmerken staat welke technieken zijn gebruikt en hoe. Wat is de HTML structuur? Wat zijn de belangrijkste dingen in CSS? Wat is er met Javascript gedaan en hoe? Misschien heb je een framwork of library gebruikt? -->

## Installatie
<!-- Bij Instalatie staat hoe een andere developer aan jouw repo kan werken -->


## Bronnen

## Licentie

This project is licensed under the terms of the [MIT license](./LICENSE).

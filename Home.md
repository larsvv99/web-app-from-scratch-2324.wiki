#
Welkom bij de web app from scratch wiki! Bekijk hier mijn verslag van de afgelopen 2 weken.

## HTML
De body van mijn HTML bestaat uit een `<header>`, `<main>` en een `<footer>` eigenlijk zoals vrijwel altijd zo is. 

### Header
In de `<header>` staat mijn naam en een `<label>` met daarin een `<input type="checkbox">` om het thema van de site te veranderen.

### Sections
De `<main>` bevat vervolgens vier `<sections>`. de eerste en de derde `<section>` bevatten een `<ul>` met daarin `<buttons>` die de gegevens van mijn eend tevoorschijn toveren. 

De tweede `<section>` heeft de badeend en de gegevens in zich zitten, hiervoor heb ik een `<figure>`, `<img>` en een `<figcaption>` gebruikt. 

De vierde `<section>` bevat twee `<articles>` met daarin wat informatie die opgehaald van uit een API en een JSON-file.

### Footer
De `<footer>` bevat een knop om weer naar de bovenkant van mijn website te gaan.

## CSS

### Custom properties
Voor de kleuren en de font-style heb ik gebruik gemaakt van custom properties, hierdoor houdt ik consistentie in mijn CSS en kan ik gemakkelijk de style wijzigen van de pagina.

<img width="426" alt="Scherm­afbeelding 2024-02-13 om 23 57 38" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/32792f66-6ac0-45ba-b11c-a8df469a4936">

### Flex-box 
Voor het positioneren van elementen maak ik gebruik van flex-box. Ik vind dit voor mij nu het duidelijkste werken. Uiteindelijk als ik flex-box goed onder de knie heb, wil ik ook gebruik maken van grid. 

<img width="312" alt="Scherm­afbeelding 2024-02-14 om 09 17 50" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/b7d2b33f-7b85-414b-bf6b-8bc68d4a67fb">

### Media queries
Om mijn site responsive te maken kan ik niet alleen gebruik maken van flex-box, sommige elementen moeten ook verplaatsen om ruimte te creëren voor andere elementen. Hiervoor maak ik gebruik van de media queries `@media`. In mijn voorbeeld laat ik het bad eendje naar de zijkant verplaatsen om zo ruimte te maken voor bordje met daarin de data.

<img width="386" alt="Scherm­afbeelding 2024-02-14 om 09 15 38" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/4be9a4f0-9e84-4486-99dc-0c3a75bdbf79">

### Animaties
Als laatste om de gebruiker wat meer feedback te geven en wat meer uitstraling aan de site te geven maak ik gebruik van animaties. De animatie die je in dit voorbeeld ziet is een scrol animatie. Wanneer het element 100px in beeld komt, begint de animatie en hoe ver je in de animatie zit wordt bepaald door hoe ver je hebt gescrold.

<img width="386" alt="Scherm­afbeelding 2024-02-14 om 09 16 09" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/86c2244a-1f02-4380-b43b-7023deda8d6f">

## Javascript

### JSON-file ophalen
In mijn code hieronder haal ik een JSON-file op van mijn eigen Github pages. Wanneer er ergens iets fout gaat, wordt er een melding gegeven met daarin de status. Als alles goed verloopt wordt er gekeken naar of de checkbox aan of uit staat. Aan de hand daaraan wordt gekeken welke info er wordt meegestuurd. 

<img width="600" alt="Scherm­afbeelding 2024-02-14 om 09 33 37" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/67a23d57-45c8-4005-b7af-8ed6e22e7230">

### Unsplash API
Ook heb ik een API gebruikt voor het verkrijgen van willekeurige foto’s van mensen. Deze worden telkens opnieuw geladen wanneer de pagina opnieuw geladen wordt.

<img width="600" alt="Scherm­afbeelding 2024-02-14 om 10 19 07" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/564093ff-ec52-4fd8-bc98-75a3bcd20a14">

### Info kaartje
In deze functie wordt er gekeken naar stellingen, zo wordt er eerst gekeken of het tekst vak al zichtbaar is, dan wordt er gekeken of de tekst hetzelfde is of niet. Als dan het kaartje zichtbaar is en de tekst hetzelfde is als daarvoor, wordt het tekst vak niet meer laten zien.

Als de tekst anders is of het kaartje nog niet zichtbaar is wordt de animatie toegevoegd aan het element.

<img width="600" alt="Scherm­afbeelding 2024-02-14 om 09 38 38" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/63411add-b147-4b39-9325-10f8d7299f8f">

### Site thema
Bij de laatste functie kijk ik of de input checkbox checked is of niet wanneer de input checked is wordt er een ander thema ingeladen.

<img width="600" alt="Scherm­afbeelding 2024-02-14 om 09 36 50" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/9ddf1bfa-2a15-4428-a0db-28777e062007">



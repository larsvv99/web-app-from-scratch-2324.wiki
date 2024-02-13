## Data uit een JSON-File 

Informatie vanuit een JSON-file halen is iets wat ik nog niet vaak gedaan heb. Iets nieuws dus wat ik wil leren. Allereerst ben ik de gegevens gaan halen uit een waarde die ik aanmaak in Javascript zelf (1). Om zo te kijken hoe ik bepaalde gegevens ophaal. 

<img src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/150e299c-2c87-4ff5-8b72-c2e295855e2b" alt="Image Alt Text" width="300">

Vervolgens ben ik de gegevens gaan halen uit een lokale JSON-file (2) eigenlijk is dit precies hetzelfde als hierboven alleen staan de gegevens dan niet in het JS-bestand zelf, maar in een JSON-file.    

<img width="300" alt="Scherm­afbeelding 2024-02-13 om 08 36 48" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/c8d885e2-2c82-46c3-84ba-80f10b4ef34f">

Nadat ik ook JSON-file heb geüpload naar Github, kan ik nu ook de gegevens van mijn Github pages afhalen. Dus in plaats van het lokaal ophalen van de gegevens gebeurt dit nu via een request naar de server mijn github pages om zo de benodigde data op te halen.

<img width="965" alt="Scherm­afbeelding 2024-02-07 om 10 06 20" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/bec495d7-a26a-41b6-b950-0c300c872648">

## Positionering van het bad eendje  

Bij de positioneren van de img van het bad eendje, kwam ik tot het volgende probleem. Wanneer ik op één van de buttons klik, verplaatst de bad eend een stuk naar links en wijzigt hij van grootte. Daarbij komt ook nog dat hij van rechts naar link schiet in plaats van dat dat soepel verloopt.
 
<img width="400" alt="Scherm­afbeelding 2024-02-07 om 11 50 50" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/f6ef2e44-3b82-43e4-bc67-3f4b6005f02b">
<img width="379" alt="Scherm­afbeelding 2024-02-07 om 11 51 05" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/fef51e2d-1985-4463-b472-0a4e9090f6c5">   

Dat ziet er dus zo uit. Dit komt omdat de figcaption die in de figure staat van `display: none` naar `display: block` gaat. Hierdoor wordt de figure waar ook de img in staat breder en de img heeft een percentage als width waardoor deze dus mee schaalt. Hierdoor moet ik dit gaan oplossen op een andere manier.

<img width="520" alt="Scherm­afbeelding 2024-02-07 om 11 50 01" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/d5dbc4f0-dfe3-4683-b608-555bc4067438">

Vervolgens was mijn idee om een `position: relative` op de figure te zetten en een `position: absolute` op de img te zetten. Hierdoor komt alleen de section zonder vulling te zitten waardoor de buttons die in de derde section naar boven verplaatsen. Wat voor mij uiteindelijk als oplossing werkte was in plaats van de img op `position: absolute` te zetten dit voor de figcaption te doen. 

## Scrollanimatie
Ook wilde ik een scrollanimatie verwerken in de site, ik ben gaan zoeken op internet hoe dat mogelijk zou kunnen en kwam uit bij dit artikel, het eerste voorbeeld lukte me om te implementeren in mijn eigen site, toch wilde ik het anders hebben en zoals het tweede deel die te zien is in het voorbeeld hieronder. Uiteindelijk is dit mij niet gelukt. 

<img width="500" alt="Scherm­afbeelding 2024-02-08 om 17 30 05" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/803df96b-6f96-463c-b795-07def0cd79d2">

Uiteindelijk heb ik dankzij Kevin die met 3 CSS code hetzelfde voor elkaar bootste als ik met veel meer code had een idee om animaties toe te voegen aan mijn individuele site. Dat door middel van: `animation:; animation-timeline: view(); 

<img width="381" alt="Scherm­afbeelding 2024-02-13 om 22 31 38" src="https://github.com/larsvv99/web-app-from-scratch-2324/assets/112852815/fdc1c1b4-3af8-427c-90ac-37ea335b2b33">





Link naar [project board](https://github.com/Knetters/performance-matters-optimized-website/projects?query=is%3Aopen)

Link naar [main reposetory](https://github.com/Knetters/performance-matters-optimized-website)

Link naar [gezamelijke wiki](https://github.com/Knetters/performance-matters-optimized-website/wiki/Gezamenlijke-wiki-%F0%9F%91%A8%E2%80%8D%F0%9F%91%A9%E2%80%8D%F0%9F%91%A6)

## Analyseren
### Opdracht
UltiTV wil graag een redesign voor hun commentators dashboard om tijdens wedstrijden de score bij te houden en zichzelf in te lezen over de informatie van de spelers. De bedoeling in deze sprint is om rekening te houden met de performance van de website, zodat bijvoorbeeld de laad snelheid niet vervelend is voor de gebruiker. 

### Userstory

1. As a commentator I want to be able to see the basic details about a single game I will be commentating on, so that I can prepare in advance <br>
2. As a commentator I want to be able to see information about a player, so I can enrich my commentary during the live stream.

### Definition of done

<img width="934" alt="Schermafbeelding 2023-05-10 om 10 49 34" src="https://github.com/sannevanseeventer/the-web-is-for-everyone-interactive-functionality/assets/112857444/ac3b7263-9412-442e-bf38-a26edd76484c">

### Teamcanvas
Voor deze sprint hebben wij gezamenlijk een teamcanvas ingevuld. We hebben hierdoor een fijne start gemaakt met het verdelen van de rollen en inzicht in de verwachtingen van elkaar. 

<br>

![ultitvv-42](https://github.com/sannevanseeventer/the-web-is-for-everyone-interactive-functionality/assets/112857444/216eae78-5006-42fb-9b90-aa669315239a)


Tijdens deze fase heb ik samen met mijn groepje meerdere onderdelen geanalyseerd. Wij hebben een project board en team canvas gemaakt.

[Link naar team canvas en project board ](https://github.com/Knetters/performance-matters-optimized-website/wiki/Gezamenlijke-wiki-%F0%9F%91%A8%E2%80%8D%F0%9F%91%A9%E2%80%8D%F0%9F%91%A6#teamcanvas)

Verder hebben wij een duidelijke taakverdeling gemaakt. Hier hebben wij vooral gekeken naar de kwaliteiten van iedereen. Doordat wij dit zo hebben onderverdeeld konden wij ver komen in ons project.

## Ontwerpen

In de ontwerpfase hebben wij eigenlijk samen geanalyseerd wat wij voor design neer wilde gaan zetten. Eerst was het idee om te het design van Thomas en mij te combineren tot een ontwerp. Hier liepen wij tegen wat moeilijkheden aan waardoor wij ervoor gekozen hebben het project vanuit nul te starten. Wij hebben samen inspiratie gezocht op het internet zodat wij duidelijk hadden staan welke richting wij op wilde. Vervolgens is Sanne een ontwerp gaan maken in figma.

<img width="882" alt="image" src="https://github.com/milanrolie/performance-matters-optimized-website/assets/112857190/1ff8aa75-2f96-4e97-a0d4-915a56a66607">

Hier hebben wij samen een feedback ronde op gedaan om het ontwerp definitief te maken. 

Na deze feedbackronde hebben wij verschillende opties neergezet die wij wilde gaan bouwen.


## Bouwen

Om te bouwen hebben wij eerst besloten een skelet van de website neer te zetten. Ook hebben wij als eerste variabelen aangemaakt van spacing, kleur en fonts.
In de styleguide is te zien hoe alles is opgebouwd. Dit skelet hebben wij opgebouwd met een grid met compartimenten. Wij hebben ervoor gekozen om de grid onderdelen op te delen in verschillende code bestanden. Hierdoor konden wij als groepje zonder problemen in dezelfde branche werken zonder dat wij issues kregen. 

In [deze code](https://github.com/Knetters/performance-matters-optimized-website/wiki/Gezamenlijke-wiki-%F0%9F%91%A8%E2%80%8D%F0%9F%91%A9%E2%80%8D%F0%9F%91%A6#bouwen) is te zien hoe de homepagina is opgezet met meerdere bestanden die ingeladen worden.

verder hebben wij bij het bouwen de functionaliteiten van de vorige projecten verwerkt. Dit houdt in dat alle gegevens door een API ingelezen worden en weergegeven worden in het dashboard. De CSS hebben wij onderverdeeld met kopjes zodat iedereen op de juiste plek te werk ging.

## Testen
Tijdens het posten is er een hoop getest. In eerste instantie kwam de nieuwe data niet goed binnen. Ook moest je alle data die gevraagd wordt pushen. Ook als je die data niet wil opslaan. Voor het toevoegen van een speler heb je niet altijd een vraag en een antwoord als je alleen maar een nieuwe speler wil toevoegen.

De vorm van de partial met de score er in is anders dan de rest van de partials. Dit komt omdat het een SVG bestand is. Het was heel erg passen en meten omdat niet overal de gap even breed was. Het heeft veel testen en veel CSS'en gekost om dit op te lossen maar uiteindelijk is dit gelukt.

## Integreren

Ons project is opgezet in github, wij hebben samen in een branche gewerkt. Hierbij was communicatie erg belangrijk zodat wij geen conflicten hadden tijdens het werken aan t project. Verder zijn alle partials los opgebouwd en zou het makkelijk zijn om de verschillende onderdelen op andere plekken neer te zetten mocht de opdrachtgever dat willen. 


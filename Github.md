# Performance test
De performance test resultaten voor [Github](https://github.com/) laten een sterke score van 97 zien voor desktop en een lagere score van 50 voor mobiel. Dit suggereert dat de desktopversie van de website goed geoptimaliseerd is voor prestaties, terwijl er ruimte is voor verbetering op mobiele apparaten. 

Het benadrukt het belang van het optimaliseren van de mobiele gebruikerservaring om een goede performance op alle apparaten te garanderen, gezien het groeiende aantal mobiele gebruikers. Het is raadzaam om specifieke details van de testresultaten te analyseren en gerichte optimalisatiestrategieën toe te passen om de mobiele prestaties te verbeteren.

### Desktop
<img src="https://github.com/KaanKalmi/S10-break-the-web/assets/144000125/69787b20-f398-47a8-a23b-518a3de7c777" width=1080px>

### Mobile
<img src="https://github.com/KaanKalmi/S10-break-the-web/assets/144000125/c80be8e9-19f3-45f9-aafb-50cc03f3b1fc" width=1080px>

# Wat je kan verbeteren:
### LCP
LCP staat voor Largest Contentful Paint en is een belangrijke metriek binnen de Core Web Vitals van Google. Het meet de laadtijd van het grootste zichtbare element op de pagina, zoals een afbeelding, video of blok tekst. Een optimale LCP zorgt voor een snelle en responsieve gebruikerservaring, wat essentieel is voor het behouden van gebruikers en het verbeteren van de algehele prestaties van de website.

Om de LCP te optimaliseren, zijn er verschillende strategieën die kunnen worden toegepast:
- Optimalisatie van afbeeldingen en media: Het verkleinen en optimaliseren van afbeeldingen en andere media op de pagina kan de LCP verbeteren. Dit omvat het gebruik van efficiënte afbeeldingscompressie, het kiezen van het juiste bestandsformaat (bijvoorbeeld WebP voor ondersteunde browsers) en het implementeren van lazy loading om afbeeldingen pas te laden wanneer ze nodig zijn.
- Prioriteren van kritieke inhoud: Door de cruciale inhoud die nodig is voor de initiële weergave van de pagina te identificeren en te prioriteren, kan de LCP worden verbeterd. Dit omvat het optimaliseren van de HTML-structuur om belangrijke inhoud eerst te laden en het minimaliseren van renderblokkeringen door CSS en JavaScript.
- Verwijderen van renderblokkerende bronnen: Het minimaliseren van het gebruik van renderblokkerende bronnen, zoals JavaScript en CSS die het renderen van de pagina vertragen, kan de LCP verbeteren. Dit kan worden bereikt door het minimaliseren en optimaliseren van CSS en JavaScript-bestanden, evenals het implementeren van technieken zoals het uitstellen van niet-kritieke JavaScript en het gebruik van asynchrone of defer-attributen.
- Efficiënte bronnenlevering: Door gebruik te maken van caching, Content Delivery Networks (CDN's) en andere efficiënte bronnenleveringstechnieken kan de LCP worden verbeterd door de laadtijden van statische bronnen te verminderen.

Door deze strategieën toe te passen, kan GitHub.com de LCP optimaliseren en zorgen voor een snellere en responsievere gebruikerservaring voor alle gebruikers, ongeacht het apparaat dat ze gebruiken.

# Hoe kan je features uitzetten in de browser?

- Voor JavaScript: Meestal kun je JavaScript uitschakelen via de instellingen van je browser. In Chrome kun je bijvoorbeeld naar de instellingen gaan, dan naar "Privacy en beveiliging" > "Site-instellingen" > "JavaScript" en daar JavaScript uitschakelen voor alle sites of specifieke sites.
- Voor afbeeldingen: In Chrome kun je naar de instellingen gaan, dan naar "Privacy en beveiliging" > "Site-instellingen" > "Afbeeldingen" en daar afbeeldingen uitschakelen.
- Voor caching of cookies: Ga naar de instellingen van je browser en zoek naar opties met betrekking tot caching en cookies. Meestal kun je deze in- of uitschakelen via privacy- of beveiligingsinstellingen.

Na het uitzetten van 1 van de features doen wij opnieuw de performance test:
Hierbij gebruiken wij de ingebouwde ontwikkelaarstools van je browser. 
In Chrome kun je de ontwikkelaarstools openen door op F12 te drukken (of met de rechtermuisknop te klikken en "Inspecteren" te selecteren), en dan naar het tabblad "Lighthouse" te gaan. Hier kun je verschillende performance tests uitvoeren, zoals het meten van de laadtijd, het identificeren van ongebruikte JavaScript en het analyseren van de websiteprestaties. 

Door een functie uit te schakelen en vervolgens een performance test uit te voeren, kun je de impact van die functie op de prestaties van de website beoordelen en mogelijke optimalisaties identificeren.

# Welke problemen kunnen features veroorzaken?
Verschillende browserfuncties kunnen verschillende problemen veroorzaken met betrekking tot de prestaties van een website. Hier zijn enkele veelvoorkomende problemen die bepaalde functies kunnen veroorzaken:

### JavaScript:
- Overmatig gebruik van JavaScript of niet-geoptimaliseerde JavaScript-code kan de laadtijden van een website vertragen en de verwerkingssnelheid op de client-side verminderen.
- Te veel scripts die synchroon worden geladen, kunnen de paginalaad vertragen omdat de browser moet wachten tot elk script is geladen en uitgevoerd voordat het doorgaat met het laden van de rest van de pagina.
- Zware JavaScript-bibliotheken of frameworks kunnen de paginalaadtijd aanzienlijk vertragen, vooral op apparaten met beperkte middelen zoals mobiele apparaten.
### Afbeeldingen:
- Grote of niet-gecomprimeerde afbeeldingen kunnen de laadtijd van een pagina verlengen, vooral op langzame netwerkverbindingen of mobiele apparaten.
Het laden van veel afbeeldingen tegelijkertijd zonder gebruik te maken van lazy loading kan de laadtijden van een pagina vertragen.
### CSS:
- Overmatig gebruik van CSS of niet-geoptimaliseerde CSS-regels kan de rendertijd van een pagina vertragen, vooral als de browser extra tijd nodig heeft om de CSS te berekenen en toe te passen.
- Onnodige CSS-regels of stijldefinities voor niet-gerenderde elementen kunnen de laadtijd van een pagina verhogen omdat de browser onnodige stijlberekeningen moet uitvoeren.
### Caching en cookies:
- Onjuist gebruik van caching en cookies kan de prestaties van een website negatief beïnvloeden door extra overhead toe te voegen aan de netwerkverzoeken en de serverresponsen.
- Te veel cookies of grote cookies kunnen de netwerkprestaties vertragen en de algehele laadtijden van de website beïnvloeden.
### Netwerkverzoeken:
- Te veel netwerkverzoeken naar externe bronnen, zoals scripts, afbeeldingen of API's, kunnen de laadtijden van een pagina vertragen, vooral op netwerken met hoge latentie of beperkte bandbreedte.
- Door deze problemen aan te pakken en browserfuncties te optimaliseren, kunnen de prestaties van een website worden verbeterd en een betere gebruikerservaring worden geboden.
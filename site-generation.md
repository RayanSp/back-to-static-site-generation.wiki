# Analyseren

## SSR Server Side Rendering
>Mohamed 

Voordelen:

- Snelheid: De laadtijd voor gebruikers is snel omdat de pagina al op de server wordt gegenereerd voordat deze naar de gebruiker wordt verzonden.
- SEO-vriendelijk: Deze methode is gunstig voor zoekmachineoptimalisatie (SEO) omdat zoekmachines de inhoud gemakkelijker kunnen lezen.

Nadelen:

- Serverbelasting: De server wordt zwaarder belast omdat deze elke aanvraag moet afhandelen door de pagina te genereren. Hierdoor kan je vertraging krijgen in de pagina laad prestaties.
- Traagheid tussen pagina's: Door de toegenomen belasting van de server kan de reactietijd tussen pagina's in traag worden, dus de gebruikservaring is dan wel wat minder.

## Client-side-rendering 
> Rayan 

**Nadelen**

 - Laadtijd: _Javascript bestanden en frameworks moeten eerst gedownload worden, dit kan zorgen voor een langere laadtijd_

 - SEO-problemen: _Er kunnen problemen zijn om de pagina correct in te delen, omdat JS eerst geladen moet worden_

 - Toegankelijkheid (Lage internetsnelheid gebruikers): _Gezien alles op de client wordt gerenderd, kan het lang duren voordat een pagina wordt geladen door bijvoorbeeld een lage internetsnelheid van de gebruiker_

**Voordelen**

 - Server hoeft minder te genereren: _De server hoeft geen HTML te generen omdat dat op de client wordt gedaan_

 - Goede performance: _Als er geen data ingeladen hoeft te worden, zorgt het renderen op de client voor goede performance_

 - Schaalbaarheid: _Omdat het meeste op de client wordt gerenderd, focust de server zich op gegevens en hoeft die minder aandacht te besteden aan het generen van HTML_


## SSG Static Site Generation
>Mokhtar

### Voordelen

- Performance, Statische site generatie zorgt ervoor dat pagina's van tevoren geladen zijn ipv het moment dat de gebruiker er om vraagt.
Dit zorgt ervoor dat deze pagina's over het algemeen sneller laden.

- Hosten, Vanwege de lichte laad is het goedkoper en makkelijker om te hosten. Ook is het simpeler vanwege minder integratie en opties zoals Github Pages.

- SEO, Vanwege de aanpasbaarheid en vrijheid van SSG is het makkelijk om SEO helpende componenten te gebruiken om een hogere SEO te krijgen.

### Nadelen

- Build time, Vanwege de manier van renderen moet een pagina opnieuw gebouwd worden als er nieuwe content word toegevoegd, dit betekent
dat je geen realtime updates kan maken en je gebruikers vaak moeten wachten om nieuwe content te zien.

## ISR Incremental Static Generation
>David

**Voordelen:**
SG zorgt voor snellere bouwtijden door alleen de inhoud bij te werken die sinds de laatste build is gewijzigd. Dit kan vooral handig zijn voor sites met een grote inhoud die regelmatig veranderen.

**Nadelen:**
Hoewel ISG de bouwtijden voor het wijzigen van code kan versnellen, kan het ook de bouwtijden verlengen als er veel soorten verschillende dynamische inhoud zijn die moeten worden bijgewerkt.

# Conclusie 

Wij kiezen client side rendering omdat we statische site generatie willen gebruiken voor de betere performance en het makkelijkere hosten waar mogelijk. We hebben voor de website weinig componenten die gebruik maken van real time data vandaar dat dat een goede optie is. Wel willen wij waar real time data nodig is server side rendering gebruiken.

### Huidige performance 

![image](https://github.com/MokhtarAkle/back-to-static-site-generation/assets/45001009/32181b24-fe98-433b-9ea6-ea93166f6404)
![image](https://github.com/MokhtarAkle/back-to-static-site-generation/assets/45001009/8b33d80f-d43a-45c7-9e54-442cda57eaf1)

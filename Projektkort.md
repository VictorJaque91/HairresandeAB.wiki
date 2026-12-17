# Projektkort – Hårresande AB

## Syfte
Syftet är att utveckla ett enkelt bokningssystem för frisersalongen Hårresande AB. Systemet ska hjälpa Britt-Marie att hantera kunder och bokningar, undvika dubbelbokningar och hålla koll på betalningar.

## Mål
Målet är att skapa ett fungerande system där kunder själv kan registrera sina uppgifter, boka tider hos frisörerna, se vilka tider som är lediga och välja behandlingar.

## Målgrupp
- Britt-Marie – ansvarar för kunder, bokningar och betalningar.
- Frisörerna Ronny, Kim och Laila – behöver se sina bokningar med arbetstider, kunduppgfiter och vilken behandling kunden har bokat.
- Kunderna – behöver kunna boka en tid hos rätt frisör och även kunna avboka.

## MVP
1. Registrera kund – Kunden kan registrera sig med namn, telefonnummer och e-postadress.
2. Välja frisör – Kunden kan välja vilken frisör den vill boka hos.
3. Välja behandling – Kunden kan välja vilken behandling den vill ha, exempelvis klippning, färgning eller slingor.
4. Visa lediga tider – Systemet visar tillgängliga tider baserat på vald frisör och behandlingens längd.
5. Boka tid – Kunden kan välja en ledig tid och bekräfta sin bokning.
6. Avboka tid – Kunden kan avboka en befintlig bokning.

Vi prioriterar dessa funktioner eftersom de löser salongens viktigaste problem. Övriga funktioner får vänta tills MVP:n fungerar.

## Metod

**Kanban** eftersom projektet har en kort tidsram och vi behöver kunna ändra prioriteringar under arbetets gång. När vi upptäcker att en funktion är viktigare kan vi flytta upp den i backloggen utan att behöva vänta på en ny sprint. Vi använder en gemensam tavla för att följa arbetet och fokuserar på att slutföra en uppgift innan vi börjar med nästa. Vi har regelbundna avstämningar för att följa upp arbetet och förbättra vårt arbetssätt.

## Roller
- En person ansvarar för att prioritera backloggen utifrån Britt-Maries behov.
- En person ansvarar för att följa upp arbetsflödet och se till att Kanban-reglerna följs.
- Alla fem gruppmedlemmar deltar i utvecklingen, testningen och granskningen av koden.
- Alla bidrar till projektets dokumentation och slutdemo.

## Definition of Done
- Funktionen fungerar enligt Acceptance Criteria.
- Koden är granskad och mergad via Pull Request.
- GitHub Actions-pipelinen är grön.
- Funktionen är testad.

## Avgränsning
Vi kommer inte att utveckla:
- Riktiga betalningar.
- Utskick av SMS eller e-post.
- Personlig inloggning eller användarkonton.
- Statistik eller ekonomiska rapporter.
- Ingen avancerad behörighetskontrol.

## Regler för flödet
- WIP limit: högst 2 uppgifter i Pågår och 2 i Granskas.
- Vi hämtar alltid den högst prioriterade uppgiften från Backloggen.
- Vi granskar pågående Pull Requests innan vi startar för många nya uppgifter.
- Vi uppdaterar tavlan när uppgifternas status ändras.
- Vi har regelbundna avstämningar för att prioritera om backloggen och genomföra retrospektiv.
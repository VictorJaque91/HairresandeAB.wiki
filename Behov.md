Behoven kommer från kundcaset, där Britt-Marie beskriver hur salongen fungerar i dag: kalenderbok, Excel-ark och post-it-lappar. Hon driver salongen tillsammans med frisörerna Ronny, Kim och Laila. Hon vill därav ha ett program som kan hjälpa henne organisera bättre.

## Behov per roll

| Roll | Behov | Problemet bakom | Issue |
|---|---|---|---|
| Britt-Marie | Registrera kunder med namn, telefon och e-post | Kunduppgifterna är utspridda i kalenderbok, Excel och på lappar. | #6 |
| Britt-Marie | Söka fram en kund | Tre kunder heter Anna Andersson och förväxlas. | #8 |
| Britt-Marie | Se dagens bokningar med kund, frisör, behandling och betalstatus | Det finns ingen samlad överblick, så hon måste ringa kunder för att kontrollera bokningar. | #10 |
| Britt-Marie | Se om en kund har betalat | Laila har en låda full med kvitton, och ingen vet vem som har betalat. | #7 |
| Frisör | Välja frisör och se dens lediga tider | Det är oklart vem som ska klippa vem och när. | #3, #4 |
| Frisör | Boka en kund på en ledig tid | Bokningar försvinner ur kalendern. | #2, #14 |
| Frisör | Inte kunna dubbelboka | Ronny bokade in två kunder samtidigt, båda för en färgning på tre timmar. | #5 |
| Frisör | Välja behandling, med olika tid och pris | Kim bokar ibland 15 minuter för en helt ny frisyr. | #9 |
| Frisör | Registrera betalning med kort eller Swish | Betalningar skrivs inte upp någonstans, bara kvitton i en låda. | #12 |
| Frisör | Avboka en kund | En bokning som inte blir av blockerar tiden. | #13 |
| Frisör | Logga in och se sina egna bokningar | Det är oklart vem som ska klippa vem och när, och vem som har registrerat vad. | #19 |
| Britt-Marie | Se kalendern framåt | Hon vill kunna planera kommande dagar, inte bara dagens. | #11 |
| Kund | Boka själv | Kunden måste ringa salongen. Britt-Marie säger att det får vänta. | ingen issue än |

## Antaganden

> Britt-Marie säger inte hur man skiljer kunder med samma namn åt. Vi antar att telefonnumret är unikt per kund, och att en sökning visar telefon och e-post så att man ser vem som är vem. Det frågar vi henne om när hon ser första versionen.

> Vi antar att varje behandling har en fast tid och ett fast pris, och att bokningen får behandlingens tid. Då kan ingen boka 15 minuter för en färgning.

> Vi antar att en bokning gäller en kund, en frisör och en behandling.

> Betalning registreras bara i systemet (kort eller Swish markeras som betalt). Systemet tar inte emot riktiga betalningar, enligt avgränsningen i uppgiften.

> Britt-Marie säger inget om inloggning. Vi antar att varje frisör vill se sina egna bokningar. Inloggningen är enkel och bara för personalen. Den kopplas inte till några externa tjänster, enligt avgränsningen i uppgiften.

> I första versionen använder bara personalen systemet. Kunderna bokar själva längre fram.

## Uppdelning

Området *bokningar* var för stort för en story, så det delades upp så att varje del ger frisörerna något att använda:

1. välja frisör (#3)
2. se lediga tider hos vald frisör (#4)
3. lägga till en bokning i kalendern och koppla den till en kund (#2, #14)
4. inte kunna dubbelboka (#5)
5. avboka en kund (#13)
6. kunden bokar själv (får vänta).

Området *betalningar* delades också upp: registrera betalning med kort eller Swish (#12) och se om en kund har betalat (#7).

En uppdelning efter teknik ("bygg databasen", "bygg formuläret") ger delar som ingen i salongen har nytta av förrän alla är klara.

## Prioritering

> Att lägga till kunder kom först (#6), eftersom det inte går att boka någon som inte finns i systemet. Sedan kom att välja frisör, se lediga tider och boka (#3, #4, #2, #14), eftersom bokningar är kärnan i Britt-Maries problem. Det är klart.
>
> Näst högst prioritet är att hindra dubbelbokningar (#5) och behandlingar med rätt tid (#9). Det är de problem Britt-Marie tydligast beskriver, och utan dem kan systemet fortfarande ge samma fel som kalenderboken. Därefter kommer betalningar (#12, #7), som Britt-Marie säger är viktigast av allt, och dagens överblick (#10), som samlar kund, frisör, behandling och betalstatus.
>
> Avbokning (#13) låg först längre ner, men vi valde att göra den tidigare. När bokningar väl går att lägga in behöver de också gå att ta bort, annars blir en felaktig bokning kvar och blockerar frisörens tid.
>
> Inloggning (#19) finns inte i Britt-Maries önskemål, men vi valde att lägga till den eftersom vi vill göra det enklare för varje frisör att se sina bokade tillfällen. Den kommer efter dubbelbokningar (#5), eftersom en dubbelbokning skadar salongen direkt, medan risken med ett öppet system är mindre i en första version. Beslutet finns i Uppföljning.
>
> Det här får vänta: kundsök (#8), kalendern framåt (#11) och att kunderna bokar själva. De är viktiga, men löser inte de problem som orsakar mest skada i dag.
# Märken

Märken är viktigt för scouterna. De viktigaste att hålla reda på är bevismärken som talar om vilka behörigheter man har. För sjöscouter kan dessa inkludera Skeppar-märken av olika grad.

Man kan via skojjt föra bok över vilka delar av märken som en scout tagit, om märket delats ut osv.

### Börja med märkeshantering

1. Först måste märket finnas registerat och definierat.
   Detta görs av administratören eller andra personer som fått rollen
   kåradministratör i Skojjt, se sektion på slutet av denna sida.


   Kårens märken hittar du genom att på första sidan

   ![start-bild](images/marken-start.png)

   klicka på knappen märken och då får du upp:

   ![kår-bild](images/marken-kar.png)

   där du kan se momenten genom att klicka på `Visa`.


2. Nästa steg är att märket registeras på en avdelning och termin där scouten är medlem.
   På närvaro-sidan som listar alla avdelningar, kan man välja vilka märken som avdelningen skall jobba på denna termin:
   ![avdelnings-val](images/marken-avdelningar.png)

   Ledare på en avdelning (läs om hur man
   registrerar ledare [här](Hur-man-rapporterar-närvaro-som-avdelningsledare))
   finns ej med på listan över personer på en avdelning för ett visst märke.
   För att hålla reda på märkenför ledare, kan man välja att göra en speciell avdelning
   som bara finns i Skojjt som heter `"Övriga märken"` där de kan registreras.
   Notera att ledare måste registreras att **inte** vara ledare på denna avdelning.
3. För att spara avklarade moment, skall man sedan trycka på knappen för resp. märke på raden med närvaro
   för avdelning. Man får då upp en lista med scouter och moment liknande vad man har för närvaro.

   ![avdelnings-rapport](images/marken-avdelning-rapport.png)

   Där kan man kryssa för de moment som klarats av.
   För att få förklaring på moment, tryck på knappen "Märkesinfo".

   ![märkesinfo](images/markesinfo.png)

   Alla ändringar måste sparas manuellt. När ett moment går det inte att ändra, så var försiktig med att spara och dubbelkolla att allt är rätt.
   All godkännande av moment lagras med vem som godkänt och när.

4. Efter att minst ett moment är bokfört på scouten, vet systemet om att scouten håller på med märket.
   Man kan då gå till en personlig sida för detta märke och denna scout, antingen genom att klicka på
   scoutens namn i listan för märket, eller genom att gå till scoutens sida och välja knappen märken och trycka på resp. märke.

   ![personlig](images/marken-person.png)

   På denna sida syns alla moment, inkl. lång text och vilka moment som godkänts
   och av vem.

   Översiktsidan för en scout visar vilka märken som är klara eller påbörjade:

    ![personlig översikt](images/marken-person-oversikt.png)


### Godkänna administrativa delar av märken

När scouten är klara med alla "scoutdelar" av ett märke och dessa sparats, kan man (efter omladdning av sidan)'
börja fylla i de administrativa delarna. De är åtminstone två:

1. att märket är utlämnat
2. att märket är [registrerat i Scoutnet](MärkenIScoutnet.md)

men för skepparbehörigheter är det också att
en skeppare godkänt, att styrelsen godkänt (B-skeppare och uppåt) samt att uppgifterna kommit upp på hemsidan.
Det sistnämnda sker genom att styrelsen kontaktar sekreteraren.

Då alla administrativa delar är klara räknas märket som helt klart och i sammanställningen av
kårens märken kommer då antalet personer som klarat märket räknas upp.

### Lista på godkända märken i kåren
Detta kan fås upp genom att gå till första sidan och trycka på knappen Märken.

### Ändra i godkända moment

Det finns inget sätt att ändra godkända moment utan att fråga admin, som i sin tur måste gå in i databasen och ändra vilket är
svårt och endast en sista utväg.

Man kan inte minska antalet moment i ett märke, men det kan läggas till nya. Detta påverkar inte antalet helt godkända i kåren,
men det dyker upp ett nytt moment hos alla inklusive de som klarat märket tidigare.

### Lägga till nya märken

Kåradmin kan skapa nya märken för en kår. Det finns tre sätt att göra detta på

1) Starta med en mall som redan är inlagd centalt i skojjt
2) Göra ett märke helt från start genom att mata in alla delmoment
3) Göra ett märke helt från start genom att ladda upp en JSON-fil

Exempel på JSON-filer som matchar flera av de mallar som finns kan ni hitta på Github under
https://github.com/Scouterna/skojjt/tree/GAE/master/badge_templates.

I alla tre fallen gäller att Kåradmin kan ändra på texten för varje delmoment, samt lägga
till fler. Man kan dock aldrig reducera antalet delmoment.

Bilderna för märken behöver finnas online någonstans. Scouterna har en märkesdatabas med
bilder och beskrivngar som kan vara användbar.


### Kända begränsningar

1. En del sidor uppdateras bara partiellt efter att man godkänt moment. Det dyker upp en skylt som säger att sidan bör laddas om.



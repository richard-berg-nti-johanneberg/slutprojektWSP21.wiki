´# Loggbok Richard Berg

## Lektion 1
Börjat Brain storma idéer. Tänker att en gym sida verkar bra.  
## Lektion 2
Var tyvärr inte med på lektionen utan var och operera mig.
## Lektion 3
Denna lektion har jag börjat med och gjort klart min databas. Använde mig av mitt ER-diagram för att göra den. Hade lite problem kardinaltalen framförallt många till många men löste det till slut. Attributen från ER diagrammet blev lite annorlunda i databasen framförallt att jag ändrade många till plural, detsamma med table namnet. har börjat med strukturen av mitt dokument, skapat SLIM filer och dylikt.
## Lektion 4
Idag har jag börjat ordentligt med sidan. Har påbörjat ett login och register formulär. Man kan nu registrerar sig som antingen PT eller user, där man får en roll som sedan bestämmer vilken sida man tas till. Har även påbörjat dessa slimfiler lite. Hade mest problem idag med hur jag skulle lösa roll problemet. Först hade jag min user tabel med roll, men den hade låst sig att den inte fick vara null. Tog bort det och då fungerade det. Sedan i app.rb då så gjorde jag en if-sats där man jämförde ifall roll var likamed 1 eller null. 
## Lektion 5
Idag har jag spenderat lektion på att bara kötta vidare. Började idag med PT:n som då ska skapa övningar samt program lyckades ganska snabbt med att få in enkelt formulär där man skriver in övningensnamn som man sedan skapar. I framtiden tänker jag lägga till reps, o sets osv. Efter man lagt till den sparas den på PT:ns id. under kan  man se alla sina övningar man skapat, har även lagt till formulär för varje där man kan ta bort/uppdatera där uppdatera är för framtiden t.ex 20s -30s. Nästa sak jag börjat på är att skapa själva programmen då. Just nu har jag lyckats loppa fram ett formulär där varje övning syns, där man sedan klickar i vilka man ska ha till programmet. Nästa vecka ska jag göra klart det, och sedan gå på usern. 
## Lektion 6
Idag har jag nästan blivit klar med PT:n. Har fixat update och delete funktionerna, delete vart enkel att fixa men update var lite knepigare eftersom restful routes gjorde att jag var tvungen att skapa både en get och post för den. Mitt största problem idag har varit hur man ska skapa programmet. Det visar sig inte vara så enkelt att koda många till många. Vet inte hur jag ska få in flera exercises i en och samma tabell/ hur jag ska koppla det till relationstabellen. Pratade även lite med Emil där han sade att jag låg bra i fas. Inför nästa vecka måste jag bli klar med PT:n och tänker fråga om hjälp direkt eftersom jag inte längre har några ideér. 


## Lektion 6
Idag har arbetet gått segt. Frågade Emil i början av lektionen hur jag skulle fixa mina många till många saker, fattade dock inte riktigt. Men löste det lite senare men har nu problem med hur jag ska kunna skicka flera checkbox values till samma nyckel. Har testat flera saker men ingenting fungerar som jag vill. Gick därför över lite och finslipade några saker. La till så att man ser vem som är inloggad. Det står hej(namn). Nästa lektion måste jag fixa detta.

## Lektion 7
Idag har jag äntligen lyckats lösa koden för mina många till många tabeller. Det hela slutade i att jag gjorde ett formulär, där första inputen var övningar, sedan andra program. När man submitade det så skickades värdet av övnings inputen (alltså övningens id) till många till många tabellens kolumn med exercise_id och vice versa för programmen. Det tog dock en stor del av lektionstiden. Har börjat kicka lite på hur jag ställt upp min kod och mapphantering, kommer behöva fixa det eftersom det mesta just nu bara ligger i en stor hög i samma mapp. Till nästa lektion skall jag fixa det, samt påbörja lite redigeringar av program. Har insett att det nog kommer gå fort framåt när jag är klar med allt det här eftersom processen för en user kommer vara väldigt lik förutom att man tar något befintligt och lägger till snarare än att man skapar. 

## Lek 8 
Idag har jag jobbat med att loopa ut mina övningar inuti mina program. Har haft stora problem med det eftersom mitt första försök innebar att jag skickade samma variabel för program_idet för att plocka ut dess övningar. Det visade sig snabbt vara svårt eftersom så fort resultatet innehöll flera variabler så blev det error. Nästa gång skall jag försöka fixa detta. Dessvärre tappade vi 1h till att Daniel skulle prata om TE4.

## Lek 9 
Idag var vi i skolan. Har jobbat på bra, lyckades lösa ett problem med inner joins. hade problemet att jag sa till databasen att plocka upp en column från en tabell, problemet var att de två tabellerna jag inner joinade innehöll en column med samma namn. Lyckades lösa det genom att specifiera en gång till i min inner join. Har påbörjat förflyttnad av kod från app.rb till model.rb, det har gått bra. Har också börjat ändra variabel namn i app.rb. T.ex. ändrat i från allmänna namn som t.ex. "result" till "programnamn" för att göra det mer tydligt vad som händer i koden. Nästa lektion ska jag ha flyttat allt från app.rb till model.rb som jag kan. (ska hinna med detta tills söndag då det är inlämning är sista lektionen innan slut inlämningen).

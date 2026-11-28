# Källor

| Källa | Använd till | Anmärkning |
|---|---|---|
| [konkurslistan.se](https://www.konkurslistan.se/) | Hitta nya konkursbon, bransch, ort, datum | Primär upptäcktskälla. Frekvent använd. Ingen bulk-skrapning. |
| Bolagsverket | Bekräfta organisationsnummer, status, styrelse | Primärkälla |
| Konkursförvaltaren (kontaktuppgift via konkursbeslut) | Köpbarhet, inkråm, tidplan | Avgörande för att kunna lägga bud |
| Allabolag (`allabolag.se/<orgnr>/bokslut`) | Resultat- och balansräkning flera år, nyckeltal, årsredovisningar som gratis PDF | Förstahandsval för årsredovisningar. Beställ inte från Bolagsverket. Bokslutstabellerna går att läsa automatiskt; PDF-nedladdningen kräver captcha och måste göras manuellt i webbläsare. |
| hitta.se | Årsredovisningar och bolagsuppgifter, gratis | Blockerar automatisk hämtning (robots.txt); öppnas manuellt |
| Ratsit / Retriever | Omsättning, resultat, anställda över tid | Kontrollera mot årsredovisning. Ratsit blockerar automatisk hämtning (se nedan). |
| largestcompanies.com | Omsättning, resultat före skatt, EBITDA och anställda flera år bakåt | Går att läsa automatiskt (2026-11-28). Bra komplement när Allabolag bara visar senaste året. |
| Branschrapporter (SCB, Tillväxtverket, branschorgan) | Bedöma AI-adoption i bransch | Anteckna datum och källa i bolagets `notes` |

## Hoppa över i automatiska körningar
Dessa sajter gav `client_error` vid automatisk hämtning 2026-11-28 och ett nytt försök ger samma fel. Hämta dem inte i schemalagda körningar; gå direkt till Allabolag (sidan som WebSearch ger, t.ex. `allabolag.se/foretag/...`), largestcompanies.com och bolagets egen webbplats. Öppna dem manuellt i webbläsare vid behov.

- krafman.se
- merinfo.se
- bolagsfakta.se
- ratsit.se
- kreditrapporten.se
- app.mergerlinks.com (kräver inloggning)

## Regel
Skriv alltid källa och datum för en uppgift i bolagets `notes` eller i dess analysfil. Obekräftade uppgifter markeras som uppskattningar.

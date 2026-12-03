# Vecka 9 – Instuderingsövningar

**Elev:** 44  
**Namn:** Gabriel Trpkoski

✓ = Rätt  
? = Något jag missade eller behövde komplettera

## Ö1 – ADR

✓ Det kan styrka varför man valde ett alternativ och vilka för- och nackdelar det valda och bortvalda alternativet har. Det gör även att man kan ompröva beslutet i framtiden.

? En ADR innehåller vanligtvis:

- Titel
- Status
- Kontext
- Beslut
- Konsekvenser
- Övervägda alternativ

## Ö2 – Beskrivning eller motivering

✓

1. Beskrivning.
2. Motivering.
3. Beskrivning.
4. Motivering.

En beskrivning säger vad man gjort och en motivering förklarar varför.

**Omskrivning av mening 1:**

Webbservern ligger i DMZ eftersom den är tillgänglig från internet. Vi vill förhindra att en angripare kommer åt den känsliga kunddatabasen om webbservern blir komprometterad.

## Ö3 – Fristerna

✓

| Rapport | Senast | Paragraf i 2 kap. | Mottagare |
|---|---|---|---|
| Tidig varning | 24 timmar från kännedom | 5 § | CSIRT-enheten vid FRA (NCSC) |
| Incidentanmälan | 72 timmar från kännedom | 6 § | Samma |
| Delrapport | På begäran | 7 § | Samma |
| Slutrapport | En månad efter incidentanmälan | 8 § | Samma |

Mitt svar på mottagare var NCSC.

? För betrodda tjänster gäller 24 timmar även för incidentanmälan. Mottagaren anges i cybersäkerhetsförordningen (2025:1507), 6 och 31 §§.

## Ö4 – Vad ska loggas?

✓ Loggar är viktiga för att ha spårbarhet på vem som gjort vad och när olika händelser inträffade.

Loggarna ska skyddas så att ingen kan ändra dem eller dölja sina spår vid en attack. Det kan även finnas känslig information som inte alla ska kunna läsa.

? De fem typerna av händelser enligt MCFFS 2026:11, 4 kap. 21 §, är:

1. Åtkomst till system och segment.
2. Användning av administrativa behörigheter.
3. Ändringar av konfigurationer i viktiga säkerhetsfunktioner och sektorskritiska system.
4. Ändringar av användares och systems behörigheter.
5. Åtkomst till information som behöver extra skydd.

Obehörig åtkomst och försök till obehörig åtkomst ska alltid loggas.

Jag skulle föreslå att säkerhetsloggar sparas i 12 månader eftersom många cyberangrepp kan pågå under lång tid innan de upptäcks. Om loggarna raderas för tidigt kan viktiga bevis försvinna.

Det finns ingen fast lagringstid i föreskriften. Loggarna ska sparas så länge de behövs för incidentutredning.

## Ö5 – Loggkedjan och kraven

✓ **4 kap. 25 § – Kryptering vid överföring**

Vi använder TLS på port 6514 eftersom loggarna ska vara krypterade under överföringen. Okrypterad loggning innebär en risk att andra kan läsa informationen.

✓ **4 kap. 23 § – Korrekt tid**

Vi använder Chrony för att synkronisera systemklockorna så att händelserna kommer i rätt ordning. Annars blir det svårt att avgöra när något egentligen hände under en incident.

## Ö6 – Fristen och loggningen

✓ Central loggning gör att vi snabbt kan påbörja incidentutredningen, säkra systemen och vidta åtgärder.

Wazuh gör loggarna sökbara centralt och Chrony synkroniserar systemklockorna så att vi kan skapa en korrekt tidslinje. Det hjälper oss att hinna rapportera inom 24 timmar.

Om ingen monitor har satts upp för att larma eller om loggkedjan inte fungerar kan det bli svårt att upptäcka incidenten i tid.

? En angripare med root-behörighet kan radera lokala loggar. Om loggarna redan skickats till en separat och skyddad loggserver kan bevisen finnas kvar.

## Ö7 – Princip eller produkt?

✓ Zero Trust är en säkerhetsprincip och arkitektur, inte en produkt. Ingen användare eller enhet ska automatiskt betraktas som pålitlig bara för att den befinner sig på ett internt nätverk.

ZTNA och SASE är produktkategorier som kan hjälpa till att uppnå Zero Trust, men de kräver rätt konfiguration och täcker inte automatiskt hela miljön.

**Det som stödjer principen:**

Vi använder policy drop i nftables. Trafik från IP-adresser och portar som inte är tillåtna enligt regelverket blockeras.

**Det som inte uppfyller principen fullt ut:**

Jump-servern har nätverksåtkomst till samtliga elevservrar. Om den blir komprometterad ökar risken för lateral rörelse och obehörig åtkomst till andra system, även om SSH fortfarande kräver autentisering.

## Ö8 – Ett rättvist bortval

✓ Alternativet med en zon per server ger bättre kontroll och minskar risken för att en attack sprids mellan servrar.

Vi valde istället tre zoner eftersom servrarna har liknande informationsklassning och behöver liknande trafikflöden. Det förenklar brandväggsreglerna, minskar administrationen och sänker driftskostnaderna.

Jag skulle välja mikrosegmentering om servrarna hanterar mycket känslig information eller har olika säkerhetskrav, exempelvis på banker eller myndigheter. Då kan den extra säkerheten vara värd kostnaden.

## Ö9 – Demons tre beats

1. Visa trafik som blockeras av paketfiltret.
2. Visa trafik som släpps igenom och skapar ett larm i Wazuh.
3. Undersöka larmet och vidta åtgärder enligt playbook.

? Mitt första svar var att beat 1 var mest riskabel eftersom man kan se vilken trafik som inte blockeras och utnyttja informationen vid en attack.

**Självrättning:**

Jag missförstod frågan och tänkte på säkerhetsrisker istället för risken att något inte fungerar under demonstrationen.

Beat 2 är ofta mest riskabel eftersom larmet kan dröja, loggkedjan kan ha slutat fungera eller ett tidigare larm fortfarande är aktivt.

✓ **Reservplan:**

Ha färdiga larm, skärmbilder eller andra bevis på larmet med datum och tidpunkt. Vara tydlig med om det är ett tidigare resultat som visas.

## Ö10 – Mottagartestet

✓ Vi behöver köra testskriptet för att verkligen se att det vi säger stämmer. Testskriptet visar hur resultatet ser ut i verkligheten.

De tre kontrollerna är:

1. Alla nät i adressplanen tillhör en zon och varje zon har minst ett nät.
2. Flödestabellen stämmer överens med brandväggsreglerna.
3. Adresser och portar i reglerna stämmer överens med adressplanen och tjänsterna i miljön.

Jag kontrollerar det aktiva regelverket med `sudo nft list ruleset` och jämför det med dokumentationen på GitHub.

Jag kontrollerar även molnbrandväggen och kör om testskriptet för att jämföra förväntat resultat med faktiskt resultat.

Beslutet om att IPv6 är avstängt ska också stå i adressplanen.

## Förberedelsefrågan

Ett beslut jag tycker var svårt att motivera var hur vi skulle begränsa utgående HTTPS-trafik i Admin-zonen.

Vi behöver port 443 för systemuppdateringar, men att tillåta trafik till alla mål innebär mer åtkomst än vad som behövs.

Ett alternativ är att endast tillåta kända mål. Det ger bättre säkerhet men kräver mer underhåll eftersom Rocky Linux kan använda olika servrar för sina uppdateringar.

Vi behöver därför hitta en balans mellan säkerhet och att systemuppdateringarna fungerar.
## Slutverifiering – 2026-12-03

| Kontroll | Resultat |
|---|---|
| Rsyslog startar automatiskt | Enabled |
| Rsyslog körs | Active |
| Senaste serveruppstart | 2026-11-17 15:31:14 |
| TLS-anslutning på TCP/6514 | Verifierad |
| Testlogg mottagen i Wazuh | M9-SLUTTEST-elev44 |

Central loggning fungerar fortfarande efter ändringarna
i brandväggen. Rsyslog är konfigurerad för automatisk
start. Ingen ny serveromstart genomfördes vid sluttestet.

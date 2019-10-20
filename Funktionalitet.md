# Koppling till aktivitetshanteraren
Aktivitetshanteraren har listor på alla lokalavdelningar, medlemmar och uppdrag. Det är information som är användbar i bokningssystemet. Kopplingen till aktivitetshanterarens API är readonly och begränsas så att ingen persondata lämnas ut. Informationen om möjliga uppdrag och listan med lokalavdelningarna hämtas med jämna mellanrum via cron.php.

## Inloggning
Vid inloggning skickas medlemsnummer och lösenord till API:et för att verifiera lösenordet. Persondata (namn, kontaktuppgifter) hämtas inte, utan måste läggas in i resursbokningen av användaren. Tilldelade uppdrag kan däremot hämtas från API:et.

# Behörigheter
Behörigheter baseras på uppdrag på lokalavdelningsnivå tilldelade i aktivitetshanteraren.

## LA-admin
* I config.php definieras några uppdrag på respektive lokalavdelning som alltid ger LA-admin-behörighet (förslagsvis Ordförande och Viceordförande).
* LA-admin kan lägga till ytterligare uppdrag som ska ge LA-admin-behörighet (sparas i databasen)
* LA-admin skapar kategorier i lokalavdelningen
* LA-admin tilldelar behörigheter per kategori för att boka (extern, valfri medlem, lokal medlem, medlem med uppdrag). Till varje grupp ställs in hur länge i förväg bokningen kan göras.
* Kan ändra bokningar.

# Bokning
Bokningar delas upp i delar, där varje del har varsin start- och sluttid, så att en bokning kan t.ex. innehålla en stuga (några dagar) och kanothyra (t.ex. några timmar).

## Arbetsflöde vid enkla interna bokningar
1. Inloggning
1. Om användaren har admin-behörighet i någon kategori, visa valmöjlighet mellan admin och boka. Annars gå direkt till boka-sidan.
1. Specificera start- och sluttid.
1. Då får man upp en lista på artiklar som är bokningsbara under den valda tiden (ev uppdelat på kategorier). Med ett klick läggs artiklar in i bokningen.
1. Bokningen avslutas, och ett mejl med bekräftelselänk skickas till användaren.
1. Användaren klickar på länken i mejlet för att bekräfta bokningen, vilket säkerställer att kontaktuppgiften (epostadressen) stämmer så att man kan få tag i folk.
* För att underlätta val av lämpligt datum kan det vara bra med en separat vy som visar tillgängligheten av artiklarna i en vald kategori på en tidslinje.

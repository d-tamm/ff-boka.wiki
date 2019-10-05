# Gränssnitt
Programmeras i första hand för mobilskärm (JQuery mobile). Färger från FF:s grafiska profil (kan lätt anpassas med JQuery Mobiles Theme roller).

# Behörigheter
Implementeras genom en databas-tabell som länkar roller från aktivitetshanteraren till lokalavdelningar.

## Super-admin
* Definieras i databasen som admin-roller där sectionID sätts till NULL.
* Tilldelar roller som ger admin-behörighet på respektive lokalavdelning

## LA-admin
* Skapar kategorier i lokalavdelningen
* Tilldelar behörigheter i kategorierna (user, admin)
* Kan ändra bokningar.

## Kategori-admin
* Kan lägga upp och ändra poster i tilldelad kategori.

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

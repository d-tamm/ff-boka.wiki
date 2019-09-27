# Användarkonto
Knyts till aktivitetshanteraren. Autentiseringen sker mot aktivitetshanterarens API. En admin bör kunna lägga till ytterligare lokalavdelningar, så att man vid behov även kan boka utrustning i annan LA.

# Behörighetsnivåer
* Admin
* LA-admin
* user (ledare)

Artiklar (tält, kanoter, etc) läggs upp av behörig användare i respektive lokalavdelning (”LA-admin”) och knyts till en lokalavdelning. Kan vara lämpligt att ordna artiklarna i kategorier för enklare bokning.

# Skapa en bokning:
* Välj lokalavdelning vid inloggning, och specificera start- och sluttid.
* Då får man upp en lista på artiklar som är bokningsbara under den valda tiden (ev uppdelat på kategorier). Med ett klick läggs artiklar in i bokningen.
* Bokningen avslutas, och ett mejl med bekräftelselänk skickas till användaren.
* Användaren klickar på länken i mejlet för att bekräfta bokningen, vilket säkerställer att kontaktuppgiften (epostadressen) stämmer så att man kan få tag i folk.
* För att underlätta val av lämpligt datum kan det vara bra med en separat vy som visar tillgängligheten av artiklarna i en vald kategori på en tidslinje.

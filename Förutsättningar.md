## Användarkonton och behörigheter
Aktivitetshanteraren på friluftsframjandet.se har redan ett bra system för att hantera "roller" (behörigheter) som vi även kan använda för resursbokningen. Rollerna hanteras helt i aktivitetshanteraren. Resursbokningen behöver bara läsa rollerna från aktivitetshanterarens API. Dokumentation på API:et finns i resources-mappen. Genom API:et får vi även information om LA-tillhörighet, samt kan hantera autentiseringen. 

I bokningssystemet definieras vilka roller som ger super-admin-behörighet. Super-admin definierar vilka roller från aktivitetshanteraren som ska ha admin-behörighet på lokalavdelningsnivå (LA-admin).

LA-admin lägger upp kategorier för utrustning som ska finnas i lokalavdelningen. LA-admin definierar behörigheter till varje kategori baserat på roll-systemet:
* user: kan boka utrustning (Utöver rollerna från aktivitetshanteraren ska det även gå att tilldela user-behörighet för allmänheten.)
* admin: kan lägga upp utrustning i kategorin

## Färger, utseende
Den [grafiska profilen](https://www.friluftsframjandet.se/mina-sidor/verktyg--materialbank/marknadsforing/farger/) nämner följande färger:

![Färgtabell](https://raw.githubusercontent.com/d-tamm/ff-boka/master/resources/accentfarger600px.jpg)

I HTML kod:
* 407EC9 Blå
* 00A49D Turkos
* 75B22A Grön
* FBD600 Gul
* DC0063 Rosa
* D0BA8A Beige
* E84F1C Orange
* 54544A Grå
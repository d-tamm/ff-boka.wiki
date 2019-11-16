All information (även bilder) sparas i en MariaDB-databas.
Alla tabeller och fält ska ha engelska namn. I namn som består av flera ord används understreck _ för att skilja på orden, t.ex. ass_name (assignment name, uppdragsnamn). Undantag: "ID" hängs direkt på huvudnamnet, t.ex. typeID.

# Översikt
![Databasens struktur](https://raw.githubusercontent.com/d-tamm/ff-boka/master/resources/db-structure.png)

# assignments
Lista på möjliga uppdrag som hämtas från API och uppdateras regelbundet via cron.
* ass_name (t.ex. Ordförande)
* typeID (ID tillhörande type_name, t.ex. 478880002)
* type_name (t.ex. Region, Union section; kan bli på svenska eller engelska)
* timestamp (används vid uppdatering för att sedan ta bort dem som inte är aktuella längre)

# booked_items
Länkar ihop `items` och `subbookings`.

# bookings
Information om bokningar, t.ex. kontakt, bokningsdatum.

# categories
Sammanfattar grupper av resurser (`items`) och definierar gemensamma egenskaper.
* catID (löpnummer)
* parentID (om kategorin är en underkategori, pekar till överordnad kategori)
* sectionID (länkar till `sections`)
* name
* image (fullstor bild)
* thumb (samma bild i 80x80 px, till listor)
* booking_msg (meddelande som visas vid bokningen)
* contact_name
* contact_mail
* contact_phone
* access_external (behörighetsnivå för externa)
* access_member (behörighetsnivå för medlemmar)
* access_local_member (behörighetsnivå för lokala medlemmar)
* hide_for_ext (om kategorin ska visas i listor för icke-inloggade användare)

# cat_access
Ytterligare regler för behörighet på kategorinivå baserat på tilldelade uppdrag. _oklart om vi ska ha det_
* ID (löpnummer)
* catID (länkar till `categories`)
* ass_name (länkar till `assignments`)
* cat_access (behörighetsnivå)

# items
(föremål ska ska lånas/hyras ut)
* itemID (löpnummer)
* catID (länkar till `categories`)
* caption
* description
* active
* imageID (ID på bilden som ska visas i listor)

# item_images
* imageID (löpnummer)
* itemID (länkar till `items`)
* image (fullstor bild)
* thumb (samma bild i 80x80 px, till listor)
* caption

# logins
Används för att motverka DoS-angrepp.
* timestamp
* IP
* success

# sections
Lista på lokalavdelningar som hämtas från API med jämna mellanrum.
* sectionID (löpnummer enligt API)
* name (namn enligt API)
* timestamp (senaste ändring, används för att kunna radera inaktuella poster)

# section_admins
Extra behörigheter på LA-nivå beroende på uppdrag, utöver standardinställningen i config.php.
* ID (löpnummer)
* sectionID (länkar till `sections`)
* ass_name (länkar till `assignments`)

# subbookings
Del av en bokning med gemensam start- och sluttid för en grupp resurser.

# tokens
Används ev för engångsuppgifter utan lösenord, samt för kom-ihåg-mig-funktionen.
* token
* timestamp
* ttl
* usefor
* forID
* data

# users
Här sparas användardata, så att vi inte behöver skicka dem till/från aktivitetshanteraren.
* userID (medlemsnummer)
* name
* mail
* phone
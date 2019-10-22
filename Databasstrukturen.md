All information (även bilder) sparas i en MariaDB-databas.
Alla tabeller och fält ska ha engelska namn. I namn som består av flera ord används understreck _ för att skilja på orden, t.ex. ass_name (assignment name, uppdragsnamn). Undantag: "ID" hängs direkt på huvudnamnet, t.ex. typeID.

# assignments
Lista på möjliga uppdrag som hämtas från API och uppdateras regelbundet via cron.
* ass_name (t.ex. Ordförande)
* typeID (ID tillhörande type_name, t.ex. 478880002)
* type_name (t.ex. Region, Union section; kan bli på svenska eller engelska)
* timestamp (används vid uppdatering för att sedan ta bort dem som inte är aktuella längre)

# booked_items

# bookings

# categories
* catID (löpnummer)
* sectionID (länkar till `sections`)
* name
* image (fullstor bild)
* thumb (samma bild i 80x80 px, till listor)
* contact_name
* contact_mail
* contact_phone
* access_external
* access_member
* access_smember (antal dagar som användare i gruppen kan boka i förväg) _ska ses över_

# cat_access
(ytterligare regler för behörighet på kategorinivå baserat på tilldelade uppdrag)
* ID (löpnummer)
* catID (länkar till `categories`)
* ass_name (länkar till `assignments`)
* prebook (antal dagar som användare i gruppen kan boka i förväg) _ska ses över_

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
(används för att motverka DoS-angrepp)
* timestamp
* IP
* success

# sections
(lista på lokalavdelningar som hämtas från API med jämna mellanrum)
* sectionID (löpnummer enligt API)
* name (namn enligt API)
* timestamp (senaste ändring, används för att kunna radera inaktuella poster)

# section_admins
(extra behörigheter på LA-nivå beroende på uppdrag, utöver standardinställningen i config.php)
* ID (löpnummer)
* sectionID (länkar till `sections`)
* ass_name (länkar till `assignments`)

# subbookings

# tokens
(används ev för engångsuppgifter utan lösenord, samt för kom-ihåg-mig-funktionen)
* token
* timestamp
* ttl
* usefor
* forID
* data

# users
(här sparas användardata, så att vi inte behöver skicka dem till/från aktivitetshanteraren)
* ID (medlemsnummer)
* name
* mail
* phone
### [Bug 39514](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39514) - If one basket has uncertain prices, all baskets are displayed in red
<img width="1574" height="432" alt="kuva" src="https://github.com/user-attachments/assets/53737351-a917-4fbc-8bff-62925239ead8" />

### [Bug 41211](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41211) - Cannot cancel patron holds in some cases
Jos asiakkaan hakee kirjastokortin numerolla ja osoiterivillä on /cgi-bin/koha/circ/circulation.pl?findborrower=kirjastokorttinumero, ei varausten poistaminen onnistu, koska ei saada haettua asiakkaan borrowernumberia. Tähän on korjaus, mutta ilmeisesti sitä ei saa tuotua versioon 25.05.

Kiertoreitti -> klikkaa asiakkaan tiedoissa esim. Tiedot-sivulle, jolloin selaimen osoiteriville tulee näkyville asiakkaan borrowernumber. Varausten poisto pitäisi nyt toimia.

### [Bug 40684](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40684) - Permission error for vendors if user has not full acquisition module permission

Jos käyttäjällä on vain vendors_manage-oikeus, tulee hankinnassa toimittajahaussa virheilmoitus: Authorization failure. Missing required permission(s)

<img width="812" height="256" alt="kuva" src="https://github.com/user-attachments/assets/89288616-8403-4de1-ac74-b28b3b33ce67" />

### [Bug 40739](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40739) - Setting TransfersBlockCirc to 'Don't block' does not allow for scanning to continue

Testattu kyyti-nextillä, mutta ei saatu toistettua ainakana copy-paste-menetelmällä.

### [Bug 41345](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=41345) - Regression: Clicking the 'Ignore' button on hold found modal for already-waiting hold does not dismiss the modal (again)

Testattu kirkes-nextillä, mutta ei saatu siellä toistumaan.

### [Bug 40899](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40899) - When placing multiple holds at once the individual "Pickup location:" dropdowns do not update when changing the top level "Pickup at:" dropdown"

Saatu toistumaan kirkes-nextillä. Regressio nykyiseen verrattuna.

### [Bug 40916](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40916) - Cannot edit a list to have a sortfield value of anything other than publicationyear

Saatu toistettua kirkes-nextillä. Järjestä lista -kohtaan palaa aina Julkaisuvuosi-vaihtoehto.

<img width="633" height="354" alt="kuva" src="https://github.com/user-attachments/assets/632e23fc-17fa-4f90-ae79-99e0a05d5b5b" />

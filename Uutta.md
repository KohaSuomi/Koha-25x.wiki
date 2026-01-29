Tänne kerätään uusia ominaisuuksia ja korjauksia, jotka ovat tulleet Kohaan edellisen versionvaihdon jälkeen.

* [Koha 24.11.00 released](https://koha-community.org/koha-24-11-00-released/)
* [Koha 24.11.01 released](https://koha-community.org/koha-24-11-01-released/)
* [Koha 24.11.02 released](https://koha-community.org/koha-24-11-02-released/)
* [Koha 24.11.03 released](https://koha-community.org/koha-24-11-03-released/)
* [Koha 24.11.04 released](https://koha-community.org/koha-24-11-04-released/)
* [Koha 24.11.05 released](https://koha-community.org/koha-24-11-05-released/)
* [Koha 25.05.00 released](https://koha-community.org/koha-25-05-00-released/)
* [Koha 25.05.01 released](https://koha-community.org/koha-25-05-01-released/)
* [Koha 25.05.02 released](https://koha-community.org/koha-25-05-02-released/)
* [Koha 25.05.03 released](https://koha-community.org/koha-25-05-03-released/)

## Hankinta

### Linkki vastaanotosta laskun tietoihin

Kun tilauksia vastaanottaa, on vastaanottosivulle lisätty Laskunro-kohtaan linkki laskuun.

<img width="300" height="80" alt="kuva" src="https://github.com/user-attachments/assets/cbe8654e-c3d3-4d91-94ff-e0f321bf74de" />

[8855](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=8855) Link from receipt to invoice

### Tilaushaku hankinnan aloitussivulle

Hankinnan aloitussivulle on lisätty tilaushaku

<img width="900" height="500" alt="kuva" src="https://github.com/user-attachments/assets/de17c769-7c61-47bc-b738-c5d1e02855c8" />

[34805](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34805) Add order search form to acquisitions module start page

### Mahdollisuus määrittää, tuleeko rahayksikön symboli ennen vai jälkeen arvon ja lisätäänkö väliin välilyönti

<img width="700" height="470" alt="kuva" src="https://github.com/user-attachments/assets/80ff6c4f-27b0-4b13-8ebd-67fce4bceb2f" />

Tämä näkyy tällä hetkellä ilmeisesti lähinnä vain Kohan opacissa, jos käytössä on OPACShowSavings-toiminto.

[37511](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37511) Add option to place the currency symbol before or after the amount

### Uusi API endpoint, jolla saa listattua tilauskorit

Tämä lisää uuden API endpointin, jolla pystyy listaamaan hankinnan tilauskorit.

[38204](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38204) Add GET /acquisitions/baskets

### Toimittajien ylläpito-sivu toimimaan Vuella

Hankinnassa toimittajien ylläpito-sivu on muutettu toimimaan [Vuella](https://fi.wikipedia.org/wiki/Vue.js). Toimittajat listataan nyt taulukkona, jossa on mukana kaikki Kohassa normaalit suodatus- ja järjestämisvaihtoehdot. Toimitajan tilauskoreihin pääsee klikkaamalla Tilauskori-sarakkeessa olevaa linkkiä.

<img width="900" height="600" alt="Toimittajahaun tuloslista" src="https://github.com/user-attachments/assets/8f6bbcc2-cf15-4151-86ed-ea4871be68a4" />

[Monday Minutes: Vendors](https://www.youtube.com/watch?v=ZkORsNYKgfU)

[38010](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38010) Migrate vendors to Vue

### EDIFACT-virheet näkyviin virkailijaliittymään

EDIFACT-sanomien käsittelyvirheet on lisätty näkymään myös käyttöliittymässä pelkkien lokitiedostojen sijaan.

Koha-Suomen EDItX-versioon lisätään ominaisuus, jolla saa hyödynnettyä tätä uutta ominaisuutta. [Tiketti koha-plugin-editx #7](https://github.com/KohaSuomi/koha-plugin-editx/issues/7)

[38689](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38689) EDIFACT errors should log to a staff accessible location

## Arkkitehtuuri

### old_issues-tauluun tallentumaan lainan palautuskirjasto

old_issues-tauluun on lisätty uusi sarake _checkin_library_, johon kirjataan, missä kirjastossa palautus tehdään. Tieto ei näy käyttöliittymässä.

[33641](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33641) We should record return library in old checkouts (oldissues)

### Koodikannan siivousta

Tämä muutos ei näy käyttäjille vaan kyseessä on taustalla olevia muutoksia.

This is an improvement to the internals of Koha, which will not cause any changes to library workflows. Release notes for developers:

Most of the codebase is now tidy.
.pm, .pl, .t, .tt, .inc, .vue, and .js files are, and will continue to be, kept tidy!

Update your ktd to get:

The new images with a pre-commit Git hook, which will be installed at ktd startup.
The updated QA script.
A Prettier plugin for tidying Template Toolkit files: https://gitlab.com/koha-community/prettier-plugin-template-toolkit
For new patches you don’t need to do anything special:

The pre-commit hook will automatically tidy files when you commit your changes.
The QA script will check that your commits contain tidy versions of the files.

There are two new scripts available for developers:
misc/devel/tidy.pl – Used to tidy files.
misc/devel/auto_rebase.pl – Automatically attempts to rebase your patches.

[38664](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38664) Tidy the whole codebase

### Hankinnan vastaanotossa tarkistetaan pakolliset kentät kun lisätään useampi nide kerralla

Jos otetaan vastaan hankinnassa useampi nide kerralla, pakollisia kenttiä ei tarkistettu. Tämä on nyt korjattu.

[38411](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38411) When adding multiple items on receive, mandatory fields are not checked (25.05.00)

## Kuvailu

### OAI-haravointia varten OAI-tietovarannot

Tämä muutos lisää käyttäjille mahdollisuuden lisätä Kohaan OAI-tietovarantoja, joiden metadata haravoidaan ajastetulla ajolla. Haravoinnista voidaan lähettää sähköpostiraportti. Osoite, johon raportti lähetetään, määritetään OAI-PMH:HarvestEmailReport-järjestelmäasetukseen.

OAI-tietovarantojen listaus

<img width="900" height="300" alt="kuva" src="https://github.com/user-attachments/assets/9cb5c989-a167-4aec-af09-959145ccff8c" />


Uuden OAI-tietovarannon lisääminen

<img width="900" height="300" alt="kuva" src="https://github.com/user-attachments/assets/5918ef72-712f-481c-9cdd-9957037dfde7" />


[35659](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35659) OAI harvester


### MARC-linkki nidepaketti-tietueisiin emon ja sen osien välille

Tämä muutos nidepaketti-toiminnallisuuteen lisää mahdollisuuden luoda 773-MARC-kentän linkin emon ja nidepaketin osien välille.

[29560](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=29560) Add option to create MARC links when adding items to bundles

### MARCin kiinteämittainen kenttä 005 päivittymään automaattisesti aina tallennettaessa

Tietueen tallennukseen on  tehty muutos, joka tallentaa 005-kenttään nykyisen kellonajan tiedot aina. Tämä muutos tekee sen, että 005-kenttää ei enää tarvitse merkitä pakolliseksi kuvailupohjissa.

[36054](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36054) Don’t mark MARC21 005 as mandatory in frameworks now that AddBiblio and ModBibilio will set it no matter what

### Inventaarion tuloksiin mahdollisuus viedä tulokset

Inventaarion tuloksiin on lisätty mahdollisuus viedä taulukon tiedot Excel- ja CSV-muotoon sekä kopioida tiedot ja tulostaa ne. Aiemmin se onnistui vain hakuehtojen valintasivulta.

<img width="900" height="302" alt="kuva" src="https://github.com/user-attachments/assets/e071d60b-3e21-418d-ab23-b94c5b4d164a" />

[36496](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36496) Inventory results table needs an export option

### Nideryhmiin mahdollisuus määrittää ryhmien keskinäinen näyttöjärjestys

Nideryhmiin on lisätty mahdollisuus määrittää ryhmien keskinäinen näyttöjärjestys.

<img width="900" height="300" alt="kuva" src="https://github.com/user-attachments/assets/45c90302-4489-45a5-bf48-94d88abaaf46" />

Näyttöjärjestyksen voi määrittää nideryhmää tehdessä ja muokatessa

<img width="500" height="233" alt="kuva" src="https://github.com/user-attachments/assets/c6283d95-6cf1-4055-bfe7-d86933d368f9" />

[36498](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36498) Allow ability to set display order when adding an item group from item editor

### Kiinteämittaisen MARC-kentän kopioiminen mahdolliseksi MARC-osakenttään MARC-muokkauspohjilla

MARC-muokkauspohjiin on lisätty mahdollisuus kopioida kiinteämittaisesta kentästä tieto MARC-osakenttään. Esimerkiksi kopioi 001 kenttään 035$a.

<img width="1000" height="350" alt="kuva" src="https://github.com/user-attachments/assets/4d54b3dc-9c28-400b-b256-ae49917ac212" />

[36515](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36515) Amend MARC modification templates so control fields can be copied to subfields

### Niteiden lisääminen mahdolliseksi MARC-muokkauspohjilla

MARC-tietueiden muokkaukseen eräajona on lisätty mahdollisuus lisätä olemassa olevalle tietueelle niteitä MARC-muokkauspohjien avulla. Muokkauspohjaan pitää lisätä pakolliset 952-nidekentät (homebranch, holdingbranch, location, itype), jotta niteen lisääminen onnistuu.

<img width="1033" height="270" alt="kuva" src="https://github.com/user-attachments/assets/12a4fae0-9936-4c30-8265-258cc8c1a077" />

<img width="1000" height="400" alt="kuva" src="https://github.com/user-attachments/assets/6098f3a0-e799-43fc-8daa-da63ba782906" />

[26869](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26869) Enable batch record modification to create items on existing bibs

[Bywater Solutions: Monday Minutes Batch Record Modification to create Items](https://www.youtube.com/watch?v=8NraqqqYWOM)

### Kalenterivalinta lisätty kaikkiin niteen kenttiin, joissa päivämäärä

Niteiden muokkauksessa on lisätty kalenterivalinta kaikkiin niihin niteen kenttiin, joissa on päivämäärä.

[37398](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37398) Initialize a datepicker on all date/datetime fields when adding/editing items

### MARC-kenttä 773$d näkyviin perustiedot-näytölle

Tämä lisää teoksen perustiedot-näytölle näkyviin MARC-kentän 773$d tiedot eli "Paikka, kustantaja ja julkaisuaika".

<img width="537" height="422" alt="kuva" src="https://github.com/user-attachments/assets/9b16b2fa-519e-4c72-8063-878b0151943c" />

[38670](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38670) Display MARC21 773$d in record detail page

### Edistyneen editorin makro-modaali leveämmäksi

Tämä muutos pitäisi tehdä edistyneen editorin makro-modaalin leveämmäksi, mutta meillä se itse asiassa jostain syystä kapenee entiseen verrattuna.

[38943](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38943) Advanced catalog editor’s macro modal isn’t wide enough


## Lainaus ja palautus


### Näytä aina lainat reaaliaikaisesti-valinta myös järjestelmäasetukseksi

Asiakkaan lainojen yhteydessä on valinta "Näytä aina lainat reaaliaikaisesti", jonka käyttäjä on voinut laittaa päälle istunnon ajaksi. Nyt on lisätty myös järjestelmäasetus _AlwaysLoadCheckoutsTable_, jolla lainat saa näkyviin aina automaattisesti kaikilla käyttäjillä.

Jos järjestelmäasetuksen laittaa päälle, kannattaa harkita myös viiven asettamista _LoadCheckoutsTableDelay_-järjestelmäasetukseen, jolloin lainoja ei ladata lainatessa jokaisen lainan jälkeen, vaan vasta asetuksessa olevan viiven jälkeen. Tämä nopeuttaa lainaustapahtumaa, kun lainoja ei ladata uudelleen jokaisen viivakoodin luennan jälkeen. Viiveellä on merkitystä varsinkin silloin, kun asiakkaalla on paljon lainoja.

Näytä aina lainat reaaliaikaisesti -valinta on piilotettu tällä hetkellä CSS:llä, jotta lainaus olisi nopeampaa.

[14180](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=14180) Make “Always show checkouts immediately” a global setting

### Muista istunnolle -valinta lainauksen varoituksiin/varmistuksiin

Jos lainauksessa tulee varoitus tai pitää varmistaa jokin asia, on nyt mahdollista muistaa valinta kyseiselle asiakkaalle istunnon ajaksi, jolloin ei tarvitse jokaisen lainan kohdalla vahvistaa lainaa. Kun siirrytään toiseen asiakkaaseen, valinta pitää tehdä taas uudelleen.

<img width="543" height="370" alt="kuva" src="https://github.com/user-attachments/assets/da6cb893-9aef-4995-a113-e82b230b706c" />

[14787](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=14787) Allow confirm/continue option to circulation warnings at checkout

### Lainauskiellon raja mahdollista määrittää asiakastyyppikohtaisesti

Lainauskiellon raja asetetaan järjestelmäasetuksessa _noissuecharge_ ja se koskee kaikkia asiakastyyppejä. Nyt on mahdollista määrittää asiakastyyppikohtaisesti lainauskiellon raja. Se onnistuu asiakastyypin muokkauksessa kohdasta "Lainauskiellon raja".

Myös Taattavien lainauskiellon raja (NoIssuesChargeGuarantees) ja Takaajien, joilla on taattavia, lainauskiellon rajan (NoIssuesChargeGuarantorsWithGuarantees) pystyy määrittämään asiakastyyppikohtaisesti.

<img width="997" height="203" alt="Lainauskiellon raja" src="https://github.com/user-attachments/assets/a5241f32-d5bf-4fe6-8fb1-77dfcb133a4d" />


[28924](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28924) Allow checkout fine limit to be determined by patron category

### Käyttövarauksiin (bookings) mahdollisuus määrittää käsittelyaika ennen ja jälkeen varsinaisen käyttövarauksen

Käyttövarauksiin (bookings) on mahdollista määrittää käsittelyaika ennen ja jälkeen varsinaisen käyttövarauksen. Tämä estää sen, ettei käyttövarauksia voida tehdä liian tiheällä aikataululla ja annetaan aikaa esim. kuljetuksella ja muulle aineiston ylläpidolle.

Käsittelyajat määritetään Ylläpidossa Laina- ja maksusäännöissä "Oletussäännöt lainoille, varauksille ja palautuksille" -kohdassa sarakkeissa _Käyttövarauksen esikäsittelyaika (päivinä)_ ja _Käyttövarauksen jälkikäsittelyaika (päivinä)_

<img width="900" height="100" alt="kuva" src="https://github.com/user-attachments/assets/e0c80405-297c-4bb4-b043-3e4c2cf9c8f4" />

[34440](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34440) Add warm-up and cool-down periods to bookings

### Valmiiksi valituksi myös lainat, joissa on tänään eräpäivä

Tämä muutos tekee sen, että lainoissa tulee valmiiksi valituiksi myös ne lainat, joissa on tänään eräpäivä. Tämä ominaisuus on tuotu jo meille aiemmin nykyiseen versioon (meiltä lähtenyt kehitysehdotus).

<img width="900" height="450" alt="kuva" src="https://github.com/user-attachments/assets/c3408191-f53b-47cc-8372-ae05c16b49ab" />

[35931](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35931) Pre-select items with due date today in the renew column on details page and on checkout page

### Asiakkaan yhteenveto-tulosteeseen mukaan varauksen sijatieto

Asiakkaan yhteveto-tulosteeseen on lisätty varausten tietoihin uusi sarake, jossa kerrotaan varauksen sija jonossa.

[36476](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36476) Add holds priority column to patron summary print

### Myöhässä olevien -raportille mukaan lainauspäivämäärä

Lainaus ja palautus -osion Myöhässä olevien -raportille on lisätty näkyviin myös lainauspäivämäärä.

<img width="900" height="200" alt="kuva" src="https://github.com/user-attachments/assets/cfe1a44b-7afc-4cd2-8f60-858248dbfb29" />

[36547](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36547) Add ‘Checked out on’ column to overdues table

### Varauksen lainaaminen päivittämään varauksen aikaleiman

Varauksen lainaaminen päivittää jatkossa varauksen aikaleiman eli old_reserves.timestamp-kentän tiedon.

[37023](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37023) Filling a hold should update the timestamp

### Nidetyypin voi määrittää käyttövarattavaksi (booking)

Tämä muutos mahdollistaa, että nidetyypin voi määrittää käyttövarattavaksi (booking). Aiemmin niteet piti määrittää nidekohtaisesti, jos ne halusi käyttövarattavaksi.

Jos muutoksen tekee jo olemassa olevaan nidetyyppiin, tieto ei päivity jo olemassa oleviin niteisiin. Uudet niteet määrityksen jälkeen noudattavat uutta asetusta. Tämä asetus voidaan myös ohittaa nidekohtaisesti.

[35906](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35906) Add bookable option on itemtypes

### ExpireReservesMaxPickUpDelayCharge-asetuksen lisäys myös laina- ja maksusääntöihin

Tämä muutos mahdollistaa määrittää lainasääntökohtaisesti noutamattoman varauksen maksun suuruuden. Jos laina- ja maksusäännöissä ei ole määritystä, käytetään ExpireReservesMaxPickUpDelayCharge-järjestelmäasetuksen määritystä.

<img width="623" height="308" alt="kuva" src="https://github.com/user-attachments/assets/28da2b10-5031-4582-9db2-e464010f40e6" />


Miten tämä suhtautuu meidän expire_holds.sh-ajoon, jolla poistetaan tietyiltä asiakastyypeiltä maksun jälkikäteen? Voidaanko siitä luopua?

[Testaustiketti #116](https://github.com/KohaSuomi/Koha-25x/issues/166)

[Monday Minutes: Define Charge for Late Hold](https://www.youtube.com/watch?v=rDYt7gBiwlI)

[25711](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=25711) Move ExpireReservesMaxPickUpDelayCharge to the circulation rules

### CheckPrevCheckout -järjestelmäasetus tarkistamaan myös tällä hetkellä lainassa olevat

Tämä muutos muuttaa CheckPrevCheckout -järjestelmäasetusta niin, että myös tällä hetkellä asiakkaalla lainassa olevat käydään läpi, kun tarkistetaan, onko tietue ollut aiemmin asiakkaalla lainassa.

Tämä muutos on jo meillä nykyisessä versiossa, koska se on meidän tekemä muutos.

[38356](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38356) CheckPrevCheckout should also check current loans

### Lainaus-sivulle asiakkaan hakuboksi

Lainaus ja palautus -osiossa jos meni Lainaus-osioon, tuli vastaan tyhjä sivu. Nyt sinne on lisätty hakuboksi, jolla voi hakea asiakasta.

<img width="1039" height="315" alt="kuva" src="https://github.com/user-attachments/assets/d6c58584-08e4-494b-808f-59e2617cab2f" />

Fokus menee edelleen kuitenkin yläreunan pikahakupalkkiin.

[Monday Minutes: Updated Checkout Page](https://www.youtube.com/watch?v=fM3lUCYdogs)

[39141](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39141) Add search box to checkout page


## Tietokanta

### Lisätty ja päivitetty skriptejä, joilla voi löytää ja korjata kenttiä, joissa on päivämääräarvona ‘0000-00-00’

* misc/maintenance/search_for_data_inconsistencies.pl skripti on päivitetty niin, että se etsii kentät, joissa on ‘0000-00-00’-arvoja
* Lisätty skriptiin misc/maintenance/fix_invalid_dates.pl toiminto, joka muuttaa ‘0000-00-00’-arvot NULL-arvoksi.

‘0000-00-00’-arvot voivat aiheuttaa
* API-virheitä
* Virhe 500 internal server erroreita
  * asiakashaussa
  * perustiedot-näytöllä kokoelmat-taulukossa

[31143](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31143) We should attempt to fix/identify all cases where ‘0000-00-00’ may still remain in the database

### Poistetuille auktoriteeteille deletedauthorities-taulu

Tämä lisää tietokantaan uuden deletedauthorities-taulun, joka säilöö poistetut auktoriteettitietueet samaan tapaan kuin deletedbiblio_metadata kuvailutietueet.

[30888](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30888) Add a table for deletedauthorities

## Maksut

### Mahdollisus lisätä huomautus kaikentyyppisiin tapahtumiin maksuissa

Tämä muutos mahdollistaa huomautusten lisäämisen kaiken tyyppisin tapahtumiin maksuissa, kuten alennuksiin, yksittäisten maksujen maksamiseen, yksittäisten maksujen poistamiseen, takaisinmaksuihin, maksujen palautuksiin ja maksujen perumiseen.

<img width="900" height="400" alt="kuva" src="https://github.com/user-attachments/assets/7f48c293-e582-4750-af65-4aaab21aae39" />

[23674](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23674) Allowing notes on all entries in patron Transactions table

[Monday Minutes: Add notes to fines and fees](https://www.youtube.com/watch?v=phBDkaiyS7c)

### Mahdollisuus lähettää manuaalisesti kuitti sähköpostiin maksusuorituksista/maksujen poistoista

Aiemmin pystyi lähettämään asiakkaalle sähköpostiin vain automaattisia maksukuitteja. Nyt on lisätty mahdollisuus manuaalisesti valita lähettää maksu/poistokuitti.

<img width="900" height="200" alt="kuva" src="https://github.com/user-attachments/assets/1e34b0dd-6e90-4ea0-a27b-20cf7c119c34" />

UseEmailReceipts-järjestelmäasetus on nimetty uudelleen muotoon AutomaticEmailReceipts. Asetus ei tarvitse olla päällä, jotta kuitteja voi lähettää manuaalisesti asiakkaille.

[33473](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33473) Allow to send email receipts for payments/writeoff manually instead of automatically

### Kaikki maksujen huomautukset muokattavaksi

Tämä muutos muuttaa kaikki maksuihin liittyvät huomautukset muokattavaksi. Vaatii käyttäjäoikeuden ‘edit_accountlines_notes’, joka löytyy updatecharge-oikeuden alta.

<img width="900" height="400" alt="kuva" src="https://github.com/user-attachments/assets/7f48c293-e582-4750-af65-4aaab21aae39" />

[37211](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37211) All notes in the patron account transactions table should be editable

### Tuki lisäkentille maksutyyppeihin (debit types)

Maksutyypeille on lisätty tuki lisäkentille. Lisäkenttien lisääminen onnistuu ylläpidossa Lisäkentät-osiossa. Lisäkentillä voi liittää maksukenttiin esim. erilaisia arvoja raportointia varten.

Ylläpito -> Lisäkentät

<img width="468" height="525" alt="kuva" src="https://github.com/user-attachments/assets/acacd51d-f2a0-400b-bcd9-afb887af5d12" />

Uusi lisäkenttä

<img width="525" height="232" alt="kuva" src="https://github.com/user-attachments/assets/e6c13bd0-1a4e-40cf-b724-e2cf04f48c0b" />

Listaus lisäkentistä

<img width="1432" height="191" alt="kuva" src="https://github.com/user-attachments/assets/a31427a3-94fd-4803-8962-f92a72c0fc2a" />

Lisäkentän lisääminen maksutyypille

<img width="945" height="489" alt="kuva" src="https://github.com/user-attachments/assets/e227ccc2-3961-4871-ad9f-61cd0c195ff6" />

Lisäkentän näkyminen maksutyyppien listauksessa

<img width="1050" height="385" alt="kuva" src="https://github.com/user-attachments/assets/75bf5aba-5fb6-4015-b572-230820e4a7bc" />



[38457](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38457) Add additional fields support to debit types

### Tuki lisäkentille credit-tyyppeihin (credit types)

Sama lisäys kuin yllä maksutyypeille, mutta credit-tyypeille.

[39177](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39177) Add additional fields support to credit types

## Varaukset

### LocalHoldsPriority-järjestelmäasetukseen mahdollisuus määrittää kirjastoryhmä

LocalHoldsPriority-järjestelmäasetukseen on lisätty vaihtoehtoja, joilla varauksen voi määrittää jäämään kiinni varausryhmän mukaan. Tällöin samaan kirjastoryhmään kuuluvan kirjaston varaus täyttyy ennemmin kuin toiseen ryhmään kuuluvan, korkeammalla prioriteetilla oleva varaus.

Toiminto koskee sekä niteiden palautusta että Varausjono-raporttia.

[Monday Minutes: LocalHolds Priority Updates](https://www.youtube.com/watch?v=h0FpWTWT_QU)

[20747](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=20747) Allow LocalHoldsPriority to fill by hierarchical groups system rather than individual library

    This enhancement adds the ability to set the “LocalHoldsPriority” system preference to more options:
    –Give Library (current behavior when on)
    –Give Library and Group
    –Give Library Group
    –Don't give (current behavior when off).
    The system preference will be updated in existing installations to match with the new options based on current settings.
    Note: The holds queue needs to be rebuilt after changing the preference to update items that have already been targeted by the queue.

### Niteen palautus saattoi täyttää väärän nidevarauksen, jos käyttäjällä useampi nidevaraus samaan tietueeseen

Niteen palautus saattoi täyttää väärän nidevarauksen, jos käyttäjällä oli useampi nidevaraus samaan tietueeseen.

[38650](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38650) We should only fill title level or specific item holds when a patron checks out an item

## Kaukolainat

### Tarkistus, onko teokseen tehty asiakkaalle jo aiemmin kaukolainapyyntö

Kaukolainamoduuliin on lisätty tarkistus, onko pyydettyyn teokseen tehty asiakkaalle jo aiemmin kaukolainapyyntö. Toiminnon saa päälle uudella ILLHistoryCheck-järjestelmäasetuksella.

[38441](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38441) Allow for an ILL history check workflow stage

### Kaukolainojen listaukseen räätälöitävät välilehdet

Tämä ominaisuus lisää ILLRequestsTabs-järjestelmäasetuksen, jolla voi määrittää näkyville erilaisia välilehtiä kaukolainojen listaukseen. Välilehdet voi määrittää suodattamaan näkyville tietyn tilaiset pyynnöt.

Esimerkkikonfiguraatio:
– name: New
status:
– NEW
– name: Requested or reverted
status:
– REQ
– REQREV
– name: Queued
status:
– QUEUED
– name: Empty
status:
– NONEXISTENT

[30200](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30200) Add customizable tabs to interlibrary loan requests list

### Kaukolainamoduuliin lisätty puuttuvia murupolkuja

Kaukolainamoduuliin on lisätty puuttuvia murupolkuja, joilla pääsee aiempaa helpommin siirtymään paikasta toiseen.

[38669](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38669) Staff interface: Automatic backend screen should provide option to go back to form

[38685](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38685) ILL pages have incomplete breadcrumbs

### Standard-lomake näyttää vain kirjastot, jotka on määritetty noutokirjastoksi

Standard-lomake näyttää valittavaksi vain ne kirjastot, jotka on määritetty kirjaston asetuksissa noutokirjastoksi.

[40075](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40075) ILL Standard form should only show libraries that are pickup_locations

## Listat ja Kori

### Listat- ja Kori-toiminnoissa nide-termit on muutettu nimeke-termeiksi

Listat- ja Kori-toiminnoissa on käytetty terminä "nide", kun esimerkiksi lisätään tai valitaan nimekkeitä. Nämä on nyt korjattu muotoon "nimeke".

Esim. Listat-toiminnossa oli aiemmin nappi "Lisää niteitä", vaikka se viittasi tietueeseen. Tämä on nyt muutettu muotoon "Lisää nimekkeitä".

Ennen muutosta:

<img width="900" height="300" alt="kuva" src="https://github.com/user-attachments/assets/cc919c43-75bf-49d3-881e-4d6ab1922250" />

Muutoksen jälkeen:

<img width="900" height="300" alt="kuva" src="https://github.com/user-attachments/assets/c1ce5d2b-38f1-4f3b-bf8d-7d07a1221724" />

[37177](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37177) “item” should be “record” in list page

### Listan poistosta varmistusilmoitus

Tämä lisää varmistusilmoituksen, kun listaa poistetaan Listasi- tai Julkiset listat -sivun kautta. Aiemmin varmistusilmoitusta ei ollut. Tämä myös yhtenäistää poistotoiminnon sen kanssa, miten se toimii, kun lista poistetaan ollessa listan tiedoissa.

[38302](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38302) Inconsistent delete confirmation dialog for “Delete list” buttons

### Perustiedot-näytölle linkki käyttäjän yksityisiin listoihin

Perustiedot-näytölle on lisätty linkki käyttäjän yksityiseen listaan, mikäli tietue on osa hänen listaansa.

<img width="900" height="300" alt="kuva" src="https://github.com/user-attachments/assets/c514cfa1-8863-4cf6-8c02-764ddbacdb14" />

[Monday Minutes: Links to Private Lists](https://www.youtube.com/watch?v=sYT-DAOtCLY)

[39238](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39238) Add links toward private lists in bibliographic record detail page in staff interface


## MARC-tietueet

### Huomautus sisällöstä -otsikkoa ei näytetä, jos MARC-kentän 520 indikaattori 1 on 8

Perustiedot-näytön XSLT-tiedostoon on lisätty ehto, että Huomautus sisällöstä -otsikkoa ei näytetä, jos MARC-kentän 520 indikaattori 1 on 8.

[38180](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38180) Don’t show label if 520 ind1=8 (MARC21)


## Viestit

### Template Toolkit -syntaksiin lisätty korvaaja items.fine-tägille

Aiemmin viesteihin on saatu asiakkaat maksut items.fine-tägillä, mutta se ei toimi Template Toolkit -syntaksia käytettäessä. Tätä varten on luotu pätkä

[% overdue.overdue_fines.total_outstanding | $Price %]

[17976](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=17976) TT syntax for notices – Add an equivalence for items.fine

### Viestiasetukset aikajärjestykseen

Viestiasetusten järjestys on muutettu niin, että ne ovat suunnilleen aikajärjestyksessä.

<img width="500" height="250" alt="kuva" src="https://github.com/user-attachments/assets/d36fd365-0b93-448e-8a75-1b4b886b8b98" />


[29194](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=29194) Patron messaging preferences should be logically ordered

### Ilmoitukset ja kuitit -osioon mahdollisuus tarkistella ja kopioida oletusviestipohja nykyisen paikalle

Ilmoitukset ja kuitit -osioon on lisätty ominaisuus, jolla käyttäjä voi tarkistella viestipohjan oletuspohjaa ja kopioida se halutessaan olemassa olevan pohjan tilalle.

View default -nappula

<img width="900" height="300" alt="kuva" src="https://github.com/user-attachments/assets/1d78a2a2-f22c-4dd5-9249-a214bbd0ab30" />

Copy to template -nappula

<img width="500" height="150" alt="kuva" src="https://github.com/user-attachments/assets/5bd7569e-cb48-43d3-b894-8960c5849dcc" />

[36815](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36815) Add the option to ‘Reset to default’ in the notices editor

### Asiakkaan tilin vanhentumisilmoitus viestiasetuksiin

Tämä muutos lisää asiakkaan viestiasetuksiin vaihtoehdon "Asiakastili on vanhentunut". Jos MembershipExpiryDaysNotice-järjestelmäasetus on käytössä, aktivoidaan viestiasetus automaattisesti kaikille vanhoille käyttäjille. Uutta asiakasta tehdessä valinta ei tule automaattisesti ellei sitä lisätä asiakastyypin oletusasetuksiin.

<img width="544" height="414" alt="kuva" src="https://github.com/user-attachments/assets/0ed16fb6-aca6-4457-a49f-4966f28bc76e" />

Asiakastyyppien asetuksissa on lisäksi uusi vaihtoehto _Pakota tilin vanhentumisilmoituksen lähettäminen_, jonka selityksenä on _Tee tilin voimassaolon vanhenemisilmoituksesta pakollinen kaikille tämän asiakastyypin asiakkaille ja estä asiakkaita poistamasta viestityypin valinta viestiasetuksista_.

Jos tässä on valinta asiakastyypillä, niin uudet viestiasetusvaihtoehdot eivät näy ja noudatetaan asiakastyypille asetettua oletusasetusta.

[Patron expiry notice sallittavaksi lähtemään vain sähköpostilla. #152](https://github.com/KohaSuomi/Koha-25x/issues/152)
  * Print-pohjan tyhjennys estää viestin muodostumisen sellaisille asiakkaille, joilla ei ole sähköpostiosoitetta

[30300](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30300) Add patron expiration email to patron messaging preferences

### Asiakastyypille määritys, voiko asiakas ottaa pois 'Asiakastili on vanhentunut' -viestiasetuksen

Asiakastyypille on lisätty määritys, voiko asiakas ottaa pois päältä 'Asiakastili on vanhentunut' -viestiasetuksen. Jos asetus on on päällä, asiakas ei voi ottaa viestiasetusta kokonaan pois päältä ja voi vain valita eri viestityyppien väliltä.

<img width="700" height="67" alt="kuva" src="https://github.com/user-attachments/assets/c11e1cca-54f1-4930-b862-035915e64034" />

[30301](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30301) Add an option to specify the patron expiration notices as mandatory by patron category

### Mahdollisuus lähettää MEMBERSHIP_EXPIRY-viesti printtinä

Tämä lisää membership_expiry.pl -skriptiin ominaisuuden lähettää MEMBERSHIP_EXPIRY-viesti printtinä lisäämällä siihen ehdollisen ja pakotusmoodin.

[32216](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32216) Send MEMBERSHIP_EXPIRY notice as print

This enhancement adds print notice functionality to the membership_expiry.pl script, by adding both conditional and and forced modes.When passing only –confirm, the script will check the patron’s record for an email address.If one is found, an email notice is generated. If one is not, a print notice is used instead.By adding a -p flag, print notices will be generated, even if an email address is present.

### Viestipohjia tukemaan Template Toolkitia

Seuraavat viestipohjat on muutettu tukemaan Template Toolkit syntaxia.

* [36109](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36109) Port default ODUE notice to Template Toolkit syntax

* [36110](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36110) Port default OVERDUES_SLIP to Template Toolkit syntax

* [36112](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36112) Port default CHECKOUT_NOTE notice to Template Toolkit syntax

* [36256](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36256) Port default MEMBERSHIP_EXPIRY notice to Template Toolkit syntax

* [37989](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37989) Allow Template Toolkit for PROBLEM_REPORT notice

* [36127](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36127) Port default HOLDPLACED and HOLD_CHANGED notices to Template Toolkit syntax

### Räätälöidyille viesteille tieto kirjautumiskirjastosta

Tämä muutos mahdollistaa sen, että räätälöityihin viesteihin pystyy sisällyttämään mukaan tiedon kirjautumiskirjastosta. Esim.: [% branch.branchname %] – kirjautumiskirjaston nimi, [% branch.branchaddress1 %] – kirjautumiskirjaston osoite, jne.

[38095](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38095) Custom patron messages should have access to information about the logged-in library they were sent from

### Päivämäärä-kenttien muotoilu viesteissä helpommaksi ja lyhyemmäksi

Tämä muutos lisää helpomman tavan muotoilla viestien päivämääriä.

Esim.

* Päivämäärä-kenttä: [% borrower.dateexpiry.strftime(‘%d-%m-%y’) %]
* Päivämäärä ja aika -kenttä: [% borrower.lastseen.strftime(“%d-%m-%y %H:%M”) %]
* Lokaali: [% borrower.dateexpiry.strftime(“%d %B %Y”, “nl_NL”) %]

[38758](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38758) Make formatting date and datetime fields in notices a bit shorter/easier


## Asiakkaat

### Lisää taattava -nappiin valikko eri asiakastyypeistä

Tämä muutos parantaa taattavan lisäämistä asiakkaalle (+ Lisää taattava). Jos taattavana voi olla useampi kuin yksi asiakastyyppi, Lisää taattava -painike sisältää nyt alasvetovalikon mahdollisista asiakastyypeistä. Tämä poistaa tarpeen valita asiakastyypin manuaalisesti asiakkaan lisäyslomakkeella – aiemmin, jos sitä ei muutettu, asiakastyyppi-alasvetovalikon ensimmäinen asiakastyyppi valittiin oletusarvoisesti.

[38429](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38429) Ambiguous patron category when adding a new guarantee

### Kutsumanimi-kenttä asiakastietoihin

Asiakastietoihin on lisätty uusi kutsumanimi-kenttä - preferred_name.

Kutsumanimi näytetään etunimen sijaan, jos kutsumanimi on tallennettu. Etunimi kopioidaan automaattisesti kutsumanimi-kenttään, jos se on tallennettaessa jätetty tyhjäksi (vaikka kenttä olisi piilotettu). Kohan eri näytöillä näytetään kutsumanimi-kentän tieto eli sitä ei voi käytännössä jättää tyhjäksi, jotta asiakkaan nimi näkyy oikein Kohan eri näytöillä.

Jos viesteihin halutaan käyttää kutsumanimeä, pitää käyttää preferred_name-kenttää.

[28633](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28633) Add a preferred name field to patrons

### Asiakkaan viimeksi nähty -päivämäärä päivittymään asiakkaan luonnissa

TrackLastPatronActivityTriggers -järjestelmäasetukseen on lisätty vaihtoehto, että asiakkaan viimeksi nähty -päivämäärä päivitetään, kun asiakastieto luodaan.

Tämä ominaisuus on jo meillä ennestään, koska se on meidän lisäämä ominaisuus.

[23486](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23486) TrackLastPatronActivityTriggers should have an option for patron creation

### Viesti asiakkaalle -vaihtoehto mukaan asiakkaiden erämuokkaukseen

Asiakkaiden erämuokkaukseen on lisätty mahdollisuus lisätä Viesti asiakkalle -toiminnon viesti. Laittamalla rastin kentän kohdalle saa poistettua erässä olevilta asiakkailta kaikki heille tallennetut viestit.

<img width="1023" height="178" alt="kuva" src="https://github.com/user-attachments/assets/3e021f16-8fb1-4862-b4e4-9800ab36a805" />

[27123](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=27123) Add messages to batch patron modification

### Pakota uudet virkailijoiden lisäämät asiakkaat vaihtamaan salasanansa

Tämä lisää asiakastyyppien ylläpitoon vaihtoehdon, jolla virkailijoiden lisäämien uudet asiakkaat pakotetaan vaihtamaan salasanansa ensimmäisen kirjautumisen yhteydessä.

Ei toimi Finnan kanssa.

[33462](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33462) Force password change for new patrons entered by staff

### Lajittelu 1 ja Lajittelu 2 asiakashaun tulostaulukkoon

Tämä lisää asiakashaun tulostaulukkoon sarakkeet Lajittelu 2 ja Lajittelu 2. Ne ovat oletuksena piilossa. Näitä asiakastietokenttiä ei käytetä meillä, joten ne voinee ollakin piilossa.

[34608](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=34608) Add sort1 and sort2 to patron search results


### Suojattu-merkinnän lisääminen ja poistaminen mahdolliseksi vain superlibrarian-oikeuksisille

Suojattu-merkinnän lisääminen ja poistaminen tilille on jatkossa mahdollista vain tunnuksilla, joilla on superlibrarian-käyttäjäoikeudet.

Miten suhtautuu meidän JS-rimpsuihin?

[36085](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36085) Setting and unsetting the protected flag should be limited to superlibrarian accounts

### Lukitun tilin -ilmoitus paremmaksi

Tili on lukittu -ilmoitusta on parannettu ja Huomio-laatikkoon on lisätty tarkempi tieto lukituksen syystä ja ohjeistusta, kuinka ratkaista tilanne.

<img width="500" height="70" alt="kuva" src="https://github.com/user-attachments/assets/28c12d06-0c73-4f97-bf83-2097af82981f" />

[25947](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=25947) Improve locked account message in brief patron info in staff interface

### Muutokset asiakasmääreisiin lokittumaan

BorrowersLog -järjestelmäasetus lokittaa jatkossa myös asiakasmääreisiin liittyvät muutokset kuten lisäykset, poistot ja muokkaukset.

<img width="750" height="200" alt="kuva" src="https://github.com/user-attachments/assets/ff26acba-77e7-4a26-877f-769df1d8af92" />

[26744](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26744) Log changes to extended patron attributes

### Asiakasmääreen pakollisuuden voi määrittää erikseen virkailijaliittymälle ja verkkokirjastolle

Asiakasmääreen pakollisuuden voi määrittää erikseen virkailijaliittymälle ja verkkokirjastolle asiakasmääreen muokkauksessa.

Testattava toimivuus Finnassa.

<img width="750" height="300" alt="kuva" src="https://github.com/user-attachments/assets/e6847fc7-6552-4bcb-a315-2ead91dee661" />


[35635](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35635) Expand patron attribute type mandatory field to allow different settings for OPAC and staff interface

### Lainaus- ja Tiedot-sivuilla näytetään jatkossa sekä debit- että credit-tyyppiset voimassaolevat maksut

Lainaus- ja Tiedot-sivuilla näytetään jatkossa sekä debit- että credit-tyyppisten voimassaolevien maksujen kokonaissumma. Aiemmin näytettiin vain debit-tyyppiset maksut, joka saattoi olla harhaanjohtavaa. Meillä tosin harvemmin on credit-tyyppisiä maksuja.

<img width="587" height="137" alt="kuva" src="https://github.com/user-attachments/assets/bd956dc9-0892-4c3c-8571-8d29b2ce2e36" />

[38532](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38532) Show both credits and debits on checkouts and details tabs in staff

### Kirjastokortin numeron muutokset saa lokittumaan erillisenä muusta asiakastietojen muokkauksista

Uudella CardnumberLog-järjestelmäasetuksella saa kirjastokortin numeroon tehtävät muutokset lokittumaan muutoslokille erillisenä toimintona irrallaan muista asiakkaan tietoihin tehtävistä muutoksista. Jos asetus ei ole päällä, tallentuu korttinumeroiden muutokset kuten ennenkin osana muita asiakastietojen muutoksia.

<img width="900" height="200" alt="kuva" src="https://github.com/user-attachments/assets/ad7d5a9c-a584-488d-819d-292767facf6d" />

Jos sekä CardnumberLog että BorrowersLog -asetukset ovat päällä, kirjautuu kirjastokortin numeron muutos lokille kahdesti. Tämän järjestelmäasetuksen tarkoituksena on ilmeisesti se, että kirjastokortin numeroon tehtävät muutokset voidaan säilyttää pidempään kuin muut asiakastietoihin tehtävät muutokset.

Tätä ei kannattane aktivoida, koska meillä action_logs-taulut säilytetään toistaiseksi.

[39452](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39452) Log cardnumber changes as distinct action within borrower logs

### Asiakkaalle lisättyjen viestien tietoja parannettu

Asiakkaalle lisättyjen viestien tietoja ja ryhmittelyä on parannettu. Viesteihin on lisätty näkyville, missä liittymässä (virkailija/verkkokirjsto) se näytetään ja saman liittymän viestit ryhmitellään peräkkäin.

<img width="768" height="265" alt="kuva" src="https://github.com/user-attachments/assets/5d66af0a-0b30-4fc9-a92d-ee2b1b00367c" />

[40367](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=40367) Improve display of messages on patron account

## REST API


### Listojen hakemiseen julkinen API endpoint

Tämä muutos lisää uuden julkisen API endpointin listojen hakemiseen.

Voiko tätä hyödyntää jotenkin Finnassa uutuus- yms. listojen hakemiseen? Onko sille tarvetta?

[28965](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=28965) Add public routes for lists

### Varausten poiston endpointiin lisätty mahdollisuus lisätä poiston syy

Delete hold API endpointiin on lisätty mahdollisuus lisätä poistolle syy.

On jo meillä

[30660](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30660) Add cancellation reason to holds delete endpoint


### APIn kautta voi muokata hold_date- ja expiration_date-arvoja varauksilta

Tässä on lisätty API endpointeja, joilla voi muokata varausten hold_date- ja expiration_date-arvoja.

On jo meillä.

[30661](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30661) Able to update more hold parameters via REST API

### Taulujen lisäkenttien määritykset haettavissa REST APIn kautta

[35197](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35197) Expose additional_field definitions through REST API

This enhancement adds a new REST API endpoint for exposing configured additional fields:
/api/v1/extended_attribute_types

Configured additional fields for a specific resource are queried as follows e.g. invoice:
/api/v1/extended_attribute_types?resource_type=invoice

### Endpoint listaamaan laina- ja maksusäännöt

Tämä lisää uuden /circulation_rules -endpointin, jolla voi hakea laina- ja maksusäännöt. Se vaatii parametreinä item_type, patron_category ja library ja hyväksyy vaihtoehdon 'rules' parametrinä sallien haluttujen sääntöjän listaamisen.

[36641](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36641) Add an endpoint to list circulation rules

### POST /checkouts endpoint hyväksymään viivakoodin tai item_id:n

Tämä lisää mahdollisuuden noutaa lainoista APIn kautta pelkällä viivakoodilla. Jos aiemmin käytössä oli vain itemnumber, piti tehdä kaksi erillistä api-kutsua, jotta haku viivakoodilla onnistui.

[37253](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37253) Enhance POST /checkouts endpoint to accept barcode or item_id


## Raportit

### JSON-raportit näyttävät vääriä tuloksia, jos käytössä on toistettuja parametrejä

Jos luotiin raportteja, joissa käytetään toistettuna ajonaikaisia parametrejä, otti JSON-muotoiset raportit huomioon vain ensimmäisen parametrin.

Tämä on jo meillä, koska tämä on meidän tekemä muutos.

[32413](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32413) JSON reports shows inaccurate results with repeated parameters

### Asiakkaiden vienti raportilta asiakkaiden erämuokkaukseen borrowernumberin perusteella

Raporteilta, joissa on ollut mukana kirjastokortin numero, on voinut viedä asiakkaita erämuokkaukseen. Nyt tämä on mahdollista myös silloin, kun raportin tuloksissa on mukana borrowernumber. Tämä lisäys on tehty, koska kaikilla asiakkailla ei ole kirjastokortin numeroa ja heidänkin tietoja halutaan muokata raporttien kautta.

<img width="427" height="334" alt="kuva" src="https://github.com/user-attachments/assets/999246a1-ba5b-42be-8c76-da67cd37d9f2" />

[37188](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37188) Batch patron modification from report results should be an option when borrowernumber is selected

### Kuljetuksille mahdollisuus lokitukseen

Tämä lisää uuden järjestelmäasetuksen TransfersLog, jolla voi laittaa niteiden kuljetukset lokittumaan action_logs-tauluun. Lokin avulla pystyy näkemään tarkemmin kuljetuksen eri vaiheet.

<img width="900" height="291" alt="kuva" src="https://github.com/user-attachments/assets/5fce0476-51a8-4712-9640-b8c10567fc5d" />

Pohdittava, onko tälle tarvetta muuten kuin ongelmatapauksissa, koska lisää action_logs-tauluun tallentuvan tiedon määrää huomattavasti.

[32034](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32034) Library branch transfers should be in the action logs

### Raporttien parametrien valintaan lisätty "monivalinta"

Jos raportissa käyttää parametriä, jolla valitaan useampi vaihtoehto, on valikko nyt helpompi käyttää, koska se sallii vaihtoehtojen haun ja valitsemisen. Valitut pystyy poistamaan x-nappia painamalla.

<img width="593" height="299" alt="kuva" src="https://github.com/user-attachments/assets/c4735cfd-ff9b-4b42-8e2b-3af5bdc0780c" />

[37050](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37050) Add select2 to SQL report multi select


## SIP2

### Lainassa olevan niteen lainaaminen mahdolliseksi automaateilla

Tämä lisää uuden järjestelmäasetuksen AllowItemsOnLoanCheckoutSIP, jolla voi mahdollistaa lainassa olevan niteen lainaamisen toiselle asiakkaalle automaateilla. Käyttötarkoituksena esim. asiakas pystyy lainaamaan omatoimiaikana vahingossa lainassa olevana hyllyyn päätyneen niteen.

Tämä ominaisuus on tuotu jo meille nykyiseen versioon.

[18317](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=18317) Allow check out of already checked out items through SIP

### Kolme uutta keepalive-konfiguraatiota SIPconfig.xml:ään

This change adds 3 new configuration options to the SIPconfig.xml. These are custom_tcp_keepalive, custom_tcp_keepalive_time, and custom_tcp_keepalive_intvl. Usage is documented in C4/SIP/SIPServer.pm. They are used to control TCP keepalives for the SIP server. Configuration of these parameters is essential for running a SIP server in Microsoft Azure.

[37087](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37087) Add support for TCP keepalive to SIP server

## Tiedonhaku

### Perustiedot-näytölle takaisin mahdollisuus suodattaa niteitä tilan mukaan

Versiossa 24.05 katosi mahdollisuus suodattaa perustiedot-näytöllä kokoelmat-taulukkoa tilan mukaan. Tämä toiminnallisuus on nyt saatu taas toimimaan.

[37334](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37334) Cannot filter holdings table by status (25.05.00)


### Nidehakuun mahdollisuus luoda jaettava linkki hakutulokseen

Tämä lisää nidehaun tulostaulukon yläpuolelle uuden "Kopioi jaettava linkki" -napin. Kun linkin jakaa työkaverille, saa hän nähtävilleen saman hakutuloksen kuin linkin kopioja/lähettäjä. Linkki pitää sisällään hakua varten valitut parametrit.

<img width="900" height="280" alt="kuva" src="https://github.com/user-attachments/assets/3b17c3b1-dedb-421c-bd02-510d3bfa170c" />


[14322](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=14322) Add option to create a shareable link for item searches


### Hae indekseistä -hakuun mukaan signum

Tämä lisää Hae indekseistä -hakuun mukaan mahdollisuuden hakea myös signumeista. Toiminto löytyy tarkasta hausta.

[36991](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36991) Add ability to scan call numbers index/search field


### Nidehaun tulostaulukon sarakkeet konfiguroitavaksi

Nidehaun tulostaulukko on muutettu sellaiseksi, että siinä näytettävät sarakkeet voi määrittää taulujen asetukset -sivulla ylläpidossa.

Määrittele-napista pääsee taulujen asetuksiin suoraan nidehaun taulun kohdalle.
<img width="898" height="326" alt="kuva" src="https://github.com/user-attachments/assets/8e58daf6-9c15-4421-ab11-4dae49289246" />

Taulujen asetuksissa sarakkeita voi piilottaa ja määrittää sellaisiksi, että käyttäjä ei pysty muuttamaan valintaa:

<img width="530" height="738" alt="kuva" src="https://github.com/user-attachments/assets/9165aadc-50c1-41e7-ab3a-1830433c640e" />

[37238](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37238) Add table settings to itemsearch results

### Lisätään puuttuva kielikoodi nor

Kohasta puuttui norjan kielikoodi nor ja se on nyt lisätty.

Tämä oli meillä jo ennestään lisättynä.

[37969](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37969) Add missing language code nor (Norwegian/inclusive)

### Uusi Elasticsearchin indeksi Current-publication-frequency

Yhteisön Elasticsearhcin mäppäyksiin on lisätty uusi indeksi Current-publication-frequency, johon kytketään kenttä 310a eli Nykyinen ilmestymistiheys.

Tutkittava, onko tarvetta lisätä tämä myös meille.

[36725](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36725) Add “current publication frequency” to Elasticsearch index mappings (MARC21 310$a)

### identifier-standard -indeksiin 028$a eli julkaisijan tunnus

Tämä lisää yhteisön Elasticsearch-mäppäyksiin identifier-standard-indeksiin mukaan 028$a-kentän eli julkaisijan tunnuksen.

Onko tarpeen lisätä meillekin?

[36729](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36729) Add publisher/distributor number (MARC21 028$a) to standard identifier search index

### Nimekkeen nosto korkeammalle hakutuloksissa, jos title-cover vastaa hakutermiä

Tässä on lisätty uusi järjestelmäasetus  ElasticsearchBoostFieldMatch, jolla saa nostettua sellaisten hakutulosten sijaa hakutuloksissa, joiden title-cover-tieto täsmää hakutermiä. Asetus ei vaadi uudelleenindeksointia, joten sitä voi helposti testailla vaikka kesken päivän.

Esim. haetaan termillä "Suomen laulu", nostetaan ne nimekkeet hakutuloslistan kärkeen, joissa löytyy title-cover-indeksistä (245a) täsmällinen vastaavuus.

[Monday Minutes: Elasticsearch updates](https://www.youtube.com/watch?v=chl-hK7XwgY)

[38694](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38694) Boost exact title matches in Elasticsearch


### Nidehaun tulostaulukkoon mukaan hankintapäivämäärä

Nidehaun tulostaulukkoon on lisätty hankintapäivämäärä eli dateaccessioned.

<img width="493" height="303" alt="kuva" src="https://github.com/user-attachments/assets/d404b5f5-5c00-4cd7-b3e9-873e83a0ae3d" />


[33729](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33729) Add a column for dateaccessioned to item search results

## Kausijulkaisut

### RoutingListNote-järjestelmäasetus html-muokkaukseksi

RoutingListNote-järjestelmäasetus on muutettu html-muokkaukseksi, jolla pystyy luomaan myös kieli- ja kirjastokohtaisia huomautuksia.

[35152](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35152) Convert RoutingListNote system preference to additional contents

### Kausijulkaisujen reklamointisivulle parannuksia

Kausijulkaisujen reklamointisivua on muokattu ja pyritty parantamaan toiminnallisuutta.

<img width="900" height="450" alt="kuva" src="https://github.com/user-attachments/assets/4a45cb4c-7491-4d8b-a635-363aa4d41a98" />

[37094](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37094) Improve layout of serial claims page

### Niteiden poistoon mahdollisuus poistaa samalla niteisiin liittyvät kausijulkaisunumerot

Niteiden poistoon on lisätty mahdollisuus poistaa samalla niteisiin liittyvät kausijulkaisunumerot.

Poistetaan niteiden eräpoistossa nro 1 ja valitaan, että poistetaan myös kausijulkaisunumero:
<img width="586" height="673" alt="kuva" src="https://github.com/user-attachments/assets/2b2b1296-3394-40a1-a870-81bb1ed2cc72" />

Tai Toiminnot-napin kautta yksittäinen nide ja valitaan, että poistetaan myös kausijulkaisunumero:
<img width="602" height="237" alt="kuva" src="https://github.com/user-attachments/assets/35417229-0822-4687-8c54-2d34bb4e308a" />

Poistettua nidettä vastaava kausijulkaisunumero on poistunut kausijulkaisutilauksesta:
<img width="1599" height="558" alt="kuva" src="https://github.com/user-attachments/assets/a1f3d383-0321-4af7-93de-e1387c2c0abb" />

[37115](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37115) Add the option to delete linked serials when deleting items

## Virkailijaliittymä

### Käyttäjän asettamat taulujen asetukset muistiin ja jaettavaksi

Taulujen asetukset -sivulla voi määrittää, että käyttäjän asettamat taulujen asetukset jäävät muistiin sivua vaihdettaessa sekä sen, että haun ja suodatuksen tila säilyy sivua vaihettaessa.

<img width="471" height="558" alt="kuva" src="https://github.com/user-attachments/assets/8b608eff-fd4f-47df-9d6f-2cb88fc90f0f" />

Lisäksi käyttäjä voi kopioida jaettavan linkin, jolla saa joko itse tai toinen käyttäjä saman asettelun käyttöön.

<img width="1166" height="643" alt="kuva" src="https://github.com/user-attachments/assets/1b4ff6da-ef13-4a18-bb3c-702045f8db5c" />

[33484](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33484) Ability to remember user’s selected table configuration and search filters for tables

This new feature adds two new options to the table settings.
When enabled the state of the table, meaning the column selection and search filters, will be restored to what as formerly set by the user.
* “Save configuration state on page change”: save the column visibility, length of the table and order in session.
* “Save search state on page change”: save the search and filtering in session.

Please note: When you hide columns permanently using the settings on the table configuration page in the administration module, it will require users to log out/log in again for the change to take effect.

Additionally a new button “Copy shareable link” is added to the tables. It will copy a link with the current state of the table into the clipboard, so you can save it as a bookmark or share it with someone else.

### StaffDetailItemSelection-järjestelmäasetus poistettu

StaffDetailItemSelection-järjestelmäasetus on poistettu, koska niteen valintasarake voidaan määrittää näkyviin ja pois näkyvistä Taulujen asetukset -sivulla.

Taulujen sarake-asetukset
<img width="427" height="841" alt="kuva" src="https://github.com/user-attachments/assets/204ae581-6b88-4750-8f09-4bbf37c7e536" />


[20411](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=20411) Remove StaffDetailItemSelection system preference and make the feature always on

### Käyttäjäoikeuksien kopiointi käyttäjältä toiselle

Käyttäjäoikeuksien ylläpito-sivulle on lisätty nappi, jolla saa kopioitua avoinna olevan käyttäjän käyttäjäoikeudet ja liittää ne sitten toiselle käyttäjälle, kun muokataan sen toisen käyttäjän käyttäjäoikeuksiaan.

Käyttäjäoikeuksien kopiointi:

<img width="900" height="200" alt="kuva" src="https://github.com/user-attachments/assets/ae05f48e-60cc-42b9-ba77-829434f558bf" />

Käyttäjäoikeuksien liittäminen:

<img width="978" height="250" alt="kuva" src="https://github.com/user-attachments/assets/c46f4d11-3e82-4b99-8d34-d8759ea7130c" />

Kun käyttäjäoikeudet on tallennettu, tulee valikkoon näkyville myös mahdollisuus unohtaa kopioidut käyttäjäoikeusvalinnat:

<img width="398" height="117" alt="kuva" src="https://github.com/user-attachments/assets/2d579fd4-f4e6-481c-a636-e910418c972d" />

[30623](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30623) Copy permissions from one user to another

### IntranetmainUserblock-järjestelmäasetus HTML-muokkaukseksi

IntranetmainUserblock-järjestelmäasetus on muutettu HTML-muokkaukseksi, joka mahdollistaa mm. eri kieliversioiden tekemisen teksteille sekä kirjastokohtaiset tekstit. Asetuksella saa lisättyä tekstiä Kohan etusivulle alareunaan linkkiboksien alapuolelle.

<img width="900" height="500" alt="kuva" src="https://github.com/user-attachments/assets/5b93db81-fea3-4543-bd2c-bc2d1b23ae2f" />

[35153](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35153) Convert IntranetmainUserblock system preference to additional contents

### Perustiedot-näytöllä määritettäväksi Kokoelmat-välilehdellä näkyvien niteiden määrä per sivu

Taulujen asetuksissa voi määrittää, kuinka monta nidettä per sivu näytetään perustiedot-näytöllä Kokoelmat-välilehdellä.

Tämä on jo meillä.

[35191](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35191) Make entries per page configurable for items table on staff detail page

### Bootstrap 5 -päivitys

Kohassa siirrytään Bootstrapin versiosta 4 versioon 5, mikä tarkoittaa, että kaikki meidän omat paikalliset piilotukset ym. ulkonäkösäädöt pitää testata huolella. Osa ei välttämättä toimi sellaisenaan enää ja niitä joudutaan säätämään.

Bootstrap 5 on uusin versio avoimen lähdekoodin CSS-kehyksestä, joka on suunniteltu helpottamaan responsiivisten ja mobiiliystävällisten verkkosivustojen kehittämistä. Se tarjoaa valmiita komponentteja, responsiivisen ruudukkojärjestelmän ja JavaScript-pohjaisia lisäosia. 

Bootstrap 5 on suosittu työkalu HTML-, CSS- ja JavaScript-sivustojen kehittämiseen. Se sisältää valmiita käyttöliittymäkomponentteja, kuten lomakkeita, painikkeita ja navigointia. Bootstrap 5 on ilmainen ja avoimen lähdekoodin, ja sen tavoitteena on yhtenäistää sivustojen ulkoasua ja helpottaa ylläpitoa.

[35402](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35402) Update the OPAC and staff interface to Bootstrap 5

### Kadonneiden niteiden käsittelyn säännöille oma osio järjestelmäasetusten Lainaus ja palautus -osioon

Kadonneiden nitedien käsittelyn säännöille on tehty oma osio järjestelmäasetusten Lainaus ja palautus -osioon.

<img width="900" height="500" alt="kuva" src="https://github.com/user-attachments/assets/3d98ea76-3e59-4bf5-b35e-758ec5573496" />

[36777](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36777) Create a new section for system preferences related to lost item handling

### Tiedonhaun tuloslistassa kirjastoille HTML-luokat

Tiedonhaun tuloslistassa Sijainti-sarakkeen kirjastoille on lisätty HTML-luokat, mikä mahdollistaa niiden yksilöllisen muokkaamisen CSS:llä/JS:llä.

[37004](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37004) Staff search results: Add a HTML class ( branchcode ) to each item entryin the results list

### Hyllypaikka omaksi sarakkeekseen Kokoelmat-taulukossa

Hyllypaikka on siirretty omaan sarakkeeseen tietueen perustiedot-näytöllä Kokoelmat-taulukossa. Aiemmin se oli kotikirjasto-sarakkeessa sulkeissa kirjaston nimen alapuolella.

Muutos mahdollistaa mm. niteiden järjestämisen hyllypaikan mukaan.

<img width="778" height="427" alt="kuva" src="https://github.com/user-attachments/assets/eeb77c0a-d47b-478d-8781-2f47fd1264f4" />

[15461](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=15461) Add shelving location to holdings table as a separate column

### StaffLoginInstructions-järjestelmäasetus HTML-muokkaukseksi

StaffLoginInstructions-järjestelmäasetus on muutettu HTML-muokkaukseksi. Asetukseen voi lisätä ohjeita, jotka näkyvät kirjautumissivulla. Muutos mahdollistaa eri kieliversioiden lisäämisen ohjeista.

[35154](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35154) Convert StaffLoginInstructions system preference to additional contents

### API-avainten ylläpitoon "Kopioi leikepöydälle" -nappulat

API-avainten ylläpitoon on lisätty "Kopioi leikepöydälle" -nappulat Client ID:n ja Secretin perään. Tämä helpottaa tietojen kopiointia.

<img width="832" height="431" alt="kuva" src="https://github.com/user-attachments/assets/444007c6-ba89-4ce2-bf91-b1d2640eed6e" />

[36275](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36275) The displayed values for ‘client ID’ and ‘secret’ need copy to clipboard buttons when managing API keys in patron accounts

### Asiakashaun tuloksiin näkyviin tieto käytetyistä hakutermeistä ja valinnoista

Asiakashaun tuloksiin on lisätty näkyviin tieto käytetyistä hakutermeistä ja mitä valintoja on tehty. Myöskin taulukon suodatuksiin kirjoitetut hakutermit päivittyvät reaaliaikaisesti taulukon yläpuolella olevaan koontiin käytetyistä hakutermeistä.

<img width="529" height="265" alt="kuva" src="https://github.com/user-attachments/assets/8c979c45-09a9-4632-8aa7-7ef5a18caea3" />

Tässä näkymässä on nextillä jotain häikkää, koska hakutermit pitäisi näkyä selkokielisenä. Testattava uudelleen vielä.

[38116](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38116) Patrons search description should be built from DT’s search settings

### Raportti-osion aloitussivulle lisätty CSS-luokat pääosiolle

Tämä lisää CSS-luokat kaikkiin pääosiohin raporttien aloitussivulle
* Reports dictionary: rep_dictionary
* Statistics wizards: rep_wizards
* Report plugins: rep_plugins
* Top lists: rep_top
* Inactive: rep_inactive
* Other: rep_other

Tässä myös korjataan otsikkotasot H5->H2.

[38521](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38521) Add classes to reports homepage

### Lisäkentät-sivu ylläpidossa järjestetty uusiksi

Lisäkentät-sivu ylläpidossa on järjestetty uusiksi niin, että taulut on ryhmitelty ja listattu aakkosiin moduulin ja taulun nimen mukaan.

<img width="352" height="532" alt="kuva" src="https://github.com/user-attachments/assets/74d86092-ff8d-4048-be6d-f18c52c09f9e" />

[38662](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38662) Additional fields admin page hard to read

### Kirjastoille lisäkenttiä

Lisäkentät-osioon ylläpidossa on tullut mahdollisuus lisätä kirjastoille lisäkenttiä.

Lisäkentät taululle branches eli kirjastoille
<img width="900" height="200" alt="kuva" src="https://github.com/user-attachments/assets/565f79ad-b72f-4d12-9226-84151b0eaf3b" />

Lisäkenttä kirjaston muokkauksessa
<img width="516" height="295" alt="kuva" src="https://github.com/user-attachments/assets/65ffc7b0-0ca5-42bc-87a4-18c9ff4b9bc7" />

[38663](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38663) Add additional fields to libraries


### CSS-luokat Niteet-sivulle

Tietueen Niteet-sivulle on lisätty CSS-luokat kaikille kentille, jolloin niiden piilottaminen tai muunlainen säätäminen on helpompaa.

Pitää käydä läpi meidän nykyiset piilotukset.

Field name: class name
Record information:
– Biblionumber: biblionumber
– Item type: itemtype
– Rental charge: rentalcharge
– Daily rental charge: rentlcharge_daily
– Hourly rental charge: rentalcharge_hourly
– ISBN: isbn
– Publication details: publication_details
– Volume: volume
– Physical details: physical_details
– Notes: biblio_note
– No. of items: item_count
Item information:
– Home library: homebranch
– Item type: itype
– Collection: ccode
– Item call number: itemcallnumber
– Copy number: copynumber
– Shelving location: location
– Replacement price: replacementprice
– Materials specified: materials
Statuses:
– Current library: holdingbranch
– Current renewals: renewals_count
– Lost status: lost
– Damaged status: damaged
– Withdrawn status: withdrawn
Priority:
– Exclude from local holds priority: local_holds_priority
– Bookable: bookable
History:
– Order date: order_info
– Accession date: dateaccessioned
– Invoice number: invoice
– Total checkouts: issues
– Last seen: datelastseen
– Last borrowed: datelastborrowed
– Last borrower: previous_borrowers
– Paid for?: paidfor
– Serial enumeration: enumchron
– Public note: itemnotes
– Non-public note: itemnotes_nonpublic

[38790](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38790) Add HTML classes to item information fields for a record – item page (moredetail.pl)

### Lainaus ja palautus -sivulle lisätty HTML-luokat eri osiolle

Lainaus ja palautus -sivulle on lisätty HTML-luokat eri osiolle, jolloin esim. niiden piilottaminen on helpompaa.

Tarkistettava meidän nykyiset piilotukset.

[38994](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38994) Add class attributes to the circulation homepage to ease customization

### Kirjastorajoitus-valintaan parannuksia nidetyypeissä, asiakastyypeissä ja auktorisoiduissa arvoissa

Kirjastorajoitus-valintaan on tehty parannuksia nidetyypeissä, asiakastyypeissä ja auktorisoiduissa arvoissa. Valikosta on nyt helpompi valita useampi kirjasto. Useamman kirjaston voi valita joko yksitellen tai pitämällä ctrl-näppäintä alhaalla kirjastoja valitessa.

<img width="648" height="141" alt="kuva" src="https://github.com/user-attachments/assets/40ed89e3-615a-4fed-9cb4-b8ee9813cfeb" />

[39099](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39099) Use select2 to select library limitations in item types, patron categories, and authorized values


## Ylläpito

### language-järjestelmäasetus nimetty uudelleen muotoon StaffInterfaceLanguages

language-järjestelmäasetus on nimetty uudelleen muotoon StaffInterfaceLanguages, jotta se olisi selkeämpi.

[27490](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=27490) Rename system preference language to StaffInterfaceLanguages

### Äänihälytysten asettaminen itsepalvelulainaukseen (SCO) helpommaksi

Äänihälytysten asettaminen itsepalvelulainaukseen (sco) on tehyt helpommaksi. Ne on määritettävissä ylläpidossa Äänihälytykset-osiossa ja itsepalvelua varten ei tarvitse enää määrittää koko URL-osoitetta, vaan voi käyttää virkailijaliittymän tapaan CSS-luokkia.

[33731](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33731) Allow audio alerts to be used on SCO pages

### Lisäkenttiin mahdollisuus määrittää kenttä toistettavaksi

Tämä tekee mahdolliseksi määrittää taulun lisäkentän toistettavaksi.

Tältä se näyttää aqorders-taululle eli tilauksille:

<img width="550" height="321" alt="kuva" src="https://github.com/user-attachments/assets/6b4140d5-0f9e-44a2-945c-5290a048a659" />

Kirjastoille lisätessä se näyttää tältä:

<img width="513" height="229" alt="kuva" src="https://github.com/user-attachments/assets/61e56547-4545-48e7-a7c2-3eb5076f653a" />

Kirjastoa muokatessa se näyttää tältä, kun lisäkenttää oli valittu auktorisoitu arvo kielikoodit (valintabokseina):

<img width="900" height="500" alt="kuva" src="https://github.com/user-attachments/assets/02cc3c37-ea5e-4b8e-bc47-0c0c6e48f4d8" />

Tältä se sitten näyttää kirjaston tiedoissa, kun auktorisoituja arvoja on valittu kirjastolle toistuvaan lisäkenttään:

<img width="422" height="102" alt="kuva" src="https://github.com/user-attachments/assets/8ccb8b80-ca80-4590-bda3-fe65745c5c5d" />


[35044](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35044) Additional fields: Allow for repeatable fields

### EmailPatronWhenHoldIsPlaced-järjestelmäasetus siirretty Varausasetukset-osioon järjestelmäasetuksissa

EmailPatronWhenHoldIsPlaced -järjestelmäasetus on siirretty Lainaus ja palautus- osion Varausasetuksiin.

<img width="538" height="586" alt="kuva" src="https://github.com/user-attachments/assets/22bf8d72-0386-47fc-931d-e660f687af5e" />

[37436](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37436) Move EmailPatronWhenHoldIsPlaced to holds policy system preferences

### Taustatyöt-sivun näkymän suodatusta muutettu

Taustatyöt-sivun taulukko näyttää nyt oletuksena viimeisimmät työt sen tilasta riippumatta. Töistä voi suodattaa näkyviin nykyiset (odottavat ja tällä hetkellä työn alla olevat) taustatyöt laittamalla rastin ruutuun "Vain nykyiset taustatyöt". Sivulta poistuu siis nykyinen mahdollisuus tehdä valinta "Sisällytä vain taustatyöt, jotka on aloitettu viimeisen tunnin aikana".

[37888](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37888) Default filtering of background jobs could be improved

## Sivupohjat

### Asiakkaan Tiedot- ja Lainaus -sivuilta poistettu Maksut-välilehti taulukosta

Asiakkaan Tiedot- ja Lainaus -sivuilta poistetaan Maksut-välilehti, joka näytti asiakkaan maksujen määrän summana. Välilehdellä ei ollut käyttöä, koska maksujen määrän näkee myös yläreunan huomautus-osiosta ja vasemman reunan Maksut-osiosta tarkemmin.

<img width="604" height="206" alt="kuva" src="https://github.com/user-attachments/assets/4e3f0a3e-cba2-4826-bff2-120a7e0fa04b" />

[37578](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37578) Remove the Charges tab from checkout and patron details

### Tietueen Niteet-sivulle muutoksia

Tietueen Niteet-sivulle on lisätty vasemman reunan valikkoon Niteet-otsikon alle teoksen niteiden viivakoodit ja niihin linkki kyseisen niteen kohdalle.

Jos niteellä ei ole viivakoodia, näytetään itemnumber.

Mikäli niteitä on paljon (noin 15 tai yli), muodostuu vasempaan reunaan niteiden kohdalle rullattava osio/sivupalkki.

Niteiden tiedot keskiosassa ovat avattavissa ja supistettavissa.

<img width="871" height="699" alt="kuva" src="https://github.com/user-attachments/assets/08a73e06-f530-4436-ae5d-b477202729db" />


[7508](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=7508) Collapsable items on items tab

### Tietoja Kohasta -sivu varoittamaan, jos Plack ei ole käynnissä

Tietoja Kohasta -sivulle on lisätty varoitus, mikäli Plack ei ole käynnissä. CRFS ei toimi ilman Plackia.

<img width="319" height="491" alt="kuva" src="https://github.com/user-attachments/assets/7da5e497-7614-4927-8aca-86c4b84f41ad" />

[39305](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39305) About page must warn if Plack is not running (25.05.00)

## Työkalut

### Lokien katselu -sivulle epäaktiivisille osiolle linkki sitä vastaavaan järjestelmäasetukseen

Lokien katselu -sivulle on lisätty pois käytöstä olevien osioiden kohdalle huutomerkki ja siihen linkki järjestelmäasetukseen, jolla kyseisen lokituksen saa päälle. Jos käyttäjällä on tarvittavat käyttäjäoikeudet, pääsee hän siitä siirtymään huutomerkkiä klikkaamalla suoraan kyseiseen järjestelmäasetukseen.

<img width="710" height="188" alt="kuva" src="https://github.com/user-attachments/assets/cc814657-2b05-4a4d-ace8-fd83c13966c6" />

[37103](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37103) Link log viewer options to corresponding system preference

### Nidettä luodessa tallentuu luotavat tiedot diffinä muutoslokille

Kun luodaan nidettä tallentuu myös luotavat tiedot diffinä muutoslokille, jos action on ADD tai CREATE.

[37943](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37943) Object creation should be logged with a JSON diff of changes, implement for items

### Niteen poistotiedot tallennetaan muutoslokille diffinä

Niteen poistotiedot tallennetaan muutoslokille diffinä, jos action on DELETE.

[37944](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37944) Object deletion should be logged with a JSON diff of changes, implement for items

### Inventaario-työkaluun Lisävalinnat-kohtaan kaksi uutta vaihtoehtoa

Inventaario-työkaluun on lisätty Lisävalinnat-kohtaan kaksi uutta vaihtoehtoa 
* Lisää kadonneet niteet raporttiin:
* Lisää ongelmattomat niteet raporttiin:

<img width="295" height="175" alt="kuva" src="https://github.com/user-attachments/assets/8a8f480b-ce32-4621-9ba6-179067cd0df5" />

[18657](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=18657) Inventory tool should display more statuses/problems

### Suojattu-merkintä muokattavaksi asiakkaiden erämuokkauksen kautta

Suojattu-merkintä on mahdollista muokata asiakkaiden erämuokkauksen kautta.

<img width="536" height="214" alt="suojattu" src="https://github.com/user-attachments/assets/642b14d7-465e-405e-8043-9e1c7a09aa2b" />

[37360](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37360) Add ‘protected status’ as one of the things that can be updated via batch patron modification

### Diff/Erot-sarake Muutosloki-työkaluun

Muutosloki-työkaluun on lisätty uusi Diff/Erot-sarake, joka näyttää action_logs-taulun diff-sarakkeen sisällön. Sarakkeessa näkyy aikaisempi tieto (O) ja uusi tieto (N) arvoista, jotka muuttuivat. Kaikki toiminnot eivät vielä tallenna diff-tietoa, joten tämä näytetään vain silloin, kun arvo on tallennettu.

<img width="900" height="545" alt="Diff/Erot-sarake varausten muutoslokilla" src="https://github.com/user-attachments/assets/fa93cffc-55a0-446b-9de5-322c16281b04" />

[39628](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39628) Display ‘diff’ in action logs

### Käyttäjät ilman edit_catalogue -oikeutta eivät voi poistaa tietuetta niteiden poistossa eräajossa

Käyttäjät ilman edit_catalogue -oikeutta ovat voineet aiemmin poistaa kuvailutietueen niteiden poistossa eräajossa, jos on valituna "Poista tietueet, jos kaikki niteet poistettu.". Tämä on nyt muutettu niin, että poistaminen ei onnistu ilman edit_catalogue-oikeutta.

Tätä toimintoa on käytetty Koha-Suomen kirjastoissa kiertämään tarve antaa pelkkiä poistoja tekevilleä edit_catalogue-oikeus. Pohdittava kimpoissa, kuinka toimitaan jatkossa. Uudesta delete_biblio_records (tai vastaavan) lisäyksestä on [bugi](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35953), mutta se on Failed QA -tilassa.

[39848](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39848) Users without edit_catalogue permission can delete the record if no items remain from the batch item deletion tool (25.05.00)

## Verkkopalvelut

### OAI-PMH noudattamaan OpacHiddenItems ja OpacHiddenItemsHidesRecord -järjestelmäasetuksia

OAI-PMH:n koodi on muutettu noudattamaan OpacHiddenItems ja OpacHiddenItemsHidesRecord -järjestelmäasetuksia, kun kaikki niteet on piilotettu. Tässä tapauksessa palvelin palauttaa tietueen "poistettuna", jolloin jos viimeinen/ainoa nide piilotetaan kyseisillä asetuksilla, seuraava harvesterointi huomioi muutoksen ja "poistaa" tietueen.

Tätä pitää testata Finnan kanssa.

[31161](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=31161) OAI-PMH – Honour OpacHiddenItems system preferences

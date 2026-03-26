## Muutosloki

Pvm|Muutos
---|---
28.11.2025| Siirretty _Piilota Näytä aina varaukset -täppä varauksenteko-sivulla_ **Ei tarpeellisiin**
2.12.2025| Siirretty _Piilota Ensisijainen yhteydenottotapa -valinta asiakkaan muokkauksesta_ **Ei tarpeellisiin**
18.12.2025| Lisätty Asiakastietojen vapaaehtoiseiin Piilota Asiakkaat->Tiedot-sivulla vaihtoehtoinen yhteys ja osoite-osiot
19.12.2025| Lisätty Tiedonhaun vapaaehtoisiin Piilota Perustiedot-näytöltä Kokoelmat-taulukosta Tila-valikosta vaihtoehtoja
13.2.2026 | Poistettu Piilota varausruudusta asiakkaan yhteystiedot -kohdasta alin rimpsu, koska se piilotti palautus-sivulla mahdollisuuden vaihtaa kirjastoa.
25.2.2026 | Muutettu Piilota varausruudusta asiakkaan yhteystiedot, kun käytössä automaattinen varauksen kiinni jääminen -kohdasta boremail-kohta toisenlaiseksi
23.3.2026 | Lisätty Tiedonhaku-osion vapaaehtoisiin Muuta Kokoelmat-taulukko Perustiedot-näytöllä koko näytön levyiseksi
26.3.2026 | Lisätty Lainaus ja palautus vapaaehtoisiin Piilota Kerättävät käyttövaraukset-painike lainaus ja palautus-sivulta

## Toimivaksi testatut

Muuttuneisiin rimpsuihin on lisätty huomautus "Muuttunut versioon 25".

Kannattaa poistaa kaikki vanhat CSS-rimpsut IntranetUserCSS-järjestelmäasetuksesta ja lisätä ne sitten uudelleen tämän sivun perusteella. Näin järjestelmäasetukseen ei varmasti jää vanhoja rimpsuja (jopa useamman versionvaihdon takaisi, joita ei enää tarvita).

### Kimpan logo

Kimpan logo näkyville kirjautumissivulle ja vasempaan yläreunaan. Näissä esimerkeissä on Siilinjärven logo.

```
/*LOGOT*/

/* Lisää kimpan logo kirjautumis-sivulle */
#login h1{
background:  url('data:image/png;base64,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');
 background-repeat: no-repeat;
 background-position: center;
 background-size: contain;
 background-repeat: no-repeat;
}

/* Kimpan logo näkyviin yläreunaan */
/* Logon lisääminen base64-muodossa vasempaan reunaan yläpalkkiin ja Koha-logon piilotus. Logon saa muutettua base64-muotoon verkosta löytyvillä työkaluilla, hae hakukoneella image to base64 ja valitse jokin työkalu ja muunna kimpan logokuva sillä koodiksi. Kopioi koodi ja vaihda se tässä olevan koodin tilalle. */
#logo.navbar-brand:after {
  background: url(data:image/png;base64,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LCPO3WVNLmZwnDRsLb3SOJreHxTfRXQn1m1PwkOg19ayL9b/y5bSTN3/uOtO9oN4qgYCpLBS+lp1JbsZ/ah0wf60PV+u09+LTOGrzfXxfOwy4pihx/EsNY6m97Ln4/CGl3nou55ld/G3sg9rvt3eLg0bYiP7AVwp3cIHXQ6eWyv8hqbp3+k54txdOPT+je19TWUp+zynXke83G6L7ZYrrBm8Dtl6aypX+HtZqfsb6FJxD8zZ1yKxVnffw7fHFIpr8ciV7iapVHhrxbO6HawZ83u17qAcvfjl5eVl6DL0LXuzHfIs+4KuNeH/wUCEbLvlR/apxHcDGJVzDHQAANzx1IcOAMDZItABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAcINABAHCAQAcAwAECHQAABwh0AAAc+B+29+TLYQ4WFwAAAABJRU5ErkJggg==);
  background-size: 68px 28px;  
  display: block;
  width: 68px; 
  height: 28px;
  content:"";
}

/* Yläkulman Koha-logon piilotus */
.navbar-brand > img {
    display:none;
}
```

### Asiakastiedot, suositeltavat

#### Säädä Viesti asiakkaalle -viestin väriä

```
/* Säädä Viesti asiakkaalle -viestin väriä */
#messages.circmessage span { color:#009900; font-weight: bold;}
#messages.circmessage span.circ-hlt { color:#cc0000; }
```

#### Piilota Näkyy kuljetuskuitissa -vihjeet asiakkaan muokkauksessa

```
/* Piilota asiakkaan muokkauksessa Yhteystiedot-boksista Näkyy kuljetuskuitissa -vihjeet näkyvistä */ 
fieldset#memberentry_contact.rows div.hint { display: none; }
```

#### Piilota Tiedot-sivulta eri osioista Muokkaa-napit

```
/* Piilota asiakkaan tiedot -näytöltä osioiden muokkaa-napit. Jatkossa muokkaus onnistuu vain yläreunan Muokkaa-napista */
body#pat_moremember a[href*="&step="] { display: none; }
```
#### Piilota Ei asiakas -takaaja -osio asiakkaan muokkauksesta

```
/* Piilota Ei asiakas -takaaja -kohta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat fieldset#non_patron_guarantor.rows { display:none; }
```

#### Piilota asiakkaan viestiasetuksista ennakkoilmoituksen viive-arvoista arvot 0 ja 8-30

Jos ennakkoilmoituksen lähetysajankohdaksi on valittu 0 päivää, niin viesti ei lähde ollenkaan.

```
/* Asiakkaan viestiasetukset, ennakkoilmoituksen viive-vaihtoehdoista arvot 0 ja 8-30 piiloon */
body#pat_memberentrygen.pat [name="2-DAYS"] :is([value='0'], [value='8'], [value='9'], [value='10'],
 [value='11'], [value='12'], [value='13'], [value='14'], [value='15'], [value='16'], [value='17'], [value='18'], [value='19'], [value='20'],
 [value='21'], [value='22'], [value='23'], [value='24'], [value='25'], [value='26'], [value='27'], [value='28'], [value='29'], [value='30']) { display:none; }
```


#### Piilota ennakkoilmoituksen valinnasta 0 päivän keston

Tätä ei tarvita, jos edellinen rimpsu on käytössä. Jos ennakkoilmoituksen lähetysajankohdaksi on valittu 0 päivää, niin viesti ei lähde ollenkaan.

```
/* Piilota ennakkoilmoituksen valinnasta 0 päivän keston. Käy lisäksi valitsemassa asiakastyyppien ylläpidossa asiakastyyppien viestiasetuksiin jotain muuta kuin 0 oletukseksi. Valinta tehtävä kaikille asiakastyypeille erikseen. */
body#pat_memberentrygen.pat fieldset#memberentry_messaging_prefs.rows option[value='0'] { display:none; }
```

#### Käyttäjänimi-kentän piilotus salasananvaihto-sivulla

```
/*Käyttäjänimi-kentän piilotus salasananvaihto-sivulla*/
/* /cgi-bin/koha/members/member-password.pl?member=?????? */
form[action="/cgi-bin/koha/members/member-password.pl"] ol li:nth-child(1) {
  display: none;
}
```

#### Piilota Kooste-sarake Kohan viestiasetustaulusta Tiedot-sivulla ja asiakkaan muokkauksessa

```
/* Piilota Kooste-sarake Kohan viestiasetustaulusta Tiedot-sivulla ja asiakkaan muokkauksessa. */
fieldset#memberentry_messaging_prefs th:nth-child(5),
fieldset#memberentry_messaging_prefs td:nth-child(5),
div#patron-messaging-prefs th:nth-child(5),
div#patron-messaging-prefs td:nth-child(5) {
  display:none;
}
```

#### Piilota Poista myöhästymismaksut palautettaessa -täppä

```
/* Asiakkaan tiedot -sivulla lainat-taulu */
/* Piilota Poista myöhästymismaksut palautettaessa -täppä */
#pat_moremember #issues-table label[for="exemptfine"] { display:none; }
#pat_moremember #issues-table input#exemptfine { display:none; }

/* Lainaus-sivulla Asiakkaan lainat-taulu */
/* Piilota Poista myöhästymismaksut palautettaessa -täppä */
#circ_circulation #issues-table label[for="exemptfine"] { display:none; }
#circ_circulation #issues-table input#exemptfine { display:none; }
```

#### Piilota asiakkaan Lainaus-sivulla Muokkaa-nappi Kortti kadonnut -ilmoituksen perästä

```
/* Piilota asiakkaan Lainaus-sivulla Muokkaa-nappi Kortti kadonnut -ilmoituksen perästä, koska tietoja ei voi sitä kautta tallentaa sotu-avaimen tarkistuksen vuoksi */
body#circ_circulation.circ a[href*="&step="] { display: none; }
```

#### Piilota Näytä aina lainat reaaliaikaisesti -täppä

```
/* Piilota Näytä aina lainat reaaliaikaisesti / Always show checkouts immediately -täppä. Piilottaa sekä lainaus- että tiedot-näytöltä. */
body#circ_circulation.circ input#issues-table-load-immediately { display: none; }
body#circ_circulation.circ label[for="issues-table-load-immediately"] { display: none; }
body#pat_moremember.pat input#issues-table-load-immediately { display: none; }
body#pat_moremember.pat label[for="issues-table-load-immediately"] { display: none; }
```

### Asiakastiedot, vapaaehtoiset

#### Piilota asiakastietojen tulosta-valikosta Tulosta erääntyneet

Muuttunut vähän versioon 25. Vanhakin toimii, mutta tämä on lyhyempi.
```
/* Piilota asiakastietojen tulosta-valikosta Tulosta erääntyneet */ 
body#pat_moremember.pat ul.dropdown-menu a#print_overdues { display: none; }
body#circ_circulation.circ ul.dropdown-menu a#print_overdues { display: none; }
```

#### Piilota asiakastietojen tulosta-valikosta Asiakastietojen yhteenveto

Muuttunut versioon 25. Vanhakin toimii, mutta tämä on tarkempi ja lyhyempi.
```
/* Piilota asiakastietojen tulosta-valikosta Asiakastietojen yhteenveto */ 
body#pat_moremember.pat ul.dropdown-menu [data-code="printsummary"] { display: none }
body#circ_circulation.circ ul.dropdown-menu [data-code="printsummary"] { display: none }
```

#### Piilota Näytä takaajalle lainat ja Näytä takaajalle maksut -tiedot asiakkaan Tiedot-sivulta

```
/* Piilota Näytä takaajalle lainat ja Näytä takaajalle maksut -tiedot asiakkaan Tiedot-sivulta */
#patron-privacyguarantor + li { display: none; }
#patron-privacyguarantor { display: none; }
```


#### Noutomuistutuksen piilotus asiakkaan viestiasetuksista muokkauksessa ja tiedot-sivulla

**Muuttunut versioon 25**, viestiasetustaulukon rivit ovat saaneet kaikki oman tunnisteen.

```
/* Noutomuistutuksen piilotus asiakkaan viestiasetuksista muokkauksessa ja tiedot-sivulla */
tr#hold_reminder_message { display:none; }
```
#### Piilota asiakastietojen Muita toimintoja -valikosta Päivitä lapsi aikuiseksi

Muuttunut versioon 25. Aiempi versio piilotti vain Tiedot-sivulta.

```
/* Piilota asiakastietojen Muita toimintoja -valikosta Päivitä lapsi aikuiseksi */ 
a#updatechild.dropdown-item { display: none; }
```

#### Piilota Sähköposti-vaihtoehto Viestin lisäys-popupista

```
/* Piilota Sähköposti-vaihtoehto Viestin lisäys-popupista */
div#add_message_form #message_type option[value='E'] { display:none; }
```

#### Piilota Verkkokirjasto-vaihtoehto Viestin lisäys-popupista

```
/* Piilota Verkkokirjasto-vaihtoehto Viestin lisäys-popupista */
div#add_message_form #message_type option[value='B'] { display:none; }
```

#### Piilota Taattavien maksut -välilehti asiakkaan Tiedot-välilehdellä

```
/* Piilota Taattavien maksut -välilehti asiakkaan Tiedot-välilehdellä. */
#guarantees_finesandcharges-tab { display: none; }
```

#### Piilota taattavien maksut Tiedot-sivun Taattavat-osiosta

```
/* Piilota taattavien maksut Tiedot-sivun Taattavat-osiosta */
#pat_moremember li.guarantees-fines { display: none; }
```

#### Piilota Lajittelu 1 & 2 -laatikot Takaajan haku -modaalissa

```
/* Piilota Lajittelu 1 & 2 -laatikot Takaajan haku -modaalissa. */
body#pat_memberentrygen.modal-open form fieldset.brief ol li:nth-child(4),
body#pat_memberentrygen.modal-open form fieldset.brief ol li:nth-child(5) { display: none; }
```

#### Piilota Väärä osoite ja Kortti kadonnut -rivit asiakkaan Tiedot-sivulta oikealta Kirjastotiedot-laatikosta

```
/* Piilota Väärä osoite ja Kortti kadonnut -rivit asiakkaan Tiedot-sivulta oikealta Kirjastotiedot-laatikosta */
body#pat_moremember.pat li#patron-flags-gonenoaddress { display:none; }
body#pat_moremember.pat li#patron-flags-lostcard { display:none; }
```

#### Lihavoi 'Tili on lukittu' huomautus asiakkaan tiedoissa

Ilmoitukseen aiemmin liitetty lisäohje "Vaihda PIN-koodi" ei ole enää tarpeen. Katso Ei enää tarpeen -osio.

```
/* Lihavoi 'Tili on lukittu' huomautus asiakkaan tiedoissa */
li.blocker.account_locked { font-weight: 700; }
```

#### Piilota asiakkaan ikä tiedot-näytöllä

```
/* Piilota asiakkaan ikä tiedot-näytöllä */
body#pat_moremember.pat span.age_years { display: none; }
```

#### Piilota Bookings/Käyttövaraukset -välilehti lainauksessa/tiedot-sivulla

```
/* Piilota Bookings/Käyttövaraukset -välilehti lainauksessa/tiedot-sivulla */
a#bookings-tab { display: none; }
```

#### Piilota Tarkasta edelliset lainat -kohta asiakkaan muokkauksesta

BorrowerUnwantedFields-asetus ei piilota tätä, vaikka siellä on siihen vaihtoehto.

```
/* Piilota Tarkasta edelliset lainat -kohta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat label[for="checkprevcheckout"] { display:none; }
body#pat_memberentrygen.pat select#checkprevcheckout { display:none; }
```

#### Piilota asiakkaan tiedot -sivulta "Tarkasta edelliset lainat" -kohta

```
/* Piilota asiakkaan tiedot -sivulta "Tarkasta edelliset lainat" -kohta */ 
body#pat_moremember.pat li#patron-checkprev { display: none; } 
```

#### Piilota Muut määreet ja tunnukset -kohta asiakkaan muokkauksesta

```
/* Piilota Muut määreet ja tunnukset -kohta asiakkaan muokkauksesta. Tämä voi olla tarpeen, jos kaikki määreet on siirretty toiseen kohtaan lomaketta. Huomioi, että jotkin määreet saatetaan näyttää vain tietyillä asiakastyypeillä, jolloin piilotusta ei voi tehdä. */
body#pat_memberentrygen.pat fieldset#memberentry_patron_attributes.rows { display:none; }
```

#### Piilota Tekstiviesti numeroon -kenttä Asiakkaan viestiasetuksista asiakkaan muokkauksessa

Tekstiviesti-numero kopioidaan automaattisesti Matkapuhelin-kentästä ja Tekstiviesti numeroon -kenttä lisäksi epäaktivoidaan, jolloin käyttäjät eivät voi sitä muokata. Halutessaan kimppa voi piilottaa Tekstiviesti numeroon -kentän. Piilotettavissa myös BorrowerUnwantedField-asetuksessa kohdasta smsalertnumber.

```
/* Piilota Tekstiviesti numeroon -kenttä Asiakkaan viestiasetuksista asiakkaan muokkauksessa */
body#pat_memberentrygen.pat #memberentry_messaging_prefs p { display:none; }
```

#### Varaustunnisteen ja sotuavaimen kenttien korkeus yhdeksi riviksi

```
/* Varaustunnisteen ja sotuavaimen kenttien korkeus yhdeksi riviksi. Tarkista, että attribuuttien arvot vastaavat oman kimpan arvoja. */
#patron_attr_2 { height: 2em; }
#patron_attr_3 { height: 2em; }
```

#### Piilota Perheenjäsenten lainat -välilehti Lainaus- ja Tiedot-välilehdillä

```
/* Piilota Perheenjäsenten lainat -välilehti Lainaus- ja Tiedot-välilehdillä */
#relatives-issues-tab { display: none; }
```

#### Piilota Reklamaatiot-välilehti Lainaus- ja Tiedot-välilehdillä

Kun nidepakettiasetukset laittaa päälle, tulee Nextillä näkyviin turhaan kaikille asiakkaille reklamaatiot-välilehdehti. Liittyy [ks24-142](https://github.com/KohaSuomi/Koha-23x/issues/142).

```
/* Piilota Reklamaatiot-välilehti Lainaus- ja Tiedot-välilehdillä*/
a#return-claims-tab { display:none; }
```

#### Piilota Asiakaslistat-välilehti Lainaus- ja Tiedot-välilehdillä

```
/* Piilota Asiakaslistat-välilehti Lainaus- ja Tiedot-välilehdillä. */
a#pat_lists-tab { display:none; }
```

#### Piilota Palauta valitut niteet -nappula asiakkaan lainat -taulussa

Jos Palauta-sarake on piilossa, kannattaa myös Palauta valitut niteet -nappula piilottaa.

```
/* Piilota Palauta valitut niteet -nappula asiakkaan lainat -taulussa */
body#circ_circulation.circ button#CheckinChecked.btn.btn-default { display: none; }
body#pat_moremember.pat button#CheckinChecked.btn.btn-default { display: none; }
```

#### Levennä otsikkokenttiä asiakkaan muokkauksessa

Tämä on muuttunut versioon 25. Entinenkin toimii, mutta tähän on lisätty myös kenttien alla olevien vihjeiden siirto enemmän oikealle.

Tästä on myös versio, jossa kaikkialla Kohassa levennetään otsikkokenttiä. Jos se on käytössä, ei tätä tarvita.

```
/* Levennä otsikkokenttiä asiakkaan muokkauksessa */
body#pat_memberentrygen fieldset.rows label { width: 13rem; }
body#pat_memberentrygen div.hint { margin-left: 14rem; }
```

#### Asiakasmääre lihavoiduksi asiakkaan yhteenveto-osioon

Tällä saa lihavoitua asiakkaan tiedoissa vasemman reunan infolaatikossa / yhteenveto-osiossa ensimmäisen asiakasmääreen, joka ainakin henkilöasiakkailla (aikuiset ja lapset) todennäköisesti on kaikilla varaustunnus, eli perimmäisenä tarpeena oli lihavoida asiakkaan varaustunnus. Muilla asiakastyypeillä lihavoiduksi voi tulla jokin muukin asiakasmääre.

```
/* Asiakasmääre lihavoiduksi asiakkaan yhteenveto-osioon */
li.patronattribute:nth-child(1) { font-weight: bold; }
```

#### Piilota Asiakkaat->Tiedot-sivulla vaihtoehtoinen yhteys ja osoite-osiot

Jos vaihtoehtoisen yhteyden ja osoitteen piilottaa BorrowerUnwantedField-asetuksella, jää asiakkaan Tiedot-sivulle kuitenkin osioiden otsikot näkyviin. Tällä ne saa piiloon.

```
/* Piilota Asiakkaat->Tiedot-sivulla vaihtoehtoinen yhteys ja osoite-osiot */
#patron-alternative-contact, #patron-alternate-address { display:none; }
```


## Asiakkaat-sivu

### Asiakkaat-sivu, suositeltavat

#### Säädä Selaa sukunimen mukaan -kohdan kirjaimet isommaksi ja harvemmaksi

```
/* Säädä Selaa sukunimen mukaan -kohdan kirjaimet isommaksi ja harvemmaksi */
#pcard_members_search div.browse a,
body#pat_member.pat div.browse a {
  padding:0 0.35em;
  font-size:larger;
}
```

#### Säädä Selaa sukunimen mukaan -kohdan kirjaimien taustaväri toiseksi, kun hiiri viedään kirjaimen kohdalle

```
/* Säädä Selaa sukunimen mukaan -kohdan kirjaimien taustaväri toiseksi, kun hiiri viedään kirjaimen kohdalle */
#pcard_members_search .browse a:hover,
#pat_member .browse a:hover {
  background-color: #f3f4f4;
}
```

#### Piilota asiakashaun "Kaikki"-vaihtoehto

Muuttunut versioon 25.

```
/* Piilota asiakashaun "Kaikki"-vaihtoehto*/
[name="memberresultst_length"] option[value="-1"] { display: none; }
```

#### Piilota Asiakkaan pikalisäys -nappi

Rimpsu piilottaa Asiakkaan pikalisäys -painikkeen. Kyseisellä lomakkeella ei ole kaikkia tarvittavia kenttiä näkyvissä, joten se on ainakin osalle kimpoista turha.

```
/* Piilota Asiakkaan pikalisäys -nappi */
body#pat_member.pat div#quick-add-new-patron-button.btn-group { display: none; }
```

### Asiakkaat-sivu, vapaaehtoiset

#### Piilota asiakashausta Hakukenttä-valikosta Lajittelu-vaihtoehdot

```
/* Piilota asiakashausta Hakukenttä-valikosta Lajittelu-vaihtoehdot */
body#pat_member.pat select.searchfieldstype_filter option[value='sort1'] { display:none; }
body#pat_member.pat select.searchfieldstype_filter option[value='sort2'] { display:none; }

/* Piilota yläpalkin asiakashausta Hakukenttä-valikosta Lajittelu-vaihtoehdot */
div#header_search div#patron_search_panel div.form-extra-content select#searchfieldstype option[value='sort1'] { display:none; }
div#header_search div#patron_search_panel div.form-extra-content select#searchfieldstype option[value='sort2'] { display:none; }
```

#### Piilota asiakashausta osoite-hakuvaihtoehto

```
/* Piilota Asiakkaat-sivulla hausta osoite-hakuvaihtoehto */
body#pat_member.pat .searchfieldstype option[value='full_address'] { display:none; }
body#pat_member.pat .searchfieldstype_filter option[value='full_address'] { display:none; }
```

## Lainaus ja palautus -sivu

### Lainaus ja palautus, suositeltavat

#### Piilota Lainaus ja palautus -osion etusivulta Uusinta-nappi

Piilota Lainaus ja palautus -osion etusivulta Uusinta-nappi. Toiminto ei noudata laina- ja maksusääntöjä, eikä ota huomioon varauksia, joten sitä ei kannata käyttää.

Huomaa, että tästä on myös vapaaehtoisissa versio, joka piilottaa Uusinta-linkin vasemman reunan navigaatiopalkista, joka on käytössä osalla kimpoista.

```
/* Piilota uusinta-nappi lainaus- ja palautus -näkymässä */
body#circ_circulation-home a[href="/cgi-bin/koha/circ/renew.pl"] {
display: none;
}
```

#### Piilota Noudettavissa olevat varaukset -raportilta Varaukset, joiden noutoaika on umpeutunut -välilehti

Välilehdelle ei käytännössä tule mitään, koska meillä on käytössä ajastettu ajo, joka poistaa vanhentuneet varaukset öisin.

```
/* Piilota Noudettavissa olevat varaukset -raportilta Varaukset, joiden noutoaika on umpeutunut -välilehti */
body#circ_waitingreserves.circ a#holdsover-tab { display: none; }
```

#### Piilota Noudettavissa olevat varaukset -raportilta Varaukset, joista asiakas on tehnyt poistopyynnön

```
/* Piilota Noudettavissa olevat varaukset -raportilta Varaukset, joista asiakas on tehnyt poistopyynnön */
body#circ_waitingreserves.circ a#holdscancelled-tab { display: none; }
```

#### Piilota varaajan asiakastiedot varausvaroituksesta Kuljetukset ja siirrot -sivulla

```
/* Piilota varaajan asiakastiedot varausvaroituksesta Kuljetukset ja siirrot -sivulla */
#circ_branchtransfers div#transfer_confirm.modal div.modal-body ul { display: none; }
#circ_branchtransfers div#transfer_confirm.modal div.modal-body h5 { display: none; }
```

### Lainaus ja palautus, vapaaehtoiset

#### Piilota Myöhässä olevat -raportti Lainaus ja palautus -sivulta

Piilottaa Lainaus ja palautus -sivulta Myöhässä olevat -raportin. Huom! Raportti on tarpeellinen, mikäli käytössä on Kohan kaukolaina-moduuli. Toinen huom! Raportin ajaminen vaatii erillisen käyttäjäoikeuden, joten se ei näy kaikille, vaikka sitä ei piilotettaisi.

```
/* Piilota Myöhässä olevat -raportti Lainaus ja palautus -sivulta */
body#circ_circulation-home.circ a[href*="/cgi-bin/koha/circ/overdue.pl"] {
display: none;
}
```

#### Piilota Myöhässä ja maksuja -raportti Lainaus ja palautus -sivulta

```
/* Piilota Myöhässä ja maksuja -raportti Lainaus ja palautus -sivulta */
body#circ_circulation-home.circ a[href*="/cgi-bin/koha/circ/branchoverdues.pl"] {
display: none;
}
```

#### Piilota Myöhässä-osio Lainaus ja palautus -sivuvalikosta

Muuttunut versioon 25.

```
/* Piilota Myöhässä-osio Lainaus ja palautus -sivuvalikosta */
div.circ-nav-menu h5:nth-of-type(4),
div.circ-nav-menu a[href="/cgi-bin/koha/circ/overdue.pl"],
div.circ-nav-menu a[href="/cgi-bin/koha/circ/branchoverdues.pl"] { display: none; }
```
#### Piilota Varausjono-linkki Lainaus ja palautus -sivulta ja vasemman reunan valikosta

Muuttunut versioon 25.

```
/* Piilota Varausjono-linkki Lainaus ja palautus -sivulla */
a.circ-button[href="/cgi-bin/koha/circ/view_holdsqueue.pl"] { display: none;}

/* Piilota Varausjono-linkki Lainaus ja palautus -sivupalkista, jos valikko on käytössä */
div.circ-nav-menu a[href="/cgi-bin/koha/circ/view_holdsqueue.pl"] {display: none;}
```
#### Piilota Uusinta-linkki Lainaus ja palautus -sivun vasemman reunan valikosta

Muuttunut versioon 25.

```
/* Uusinta-linkin piilotus Lainaus ja palautus -osion vasemman reunan valikosta */
div.circ-nav-menu a[href*="/cgi-bin/koha/circ/renew.pl"] { display: none; }
```

#### Piilota 'Peruuta varaus' nappi varausvaroituksesta Kuljetukset ja siirrot -sivulla

```
/* Piilota 'Peruuta varaus' nappi varausvaroituksesta Kuljetukset ja siirrot -sivulla */
div#transfer_confirm.modal div.modal-footer div:has(input[value="cud-KillReserved"]) { display: none; }
div#transfer_confirm.modal div.modal-footer div:has(input[value="cud-KillWaiting"]) { display: none; }
```

#### Piilota Kerättävät käyttövaraukset-painike lainaus ja palautus-sivulta

```
/* Piilota Kerättävät käyttövaraukset-painike lainaus ja palautus-sivulta */
body#circ_circulation-home .circ-button.bookings-to-collect { display: none; }
```

## Lainaaminen

### Lainaaminen, suositeltavat

### Lainaaminen, vapaaehtoiset

#### Piilota Älä lainaa ja tulosta kuitti -nappula, jos yritetään lainata noudettava varaus toiselle asiakkaalle kuin varaajalle

```
/* Piilota Älä lainaa ja tulosta kuitti -nappula, jos yritetään lainata noudettava varaus toiselle asiakkaalle kuin varaajalle */
body#circ_circulation.circ button.print { display: none !important; }
```

## Palauttaminen

### Palauttaminen, suositeltavat

#### Piilota Palautukset-sivulla palautusasetukset

```
/* Piilota Palautukset-sivulla palautusasetukset */
body#circ_returns.circ i.fa-solid.fa-sliders { display: none; }
body#circ_returns.circ div#forgive-overdue-fines.circ-setting { display: none; }
body#circ_returns.circ div#book-drop-mode.circ-setting { display: none; }
body#circ_returns.circ div.forgive-manual-hold-fees.circ-setting { display: none; }
```

### Piilota asiakkaan tiedot varaus-popupeista

Jotta turhia asiakastietojen katseluita saadaan vähennettyä, piilotetaan palautuksessa asiakkaan yhteystiedot varausten popupeista. Rimpsuista on kaksi eri versiota ja niitä käytetään riippuen siitä, onko käytössä varausten automaattinen kiinni jääminen vai ei.

Tarpeellisuus: Pakollinen

Varausten automaattinen kiinnijääminen päällä. Viimeinen rivi piilottaa sähköpostiosoitteen piilottamisesta näkyville jääneen palleron.
```
/* Piilota varausruudusta asiakkaan yhteystiedot, kun käytössä automaattinen varauksen kiinni jääminen */ 
body#circ_returns.circ div.dialog.message.hold-auto-filled ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ li.patronaddress1 { display: none; } 
body#circ_returns.circ li.patroncity { display: none; } 
body#circ_returns.circ li:has(a#boremail) { display: none; }
```

Varausten automaattinen kiinnijääminen ei päällä.
```
/* Piilota varauksen popparista asiakkaan yhteystiedot, kun varausten automaattinen kiinni jääminen ei ole päällä. */
body#circ_returns.circ.modal-open ul li:nth-child(4) { display: none; } /* Varaus palautuskirjastossa, puhelinnumero piiloon */
body#circ_returns.circ.modal-open ul li:nth-child(5) { display: none; }  /* Kuljetettava muualle, sähköpostiosoite piiloon */
body#circ_returns.circ.modal-open li.patronaddress1 { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open li.patroncity { display: none; } /* Osoite piiloon */
body#circ_returns.circ.modal-open a#boremail { display: none; } /* Varaus palautuskirjastossa, sähköpostiosoite piiloon */
body#circ_returns.circ div.modal-content li.notification_method { display: inline-block !important; } /* Palautetaan näkyville Ilmoitus asiakkaalle, jos kaksi ensimmäistä piilotusta piilottavat sen puhelinnumeron ja/tai sähköpostin puuttumisen takia */
```
### Palauttaminen, vapaaehtoiset

#### Laskutettu-merkintä palautuksessa isommaksi

```
/* Säädä Laskutettu-merkintä palautuksessa huomautuksessa isommaksi */
p.problem.ret_nflupdate { font-weight: 500; font-size: 22px; }
```

## Maksut

### Maksut, suositellut

#### Piilota Luo credit-maksu -välilehti asiakkaan maksuista

```
/* Piilota Luo credit-maksu -välilehti asiakkaan maksuista */
li.manualcredit { display: none; }
body#pat_paycollect.pat a[href*="/cgi-bin/koha/members/mancredit.pl"] {
  display: none;
}
```

#### Piilota asiakkaan Maksut/Tapahtumat-välilehdeltä Luo hyvitys, alennus, peruuta veloitus ja mitätöi maksutapahtuma -painikkeet

```
/* Piilota alennus, peruuta veloitus, luo hyvitys ja mitätöi maksutapahtuma -napit asiakkaan tilitapahtumat sivulta */
body#pat_borraccount button.discount-action { display: none; }
body#pat_borraccount button.cancel-action { display: none; }
body#pat_borraccount button.refund-action { display: none; }
body#pat_borraccount button.void-action { display: none; }
```

### Maksut, vapaaehtoiset

#### Piilota oletusmaksuja asiakkaan lisää maksu -toiminnosta

Maksutyyppien näkyvyyttä voi muokata myös Ylläpidossa Maksutyypit-osiossa. Jos maksutyypiltä ottaa pois rastin Voidaan lisätä maksu käsin? -kohdasta, niin se katoaa Lisää maksu -välilehdeltä.

```
/* Piilota maksutyyppejä asiakkaan lisää maksu -toiminnosta */
body#pat_maninvoice.pat option[value='NEW_CARD'] { display:none; }
body#pat_maninvoice.pat option[value='LOST'] { display:none; }
```

#### Piilota asiakkaan Maksut/Tapahtumat-välilehdeltä Tulostus- ja Maksu-nappi

Piilota Maksut/Tapahtumat-välilehdeltä maksun tietojen tulostus-napit sekä Maksu-nappi. Liittyy tikettiin [#476](https://github.com/KohaSuomi/Koha/issues/476).

Muuttunut versioon 25.

```
/* Piilota asiakkaan Maksut/Tapahtumat-välilehdeltä Tulostus- ja Maksu-nappi */
body#pat_borraccount a.btn.btn-default.btn-xs.invoice-print-action { display: none; } /* Maksun tietojen tulostus-napin piilotus Tapahtumat-välilehdeltä */
body#pat_borraccount button.btn.btn-default.btn-xs.pay-action { display: none; } /* Maksa-napin piilotus Tapahtumat-välilehdeltä */
body#pat_borraccount button.btn.btn-xs.btn-default.dropdown-toggle { display: none; } /* Maksutapahtuman tai maksun poiston kuitin tulostuksen piilotus Tapahtumat-välilehdeltä */
```

#### Piilota Poista-välilehden linkki Maksu-sivulta kun maksetaan valittuja maksuja

```
/* Piilota Poista-välilehden linkki Maksu-sivulta kun maksetaan valittuja maksuja. */
body#pat_paycollect ul.nav-pills { display: none;}
```

## Tiedonhaku

### Tiedonhaku, suositellut

#### Rivien otsikot boldilla perustiedot-näytöllä

Muuttunut versioon 25. Aiemmasta versiosta alempi rimpsu ei enää ollut tarpeen.
```
/* Rivien otsikot boldilla perustiedot-näytöllä. selkeyttää näkymää. */
.results_summary .label { color: #333; font-weight: bold }
```

#### Boldaa hakutuloslistan ja Osakohteet-välilehden nimekkeet ja tekijä-otsikot

Muuttunut versioon 25.

Liittyy [tikettiin 1395](https://github.com/KohaSuomi/Koha/issues/1395)

```
/* Boldaa hakutuloslistan ja Osakohteet-välilehden nimekkeet ja tekijä-otsikot */
span.byAuthor { font-weight: bold }
a.nimeke { font-weight:bold; }
```
#### Piilota varauksen teko -sivulta asiakkaiden selaaminen sukunimen mukaan

```
/* Piilota varauksen teko -sivulta asiakkaiden selaaminen sukunimen mukaan */
body#circ_request.catalog div.browse { display: none; }
```


### Tiedonhaku, vapaaehtoiset

#### Piilota perustiedot-näytöltä kentät 336-338

```
/* Piilota perustiedot-näytöltä kentät 336-338 */
body#catalog_detail #content_type.results_summary { display: none; }
```

#### Piilota perustiedot-näytöltä Osakohteet ja Näytä osakohteet -kohta kuvailutietojen osiosta

```
/* Piilota perustiedot-näytöltä Osakohteet ja Näytä osakohteet -kohta kuvailutietojen osiosta. */
body#catalog_detail span.results_summary.analytics.analytic_monograph { display: none; }
body#catalog_detail span.results_summary.analytics.analytic_undefined { display: none; }
```

#### Piilota Toimenpide-huomautus 583-kenttä perustiedot-näytöltä

```
/* Piilota Toimenpide-huomautus 583-kenttä perustiedot-näytöltä */
span.results_summary.actionnote { display: none; }
```

#### Säädä kansikuvan kokoa tiedonhaussa

Alla on kaksi versiota, joilla voi säätää kansikuvien kokoa. Toisella säädetään hakutuloslistalla olevaa kuvaa ja toisella perustiedot-näytöllä olevaa kuvaa.

Hakutuloslistalle:
```
/* Säädä hakutuloslistan kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */ 
body#catalog_results.catalog img { max-width: 200px; }
```

Perustiedot-näytölle:
```
/* Säädä perustiedot-näytön kansikuva tietyn kokoiseksi. Muuta pikselikoko tarvittaessa toiseksi. */ 
body#catalog_detail.catalog div#custom-coverimg.cover-image { height: 380px; width: 300px; }
body#catalog_detail.catalog div#biblio-cover-slider.cover-slider.cover-slides { height: 380px; width: 300px; }
body#catalog_detail.catalog img#custom-img { height: 90%; max-width: 180% }
```

#### Piilota kansikuva-sarakkeen tekstit hakutuloksista ja perustiedot-näytöltä

Muuttunut versioon 25. Lisätty perustiedot-näytön "ulkoinen kansikuva" -tekstin piilotus.
```
/* Piilota kansikuva-sarakkeen tekstit hakutuloksista ja perustiedot-näytöltä */
body#catalog_results.catalog div.no-image {display: none;}
body#catalog_results.catalog td.bookcoverimg div.hint {display:none;}
body#catalog_detail.catalog div#custom-coverimg.cover-image div.hint { display: none; }
```

#### Tarkan haun Lisärajauslaatikon piilotus

```
/* Tarkan haun Lisärajauslaatikon piilotus. Jos tämän laittaa päälle, menettää valikoihin lisätyt hakuehdot */
#catalog_advsearch #subtype { display:none; }
```

#### Piilota Niteet-sivulta Piilota sija jonossa -kohta tai Ennakkovarattavissa-rivi

Tämä piilottaa Niteet-sivulta koko Piilota Sija jonossa -kohdan eli piiloon menee Jätä pois paikallistan varausten jonosta ja Ennakkovarattavissa -kohdat. Alla vaihtoehto.

```
/* Piilota Sija jonossa -kohta Niteet-sivulla */
body#catalog_moredetail div.page-section:not(:first-child) div.listgroup:nth-child(3) { display: none; }
```

#### Piilota Käyttövarattavissa -kohta Niteet-sivulla

Vaihtoehto ylempänä olevalle. Piilottaa vain Käyttövarattavissa

```
/* Piilota Käyttövarattavissa -kohta Niteet-sivulla */
body#catalog_moredetail div.page-section:not(:first-child) div.listgroup:nth-child(3) li:nth-child(2) { display: none; }
```

#### Muuta MARC21-kenttien otsikot näkymään isoilla kirjaimilla

Tällä rimpsulla voi muuttaa Tietueen MARC21-näkymässä ja tietueen muokkauksessa MARC21-kenttien otsikot näkymään isoilla kirjaimilla (ei siis varsinaisesti muuta, näyttää vain). Voi selkeyttää näkymää jonkin verran.

```
/* Isoiksi kirjaimiksi MARC21-kenttien otsikot */
body#catalog_MARCdetail.catalog div.tag_title, body#cat_addbiblio.cat a.expandfield  {
        text-transform: uppercase; }
```

#### Säädä Kokoelmat-taulukossa alasvetovalikoiden leveys kapeammaksi

Liittyy [tikettiin #139](https://github.com/KohaSuomi/Koha-24.05/issues/139.)

```
/* Säädä Kokoelmat-taulukossa alasvetovalikoiden leveys kapeammaksi. Valikot tulevat näkyville, kun klikkaa Näytä rajaukset -linkkiä */
body#catalog_detail.catalog select.dt-select-filter { max-width: 200px; }
```

#### Säädä Nidetyyppi-sarakkeen maksimileveys lisäksi kapeammaksi kuin muilla sarakkeilla "Säädä Kokoelmat-taulukossa alasvetovalikoiden leveys kapeammaksi

Liittyy [tikettiin #139](https://github.com/KohaSuomi/Koha-24.05/issues/139) ja voi laittaa yllä olevan alasvetovalikoiden säädön lisäksi, jos haluaa säätää Kokoelmat-taulukon nidetyyppi-saraketta kapeammaksi kuin muita sarakkeita.

Tämä ei todennäköisesti ole tarpeellinen enää versiossa 25, mutta testasin vain kahdessa kimpassa. Riippunee vähän nidetyyppien kuvauksien pituudesta, onko tämä tarpeen. Kannattaa siis testata omassa kimpassa ennen kuin lisää rimpsun.

```
/* Säädä Nidetyyppi-sarakkeen maksimileveys lisäksi kapeammaksi kuin muilla sarakkeilla "Säädä Kokoelmat-taulukossa alasvetovalikoiden leveys kapeammaksi" -rimpsussa. */
body#catalog_detail.catalog th#holdings_itype { max-width: 150px; }
body#catalog_detail.catalog th#holdings_itype select.dt-select-filter { max-width: 150px; }
```

#### Säädä Kokoelmat-taulukossa Tila-sarakkeelle miminileveys

Liittyy [tikettiin #139](https://github.com/KohaSuomi/Koha-24.05/issues/139).

```
/* Säädä Kokoelmat-taulukossa Tila-sarakkeelle miminileveys, jotta taulukko ei veny kovin pitkäksi. */
body#catalog_detail.catalog td.status { min-width: 250px;}
```

#### Lisää nidehakuun huomautus <>-operaattoreiden katkaisusta

Muuttunut versioon 25. Lisätty kieliversiot ruotsi ja englanti suomen lisäksi.

```
/* Lisää nidehakuun huomautus <>-operaattoreiden katkaisusta Viivakoodi-valikon alle. */ 
html[lang='fi-FI'] >
body#catalog_itemsearch.catalog p.hint:nth-child(2):after { content: " \00a0 Vuosilukuja ei voi katkaista, jos käyttää <>-operaattoreita"; color:red; }

html[lang='sv-SE'] >
body#catalog_itemsearch.catalog p.hint:nth-child(2):after { content: " \00a0 Årtal kan inte avkortas om du använder <>-operatorer."; color:red; }

html[lang='en'] >
body#catalog_itemsearch.catalog p.hint:nth-child(2):after { content: " \00a0 Years cannot be truncated if you use <> operators"; color:red; }
```

#### Kotikirjasto- ja/tai sijaintikirjasto -fasettien piilotus

Näillä pystyy piilottamaan halutessaan hakutulos-sivulla faseteista kotikirjaston ja/tai sijaintikirjaston fasetin. Niitä ei pysty enää poistamaan näkyvistä Elasticsearchin asetuksissa.

```
/* Kirjasto-fasetin piilotus */
body#catalog_results.catalog li#homebranch_id { display: none; } /* Kotikirjasto-fasetin piilotus */
body#catalog_results.catalog li#holdingbranch_id { display: none; } /* Sijaintikirjasto-fasetin piilotus */
```

#### Piilota auktoriteetti-suurennuslasit perustiedot-näytöltä

Tällä saa piiloon perustiedot-näytöltä esim. asiasanojen perästä suurennuslasin, joka tekee haun kyseisen auktoriteettitunnuksen mukaisesti. Meillä ei kuitenkaan ole auktoriteetit kunnossa, joten haku ei toimi.

```
/* Piilota auktoriteetti-suurennuslasit perustiedot-näytöltä */
body#catalog_detail .authlink { display: none; }
```

#### Piilota Useita ulkoasuja -rivi perustiedot-näytöltä

Tässä rivillä näkyy tiedot hassusti, joten rivin voi halutessaan piilottaa.

<img width="499" height="87" alt="kuva" src="https://github.com/user-attachments/assets/2baa8212-cc5c-48ca-87fe-e0bdf084f755" />

```
/* Piilota Useita ulkoasuja -rivi perustiedot-näytöltä */ 
body#catalog_detail.catalog span.results_summary.add_physical_form { display: none; } 
```

#### Piilota Perustiedot-näytöltä Kokoelmat-taulukosta Tila-valikosta vaihtoehtoja

Tällä saa piilotettua Perustiedot-näytöltä Kokoelmat-taulukosta Tila-valikosta vaihtoehtoja.

```
/* Piilotetaan tarpeettomia vaihtoehtoja Tila-valikosta Perustiedot-näytöltä Kokoelmat-taulukosta */
body#catalog_detail.catalog [class="dt-select-filter"] :is([value='^local_use$'], [value='^withdrawn$'], [value='^recalled$'], [value='^restricted$'],  [value='^in_bundle$']) { display:none; }
```

#### Muuta Kokoelmat-taulukko Perustiedot-näytöllä koko näytön levyiseksi

Liittyy tikettiin [Koha-25 #231](https://github.com/KohaSuomi/Koha-25x/issues/231)

```
/* Perustiedot - näytön kokoelmat-taulukon sijoittelu vasempaan reunaan */
@media only screen and (min-width: 1000px) {
  body#catalog_detail div#catalogue_detail_biblio {
  	min-height: 28rem;
  }
  body#catalog_detail div#bibliodetails {
	position: absolute;
	left: 1rem;
    width: 100%;
    padding-right: 2rem;
    padding-bottom: 4rem;
  }
}
```

## Varaukset

### Varaukset, suositeltavat

### Varaukset, vapaaehtoiset

#### Varauksen keskeytyksen korostus punaiseksi

Kun varaus on keskeytetty, muuttuu tällä säädöllä teksti keskeytetty-teksti punaiseksi ja keskeytys on helpompi havaita.

```
/* Varausten keskeytyksen korostus punaikseksi tietueen varaukset-sivulla */ 
#circ_request.catalog button[data-suspended="true"] + label { color:red; font-weight:bold !important;}
```

#### Lisää varauksenteko-sivulle huomautus valita noutokirjasto niteen kohdalta, jos tehdään nidevaraus

Muuttunut versioon 25. Tämä lisää Varaa tietty nide -osioon huomautuksen punaisella valita noutokirjasto valitun niteen kohdalta. Tämä ei ole kovin välttämätön nykyään, koska noutokirjastoa ei enää valita sivun yläosasta, vaan aina siitä osiosta, minkä tyyppistä varausta ollaan tekemässä.

```
/* Lisää varauksenteko-sivulle huomautus valita noutokirjasto niteen kohdalta, jos tehdään nidevaraus. */
body#circ_request.catalog div#requestspecific_wrapper:before {
content: " Valitse noutokirjasto niteen kohdalta, jos teet nidevarauksen.";
color:red;
}

```
## Muita

### Muita, suositeltavat

#### Muuta kaikissa taulukoissa rivin taustaväri, kun hiiri viedään rivin kohdalle

```
/* Muuta kaikissa taulukoissa rivin taustaväri, kun hiiri viedään rivin kohdalle. */
tr:hover td { background-color:#f8fcf6 !important; }
```

#### Piilota Uusi/Renew-vaihtoehto hakupalkista

```
/* Piilota Uusi/Renew-vaihtoehto hakupalkista */
a#renew_search-tab { display: none; }
```

### Muita, vapaaehtoiset

#### OpenDocument-vaihtoehdon piilotus raporteista Lataa-valikosta
Piilotettavissa myös järjestelmäasetuksella ReportsExportFormatODS.

```
/* OpenDocumentin piilotus raporteista */
body#rep_guided_reports_start.rep button#format + ul li:nth-child(3){display: none;}
```

#### Musta yläpalkki leveämmäksi

Tällä saa säädettyä mustan yläpalkin (navigaatiopalkin) leveämmäksi, mutta huomioi, että se vaikuttaa myös alareunan palkin leveyteen samalla. Voi olla tarpeen, jos esim. logoa ei muuten saa mahtumaan järkevästi palkkiin.

```
/* Musta yläpalkki leveämmäksi - tarvittaessa vain */
.navbar {
  height: 45px;
}
```

#### Piilota niteiden eräajosta 'Muut määreet - Jätä pois paikallisten varausten jonosta' ja 'Palauta niteet'

```
/* Piilota niteiden eräajosta 'Muut määreet - Jätä pois paikallisten varausten jonosta' ja 'Valinnat - Palauta niteet' */
body#tools_batchMod-edit fieldset:has(select#exclude_from_local_holds_priority),
body#tools_batchMod-edit fieldset:has(select#mark_items_returned) { display: none; }
```
#### Levennä otsikkokenttiä

Muuttunut versioon 25.

Monesti otsikkokentille on määritetty liian vähän tilaa, jolloin pitkät suomalaiset sanat joko piilottuvat tekstikentän alle tai katkeavat oudosti. Tällä rimpsulla saa säädettyä otsikkokentille lisää tilaa leveyssuunnassa. Oletusarvo on 10rem, tässä se on säädetty 15rem. Voit myös valita jonkin muun sopivan arvon.

Huom! Tästä rimpsusta on olemassa tässä kirjastossa myös versio, jolla säädetään otsikkokenttien leveyttä vain asiakkaan muokkaussivulla.

Tämä sisältää myös kenttien "vihjeiden" siirron, mutta osalla sivuja siirtyy myös sellaisia vihjeitä, joiden ei ole tarpeen siirtyä. Niille on tehty palautus alkuperäiseen paikkaan. Toinen vaihtoehto on jättää div.hint-määritykset kokonaan pois, jolloin osassa sivuja vihjeet näkyvät eri tasolla kuin lomakkeen kenttä.

```
/* Levennä otsikkokenttiä */
fieldset.rows label { width: 15rem; } /* Leventää otsikolle varattua aluetta */
div.row div.hint { margin-left: 16rem; } /* Siirtää kenttien lisätieto-vinkit samaan kohtaan kuin mihin ylempänä kentät on siirretty. Huomaa, että isompi luku on tarpeen */
body#catalog_advsearch.catalog div.row div.hint { margin-left: initial; } /* Palauttaa Tarkassa haussa Katso myös -vinkin vasempaan reunaan */
body#admin_admin-home.admin div.hint { margin-left: initial; } /* Palauttaa Ylläpito-sivulla Määrittele nämä asetukset -vihjeen alkuperäiseen paikkaan */
body#circ_request.catalog div.hint { margin-left: initial; } /* Palauttaa varauksen teossa Syötä kirjastokortin numero -vihjeen alkuperäiseen paikkaan */

```

#### Piilota Esikatsele SQL -vaihtoehto valikosta Tallennetuissa raporteissa

Piilotetaan tallennetuista raporteista raportin kohdalla olevasta valikosta Esikatsele SQL -vaihtoehto, koska modaalissa olevat napit eivät kaikki noudata käyttäjäoikeuksia. Liittyy [tikettiin 1346](https://github.com/KohaSuomi/Koha/issues/1346).

```
/* Piilota Esikatsele SQL -vaihtoehto valikosta Tallennetuissa raporteissa */
body#rep_guided_reports_start.rep a.preview_sql { display: none; }
```

## Ei enää tarvita

### Asiakastiedot

#### Piilota Alternative contact / Vaihtoehtoinen yhteys -osio ja Alternate address/ Vaihtoehtoinen osoite -osio

Näitä ei tarvita, kunhan merkitsee BorrowerUnwantedField-järjestelmäasetukseen Vaihtoehtoinen yhteys ja Vaihtoehtoinen osoite -alkuiset tiedot piilotetuksi.

/* Piilota Tiedot-sivulla Alternative contact / Vaihtoehtoinen yhteys -osio */ 
#patron-alternative-contact,
#patron-alternative-contact + div { display:none; }

/* Piilota asiakkaan tiedot -sivulta Alternate address/ Vaihtoehtoinen osoite -osio */
#patron-alternate-address,
#patron-alternate-address + div { display:none; }

#### Piilota kirjautumistunnusosio asiakaslomakkeelta

Salasana vanhenee -kenttä menee piiloon superlibrarian-oikeuksia vähäisemmillä käyttäjäoikeuksilla, kun se on määritetty BorrowerUnwantedFields-asetuksella piiloon. Tätä css-piilotusta ei enää tarvita, koska kentän näkyminen superlibrarian-oikeuksilla oleville ei haittaa.

/* Piilota kirjautumistunnusosio asiakaslomakkeelta */ /* Toimii 16.5.2022 MLI */ /* BorrowerUnwantedFields-asetuksella saa userid:n ja passwordin piiloon, mutta ei Salasana vanhenee -kenttää. */
body#pat_memberentrygen.pat #memberentry_userid.rows { display:none; }

#### Lisää Tili on lukittu -tekstin perään ohjeistusta

Näitä ei enää tarvita, koska versioon 25.05 on lisätty Huomio-laatikkoon tieto lukituksen syystä ja ohje, mitä pitää tehdä. Esim. "Lukittu: Tili on lukittu (johtuen x epäonnistuneesta kirjautumisyrityksestä) Vaihda salasana"

/* Lisää käyttäjille ohjeeksi Asiakkaan infoboksiin Tili on lukittu ja Tili on lukittu hallinnollisesti-tekstin perään ": Vaihda PIN-koodi" */
html[lang='fi-FI'] >
body li.blocker.account_locked:after, html[lang="fi-FI"] >
body li.blocker.account_admin_locked:after {
  content: ": Vaihda PIN-koodi";
  color:#990000;
  }

/* Lisää käyttäjille ohjeeksi Asiakkaan infoboksiin Ditt konto är låst -tekstin perään ": Ändra PIN-koden" */
html[lang='sv-SE'] >
body li.blocker.account_locked:after, html[lang="fi-FI"] >
body li.blocker.account_admin_locked:after {
  content: ": Ändra PIN-koden";
  color:#990000;
  }

/* Lisää käyttäjille ohjeeksi Asiakkaan infoboksiin Account has been locked -tekstin perään ": Change PIN code" */
html[lang='en'] >
body li.blocker.account_locked:after, html[lang="fi-FI"] >
body li.blocker.account_admin_locked:after {
  content: ": Change PIN code";
  color:#990000;
  }


#### Piilota Ensisijainen yhteydenottotapa -valinta asiakkaan muokkauksesta

Tätä ei enää tarvita, koska kentän saa piiloon BorrowerUnwantedField-järjestelmäasetuksella merkitsemällä primary_contact_method-vaihtoehdon piilotettavaksi.

/* Piilota Ensisijainen yhteydenottotapa -valinta asiakkaan muokkauksesta */
body#pat_memberentrygen.pat select#primary_contact_method.noEnterSubmit { display: none; }
body#pat_memberentrygen.pat label[for="primary_contact_method"] { display: none; }

### Tiedonhaku

#### Piilota inventaarionumero-sarake nidehaun tuloksissa

Sarakkeen saa piiloon taulun asetuksista.

/* Piilota inventaarionumero-sarake nidehaun tuloksissa */
body#catalog_itemsearch.catalog td:nth-child(14) { display: none; }
body#catalog_itemsearch.catalog th#item_inventoryno { display: none; }

### Varaukset

#### Säädä, kuinka leveä näytön pitää olla, jotta taulukoista piilotetaan sivulta toiselle siirtyminen

Numerot eivät mene enää piiloon, vaikka näyttö olisi kapea.

/* Säädetään sitä, kuinka leveä näytön pitää olla, että taulukoista piilotetaan siirtyminen sivulta toiselle sivunumeroiden perusteella esim. varaustenteko-sivulla. Eli piilotetaan numerolinkit. */
@media only screen and (min-width: 1000px) {
    .dataTables_wrapper
        .dataTables_paginate
            span
                .paginate_button,
    .dataTables_wrapper
        .dataTables_paginate
            span
                .ellipsis {
                    display: inline-block;
                }
}

#### Piilota monivarauksen teossa ensimmäinen sarake eli valintatäpät

Täpän poistaminen teoksen edestä monivarausta tehdessä vaikuttaa nyt niin, että varausta ei tehdä, joten tämä ei ole enää tarpeen.

Monivarauksen teossa valintaruudut eivät vaikuta siihen, tehdäänkö varaus teokseen vai ei, joten ne päätettiin piilottaa. Liittyy https://github.com/KohaSuomi/Koha/issues/780.

Tarpeellisuus: Suositeltava
Versio: 24.05

/* Piilota valintaruudut (1. sarake) monivarauksessa (request.pl) */
#requesttitles th:first-child,
#requesttitles td:first-child { display: none; }

#### Piilota varauksenteko-sivulta viimeinen Tulosta kuitti -sarake

Ei enää tarpeen, koska sarakkeen saa piilotettua taulujen asetuksista.

Tarpeellisuus: Vapaaehtoinen
Versio: 24.05

/* Piilota varauksenteko-sivulta Tulosta kuljetuskuitti -sarake taulukosta */
body#circ_request.catalog table#holds-queue.holds_table.dataTable.no-footer th:nth-child(13) { display: none; }
body#circ_request.catalog table#holds-queue.holds_table.dataTable.no-footer td:nth-child(13) { display: none; }

#### Piilota Näytä aina varaukset -täppä varauksen teko -sivulla

Ei enää tarvita, täpän toiminta testattu toimivaksi [tiketissä #588](https://github.com/KohaSuomi/Koha/issues/588).

/* Piilota "Näytä aina varaukset" -täppä varauksenteko-sivulla, koska se ei toimi Koha-Suomi-muutosten vuoksi. */
body#circ_request.catalog label[for="always_show_holds"] { display:none; }
body#circ_request.catalog input#always_show_holds { display:none; }
body#circ_request.catalog a#show_holds_now.btn.btn-default { display:none; }

### Raportit

#### Väliaikainen rimpsu raportin poistoon raportin hakutuloksesta

Ei enää tarpeen, koska raporttien poisto toimii oikein ja Poista-nappi asettuu oikein valikkoon.

/* Väliaikainen rimpsu raportin poistoon raportin hakutuloksesta */
.dropdown-menu > li > form > a {
display: block;
}

#### Säädä tallennetuissa raporteissa Muokkaa-valikon asettelu nätimmäksi

Sama rimpsu kuin yllä. Ei enää tarvita.

/* Säädä tallennetuissa raporteissa Muokkaa-valikon asettelu nätimmäksi */
.dropdown-menu > li > form > a {
display: block;
}


## Testattava vielä

Taulukko menee oudon näköiseksi.
/* Piilota Nidetyyppi-sarake korissa */
#cart_basket th:nth-child(3),
#cart_basket td:nth-child(3) { display: none; }
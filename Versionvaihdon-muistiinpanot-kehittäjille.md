# Versionvaihdon aloitus

* Luodaan tiketti sähköpostien lähetyksen tsekkaukselle (tarkistettava, että dkim:t, dmarc:it OK)

# Cronit

* pysäytetään viestiliikenne su-iltana
* ajetaan ODUE:t, PREDUEDGST ja DUEDGST viestijonoon valmiiksi maanantaina -> lähetys sitten kun viestiliikenne taas käynnistetään
* [Kimppojen asiakasviestien käynnistäminen-tiketit ](https://github.com/KohaSuomi/Koha-25x/issues?q=is%3Aissue+is%3Aopen+asiakasviestinn%C3%A4n)
* ajetaan maksut
* muistetaan tarkistaa että pluginien ym. cronjobit on linkitettu oikein cronjobs-hakemistoon

# Tehdään seuraavat muutokset ennen versionvaihtoa:

* Redusoidaan nextit tuotannosta (näin jatkossa, tällä kertaa nextit luotiin testien pohjalta)

# Tehdään seuraavat muutokset versionvaihdon yhteydessä:

* Osa hankinta-moduulin toiminnallisuudesta on siirtynyt käyttämään Vue:ta. Tämän vuoksi toimittajat-sivun näkymään saaminen vaatii muutoksia Apachen asetuksiin. Tiedostoon koha-httpd.conf on lisättävä seuraavat rivit:

`RewriteCond %{QUERY_STRING} booksellerid=(.*)`

`RewriteRule ^/cgi-bin/koha/acqui/supplier.pl$ /cgi-bin/koha/acquisition/vendors/%1? [R]`

`RewriteRule ^/cgi-bin/koha/acquisition/vendors(.*)?$ /cgi-bin/koha/acqui/vendors.pl [PT]`

   * Aja tämän jälkeen Apachen restart ja korefresh.

* Nexteiltä pudotettavat branchit:
  * ksdev/ks-0301-K25-Bug-34304-days-in-advance-hold-reminder EI SAA PÄÄTYÄ TUOTANTOIHIN. Lisää viestitäppämuutoksen kantoihin atomicupdatella ja muutos näkyy samoin tein Finnassa. Finnan pää on fiksattava kaikissa kimpoissa uuden version testi-Finnojen kanssa ja kimppojen kanssa on sovittava aikataulusta, milloinka uusi varausten noutomuistutus on valmis otettavaksi käyttöön uusissa tuotannoissa. Tiketti: https://github.com/KohaSuomi/Koha/issues/2178
  * ksdev/ks-0275-bug-35700-Holds-reminder-cronjob-fix-triggered-switch Korjaus todettu toimimattomaksi, noutomuistutuksien lähteminen korjattu edellisen kohdan tiketissä. _Tiputettu 13.3.2026._

**Tehdään seuraavat ajot tietokantojen päivityksen yhteydessä:**
* Vaski, OUTI ja Lastu: [Sarakeen othernames arvojen kopioiminen uuteen preferred_name-sarakkeeseen](https://github.com/KohaSuomi/Koha-25x/issues/128)
* ~[Uuden delete_bibliographic_records-oikeuden asettaminen käyttäjille](https://github.com/KohaSuomi/Koha-25x/issues/195) **HOX!** Ei vielä tiedossa pitääkö tehdä erillinen ajo!~ ****Tehdään kaikille updatedatabase-skriptissä.****

# Tehdään seuraavat muutokset versionvaihdon jälkeen:

* otetaan käytöstä pois liitännäinen koha-plugin-intranetjs-hide-patron-protected
  * (tarvittaessa) liitännäisen repo on poistettava
  * tietokannoista on tyhjennettävä liitännäisen asetukset tauluista plugin_data ja plugin_methods
* Tarkistetaan, että EmailFieldPrimary-asetuksessa OFF-arvot on tyhjennetty (tässä ollut ongelmia nextien päivityksessä).
* Poistetaan Laskutustyökalu-liitännäisestä takaajan lainauskieltoon liittyvät asetukset, rimpsut [tiketissä](https://github.com/KohaSuomi/Koha/issues/2118).

# Työjärjestys

* Työjärjestys on kirjattu ylös [tänne](https://github.com/KohaSuomi/koha-suomi-utility/blob/master/docs/principio.md#versiop%C3%A4ivitykset).

# Nexteiltä kopioitavat tiedot

* next-kannoista kopioidaan tuotantoon:
  * järjestelmäasetukset
  * intranetJS-liitännäisten asetukset/määritykset
  * laina- ja maksusäännöt, liittyy [tikettiin #166](https://github.com/KohaSuomi/Koha-25x/issues/166)
  * ~record display modification -työlalulla eli Tietuenäyttöjen mukautukset -työkalulla lisätyt säännöt~
      * ~additional_contents ja additional_contents_localizations -taulut, joista mukaan otetaan category = record_display~
      * ~additional_contents.id = additional_contents_localizations.additional_content_id~ _Ei tuotu teknisten vaikeuksien vuoksi_

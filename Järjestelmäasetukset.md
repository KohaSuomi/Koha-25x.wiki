## Uudet järjestelmäasetukset

### AllowItemsOnLoanCheckoutSIP
  * Do allow / Don't allow checkouts of items already checked out to someone else via SIP checkout messages. If allowed do not generate ISSUED_TO_ANOTHER warning. This allows self checkouts for those items. 
  * Salli / Älä salli toiselle lainattujen niteiden lainaaminen asiakkaalle automaatin kautta. Jos sallittu, älä generoi LAINATTU TOISELLE-varoitusta. Tämä sallii niiden niteiden lainaamisen automaatilla. 
  * Tämä on tuotu jo aiemmin meille nykyiseen versioon. Sallii lainassa olevan niteen lainaamisen toiselle asiakkaalle automaatin kautta.

### AlwaysLoadCheckoutsTable
  * Don't / Do always load the checkouts table immediately on opening the patron account in the staff interface. 
  * Näytä / Älä näytä lainat automaattisesti, kun avataan asiakkaan tiedot virkailijaliittymässä.

Tällä voi valita oletustoimintatavan lainojen näyttämiselle asiakkaan tiedoissa / lainaus -sivulla. 

**Suositus**: Älä näytä. Perinteisesti lainat on piilotettu, jolloin sivu avautuu nopeammin ja lainaus tapahtuu nopeammin, kun asiakkaan lainoja ei avata heti sivulle tullessa. Vähennetään myös turhien lainatietojen katseluja. Jos tähän laittaa Näytä, kannattaa  LoadCheckoutsTableDelay -järjestelmäasetukseen käydä lisäämässä viive, kuinka nopeasti lainat avataan. Tämä nopeuttaa mm. lainaamista, kun lainoja ei pyritä lataamaan aina heti, kun on luettu uusi nide lainaan.

### AuthorityXSLTDetailsDisplay
* Display authority details in the staff interface using XSLT stylesheet at:
    Options:
    Put a path to define a XSLT file
    Put an URL for an external specific stylesheet.
    {langcode} will be replaced with current interface language and {authtypecode} will be replaced by the authority type code. 
* Näytä auktoriteettitiedot virkailijaliittymässä käyttäen XSLT-tyylitiedostoa osoitteesta: 
  * Vaihtoehdot:
    * Lisää XSLT-tiedoston hakemistopolku
    * Lisää ulkoisen tyylitiedoston URL.
  * {langcode} korvautuu käytössä olevalla kielellä ja {authtypecode} korvautuu auktoriteettityypin koodilla. 

**Suositus:** Jätä tyhjäksi

### ForcePasswordResetWhenSetByStaff
* Don't force / Do force a staff created patron account to reset its password after its first OPAC login. 
* Pakota / Älä pakota virkailijan lisäämät asiakkaat vaihtamaan salasanansa, kun he kirjautuvat ensimmäisen kerran verkkokirjastoon. 

Tällä voi pakottaa virkailijan lisäämät asiakkaat vaihtamaan salasanansa, kun he kirjautuvat ensimmäisen kerran verkkokirjastoon. Tämä toimii vain Kohan oman verkkokirjaston kanssa, testattu siili-finna-nextillä, eikä ensimmäisellä kirjautumiskerralla tullut mitään kehotetta vaihtaa salasana.

**Suositus**: Älä pakota

### HoldsQueueParallelLoopsCount
  * When building the holds queue, calculate hold matches using _x_ parallel loop(s). The more loops used, the faster it will calculate and the more computing resources it will use. 
  * Kun luodaan varausjonoa, laske varausten tärppäytykset käyttäen rinnakkaista silmukkaa. Mitä enemmän silmukoita käytetään, sitä nopeammin lasketaan ja sitä enemmän käytetään laskentaresursseja. 

Meillä ei käytetä Varausjono-toimintoa.

**Suositus**: 1

### IncludeSeeAlsoFromInSearches
  * Don't include / Do include _see also_ from headings in bibliographic searches. Please note: you will need to reindex your bibliographic database when changing this preference. 
  * Älä sisällytä / Sisällytä katso myös (ei suositeltava muoto) otsikot nimekehaussa. Huomaa: tietokanta pitää uudelleenindeksoida, kun tätä asetusta muutetaan. 

Kun tämä järjestelmäasetus on asetettu arvoon ”Sisällytä”, hakukoneen indeksoija lisää bibliografisiin tietueisiin katso myös -otsikot auktoriteettitietueista (kentät 5XX) indeksoinnin yhteydessä, jolloin termillä tehty haku palauttaa myös tietueet, joissa on siihen liittyvät termit.

Esimerkiksi arvoon ”Sisällytä” asetettuna: jos ”Internet-lukutaito” -auktoriteettitietueessasi on kentässä 550 ”Tietotaito” (laajempi otsikko), näet hakiessasi ”Tietotaito” myös otsikot, jotka käyttävät yksinomaan suppeampaa otsikkoa ”Internet-lukutaito”.

**Suositus**: Älä sisällytä, koska meidän auktoriteetit eivät ole tarpeeksi hyvässä kunnossa

### JobsNotificationMethod
  * Use STOMP / polling as the preferred job worker notification method. STOMP (default) requires RabbitMQ running. Polling will be used as a fallback if RabbitMQ is not accessible. 
  * Käytä STOMP / kyselyä taustatöiden ilmoitustapana. STOMP (oletus) vaatii toimiakseen RabbitMQ:n. Kyselyä käytetään varmistuksen, jos RabbitMQ ei ole käytettävissä. 

**Suositus**: Valitse **kyselyä/polling**, jolloin saadaan Kohan logeilta pois turhat RabbitMQ:n tekemät valitukset. Meillä ei ole käytössä RabbitMQ.


### MarcOrderingAutomation
  * Disable / Enable automatic order line creation from MARC records. 
  * Älä käytä / Käytä automaattista tilausten luontia MARC-tietueista.

Sallii tilausten lisäämisen, kun tuodaan kuvailutietueita tietokantaan.

**Suositus**: Älä käytä

### NoRefundOnLostFinesPaidAge
  * Don't refund lost fees if the fee was paid in full or if the balance of the fee was paid more than _x_ days ago. 
  * Älä palauta kadonneen aineiston maksua, jos maksu on maksettu kokonaan tai maksu on maksettu enemmän kuin x päivää sitten. 

Tämän järjestelmäasetuksen avulla voit määrittää ajanjakson, jonka ajan kadonneiden niteiden korvausmaksu hyvitetään sen jälkeen, kun se on maksettu kokonaan tai osittain. Tämä on hyödyllistä kirjastoille, jotka haluavat hyvittää äskettäin maksettuja maksuja, mutta eivät kauan sitten maksettuja maksuja.

**Suositus**: Jätä tyhjäksi

### OAI-PMH:HarvestEmailReport
  * After an OAI-PMH harvest, send a report email to the email address _osoite_
  * Lähetä OAI-PMH-haravoinnin jälkeen raportti osoitteeseen _osoite_

**Suositus**: Jätä tyhjäksi

### OPACItemLocation
  * Show library and callnumber / library, collection code and callnumber / only library / library, location and callnumber for items on the OPAC search results. 
  * Näytä kirjasto ja luokka / kirjasto, kokoelma ja luokka / vain kirjasto / kirjasto, hyllypaikka ja luokka verkkokirjastossa hakutuloksen niteille

Tämän asetuksen avulla voi valita, OPAC-hakutuloksissa XSLT-tyylitiedoston ollessa käytössä, näytetäänkö kirjaston ja luokan lisäksi kokoelma tai hyllypaikka.

**Suositus**: Ei merkitystä, minkä valitsee, koska meillä ei ole käytössä Kohan verkkokirjastoa.

### OPACLoginLabelTextContent
  * Use cardnumber / cardnumber or username / username as the label of the userid input field on the OPAC login form. 
  * Käytä kirjastokorttia / kirjastorttia tai käyttäjätunnusta / käyttäjätunnusta kirjautumistunnuksen otsikkona verkkokirjsaton kirjautumisessa

Tämän järjestelmäasetuksen avulla voit valita OPACissa kirjautumislomakkeen ensimmäisen kentän otsikon.

**Suositus**: Ei merkitystä, minkä valitsee, koska meillä ei ole käytössä Kohan verkkokirjasto. Ainoastaan, jos SCO on käytössä, tällä voi olla merkitystä, jolloin tähän kannattaa valita _kirjastokorttia_.

### OPACOverDrive
  * Don't enable / Enable OverDrive integration in the OPAC.
  * Älä salli / Salli OverDriven integraatio Kohan verkkokirjastossa.

Tällä saa Kohan verkkokirjastossa päälle OverDriven integraation.

**Suositus**: Älä salli, koska meillä ei ole Kohan verkkokirjastoa käytössä.

### OPACShowLibraries
  * Show / Don't show a link to a page in the OPAC showing information about each library. 
  * Näytä / Älä näytä linkki verkkokirjastoon kunkin kirjaston tietoihin.

Tällä asetuksella saa Kohan verkkokirjastoon näkyville Kirjastot-linkin yläreunan hakupalkin alle. Kirjastot-sivu luodaan käyttäen ylläpidossa kirjastoille määritettyjä tietoja.

**Suositus**: Älä näytä. Valinnalla ei ole merkitystä, koska meillä ei ole käytössä Kohan verkkokirjastoa.

### OPACVirtualCard ja OPACVirtualCardBarcode
  * Don't allow / Allow patrons to access the 'My virtual card' tab on their account page on the OPAC. If set to allow, show a CODE39 / CODE128 / ... barcode in the patron's virtual card. 
  * Älä salli / Salli asiakkaiden päästä virtuaalikirjastokorttiinsa verkkokirjaston Omat tiedot -sivulla. Jos sallittu, näytä CODE39 / CODE128 / ... -muotoinen viivakoodi asiakkaan virtuaalikortissa.

Tällä asetuksella voi sallia asiakkaiden päästä Kohan verkkokirjastossa virtuaalikorttiin omissa tiedoissa ja valitaan viivakoodille käytettävä viivakoodiformaatti.

**Suositus**: Älä salli. Tällä valinnalla ei ole merkitystä, koska meillä ei ole käytössä Kohan verkkokirjastoa.

### OpacMetaRobots
  * Control how search engines index the OPAC by adding a robots meta tag with nofollow / noindex options.
    * nofollow: This option tells search engines not to follow any links on the OPAC. If you don't specify this rule, search engines may use links on the page to discover those linked pages.
    * noindex: This option instructs search engines not to index the OPAC at all. This means the OPAC won't appear in search results. This might be useful for internal library catalogs that are not intended for public search.
    * both: Search engines won't follow any links on the OPAC and won't index the OPAC itself. 

  * Kontrolloi kuinka hakukoneet indeksoivat verkkokirjastoa lisäämällä hakumoottoreiden meta-elementtejä _Valitse..._ valinta.
    * nofollow: Tämä valinta estää hakukoneita seuraamasta linkkejä verkkokirjastossa. Jos et määrittele tätä sääntöä, hakukoneet voivat käyttää sivulla olevia linkkejä linkitettyjen sivujen löytämiseen.
    * noindex: Tällä asetuksella estetään hakukoneita indeksoimasta verkkokirjaston sisältöä. Tämä tarkoittaa, että verkkokirjasto ei näy hakutuloksissa. Tämä voi olla hyödyllistä kirjaston sisäiseen käyttöön tehdyllä tietokannalla, jota ei ole tarkoitettu asiakkaiden haettavaksi.
    * both: Hakukoneet eivät seuraa mitään linkkejä verkkokirjastossa eivätkä indeksoi verkkokirjaston sisältöä. 

**Suositus**: Jätä tyhjäksi. Tällä ei pitäisi olla merkitystä, koska meillä ei ole käytössä Kohan verkkokirjastoa.

###  ReportsExportFormatODS
  * Allow / Don't allow Open Document Spreadsheet (ODS) as download format in reports. 
  * Salli / Älä salli Open Document Spreadsheet (ODS) latausmuotona raporteissa.

Tällä asetuksella voi määrittää, näytetäänkö ODS latausmuotona tallennettujen raporttien tulosten Lataa-valikossa.

**Suositus:** Kimpan päätöksen mukaan


### ReportsExportLimit
  * Download a maximum of _x_ records when downloading from the reports module.
    NOTE: Only a positive value will enforce a limit. A specific limit in the report overrides this setting. 
  * Lataa korkeintaan riviä, kun ladataan raporteista.
    Huomioi: Vain positiivinen luku toimii raja-arvona. Raporttiin asetettu raja-arvo ohittaa tämän asetuksen. 

Tämä järjestelmäasetus asettaa enimmäismäärän rivimäärälle, jonka voidaan viedä raportin tuloksista "Lataa"-painiketta painettaessa. Esimerkiksi: jos ReportsExportLimit on asetettu arvoon 100 ja raportissa on 123 tulosta, vain ensimmäiset 100 näytettävää tulosta ladataan.

**Suositus**: Jätä tyhjäksi tai kimpan päätöksen mukaan

### RestrictPatronsWithFailedNotices
  * Don't apply / Apply a restriction to a patron when their email and SMS messages fail to send at the Koha level.
    NOTE: This system preference requires the misc/cronjobs/restrict_patrons_with_failed_notices.pl cronjob. Ask your system administrator to schedule it. 
  * Älä aseta / Aseta asiakkaalle rajoitus(ta), kun viestin lähetys sähköpostiin tai tekstiviestinä heille epäonnistuu Kohassa.
    Huomioi: Tämä järjestelmäasetus vaatii misc/cronjobs/restrict_patrons_with_failed_notices.pl -ajastetun ajon. Pyydä kehittäjiä ajastamaan se. Ajettaessa ajo lisää rajoituksen kaikille asiakkaille, joilla on epäonnistunut sähköpostin tai sms-viestin lähetys edellisen seitsemän päivän aikana. 

Kun tämä järjestelmäasetus on asetettu arvoon ”Käytä”, asiakkaan tilille lisätään automaattisesti rajoitus, kun sähköposti- tai tekstiviesti-ilmoituksen lähetys Kohassa epäonnistuu. Rajoituksen tarkoituksena on "pakottaa" asiakas päivittämään sähköpostiosoitteensa tai tekstiviestinumeronsa.

**Suositus**: Älä aseta. Kirjastolain mukaan lainauskieltoa ei voida asettaa yhteystietojen tarkistamistarpeen vuoksi.


### SMSSendMaxChar
  * Limit messages to _x_ characters (no limitation if empty).
  * Rajoita viestien koko _x_ merkkiin (ei rajoitusta, jos tyhjä). 

Tällä asetuksella voi määrittää tekstiviesteille enimmäispituuden. Jos viestin pituus on tähän merkittyä pidempi, viesti katkaistaan loppumaan määritettyyn merkkimäärään.

**Suositus**: Jätä tyhjäksi, jolloin viestejä ei katkaista.

### SearchCancelledAndInvalidISBNandISSN
  * Don't / Do search for cancelled or invalid forms of ISBN/ISSN when performing ISBN/ISSN search (when using Elasticsearch). 
  * Älä hae / Hae peruutettuja ja virheellisiä muotoja ISBN/ISSN:stä kun tehdään ISBN/ISSN-haku (käytettäessä Elasticsearchiä). 

Tämä järjestelmäasetus määrittää, palauttaako ISBN- tai ISSN-haku myös tietueet, joissa hakusana on MARC-kentässä 020$z (Peruutettu/virheellinen ISBN) tai 022$z (Peruutettu ISSN).

Peruutetut tai virheelliset ISBN- tai ISSN-numerot palautetaan tästä asetuksesta riippumatta keyword-haulla. Tämä järjestelmäasetus koskee vain hakua ISBN- tai ISSN-kenttien perusteella.

**Suositus**: Älä hae, koska meillä on erikseen indeksit isbn-all ja issn-all, joissa on mukana virheelliset ja peruutetut tunnukset.

### StaffInterfaceLanguages
  * Enable the following languages on the staff interface: 
  * Valitse virkailijaliittymässä käytettävissä olevat kielet: 

Tämä on sama asetus kuin aiemmin _languages_, asetuksen nimi on muuttunut.

**Suositus**: Kimpan päätöksen mukaan

### SuggestionsLog
  * Don't log / Log any changes to purchase suggestions (create, modify, delete). 
  * Älä kerää lokia / Kerää lokia mistä tahansa muutoksista hankintaehdotuksiin (luonti, muokkaus, poisto).

**Suositus**: Älä kerää, koska hankintaehdotus-moduulia ei juurikaan käytetä.

### z3950Status
  * Define custom rules to show specific items as not available in Z3950. Rules are defined with item database fields as keys and an array of values.
  * Määrittele sääntöjä, joilla tietyt niteet voidaan määrittää ei-saatavaksi Z39.50-hauissa. Säännöt määritellään nidetaulun kenttien ja niiden arvojen pareina.

Tällä asetuksella voi määrittää niteet ei-saatavaksi Z39.50-hauissa.

**Suositus**: Jätä tyhjäksi, koska meillä ei ole ulospäin auki olevaa Z39.50-palvelinta/palvelua


### AlwaysShowHoldingsTableFilters
  * Don't / Do always show filters by default on the holdings table in the record details page in the staff interface. 
  * Älä näytä / Näytä aina oletuksena virkailijaliittymässä perustiedot-näytön kokoelmat-taulun suodatuksia.

Asetuksella saa perustiedot-näytöllä näkymään kookelmat-taulukossa automaattisesti rajaukset.

<img width="1578" height="363" alt="kuva" src="https://github.com/user-attachments/assets/12423c34-4177-428c-a707-98f0db96b706" />

**Suositus**: Kimpan päätöksen mukaan, mutta jos rajaukset näytetään automaattisesti, vähentää se mahdollisesti hiiren klikkauksia, kun käyttäjien ei tarvitse erikseen ottaa rajauksia näkyville.

### AutoILLBackendPriority
  * Select which backends will be queried for availability and in what order of priority. The first available backend will be suggested to place the request with. If no backend is selected, automatic backend selection will not take place. 
  * Valitse, mistä taustajärjestelmistä haetaan saatavuustietoja ja missä järjestyksessä. Ensimmäistä taustajärjestelmää, jossa on saatavana olevia, ehdotetaan pyyntöpaikaksi. Jos taustajärjestelmää ei valita, automaattista taustajärjestelmän valintaa ei tehdä. 

**Suositus**: Tähän ei voi valita mitään, koska meillä ei ole kaukolainamoduulia varten ulkoisia taustajärjestelmiä (backendejä)

### AutomaticEmailReceipts
  * Don't send / Send email receipts to patrons for payments and writeoffs. 
  * Älä lähetä / Lähetä sähköpostilla asiakkaalle kuittia maksuista ja maksujen poistoista

Asetuksella valitaan, lähetetäänkö asiakkaille automaattisesti kuitti maksetuista maksuista ja maksujen poistoista.

**Suositus**: Kimpan päätöksen mukaan

### CardnumberLog
  * Log / Don't log changes to patron cardnumbers. 
  * Älä kerää lokia / Kerää lokia kirjastokortin numeroon tehtävistä muutoksista

Asetuksella saa lokitettua erikseen action_logs-tauluun kirjastokortin numeroon tehdyt muutokset. Muutokset tallentuvat myös osanana BorrowersLog-lokia. Tämä asetus on lisätty, jotta kirjastokorttien numeroihin tehdyt muutokset voidaan säilyttää tarvittaessa lokeilla pidempään kuin asiakastietoihin tehtävät muutokset.

**Suositus**: Älä kerää lokia, koska meillä lokit säilytetään toistaiseksi.

### ConsiderHeadingUse
  * Don't / Do consider the intended use of MARC21 authority records (008/14-16) during cataloging and linking. NOTE: If you enable this preference, 'No attempt to code' in 008/14-16 is excluded from search results too.
  * Älä ota huomioon / Ota huomioon MARC21 auktoriteettitietueiden (008/14-16) käyttöä kuvailtaessa ja linkitettäessä. Huomioi: Jos aktivoit tämän asetuksen, 'Ei koodattu' 008/14-16 -merkkipaikalla jätetään huomiotta myös hakutuloksissa. 

**Suositus**: Älä ota huomioon, koska meidän auktoriteettitietueet eivät ole tarpeeksi hyvässä kunnossa.

### ElasticsearchBoostFieldMatch
  * Disable / Enable adding a second 'match' field search to the ES query to boost relevancy. Keyword and title fields will be boosted with title-cover, other fields will boost directly. This will not boost CCL style searches, only standard or advanced searches. 
  * Älä salli / Salli toisen 'vastaavuus'-kentän lisääminen Elasticsearchin kyselyyn osuvuuden tehostamiseksi. Sanahaku ja nimeke -kentät tehostetaan title-cover-indeksillä, muut kentät tehostetaan suoraan. Tämä ei tehosta CCS-tyylisiä hakuja, vain perus- ja tarkkoja hakuja.
   
Jos hakutermi vastaa nimekettä, niin teos nostetaan relevanssissa ylös hakutuloksissa. Tämä ei vaadi uudelleenindeksointia, joten asetuksen toimintaa voi testailla helposti.

**Suositus**: Kimpan päätöksen mukaan

### HoldCancellationRequestSIP
  * Don't / Do set holds cancelled via SIP as cancellation requests.
  * Älä aseta / Aseta varauksen peruutuspyynnöiksi varaukset, joiden peruuttaminen on tullut SIPin kautta.

Asetuksella valitaan, asetetaanko SIPin kautta tulleet varausten peruuttamiset varauksen peruutuspyynnöksi vai perutetaanko se suoraan. Jos se asetetaan peruutuspyynnöksi, päätyy se Lainaus ja palautus -sivulla olevalle Noudettavissa olevat -varaukset raportin Peruutuspyynnöt-välilehdelle (todennäköisesti piilotettu css:llä meidän kimpoissa)

**Suositus**: Kimpan päätöksen mukaisesti


### ILLHistoryCheck
  *  Don't Check / Check if an ILL request has previously been placed by the same patron. Verification is done using one of the following identifier fields: DOI, Pubmed ID or ISBN. 
  * Älä tarkista / Tarkista onko asiakas tehnyt aiemmin kaukolainapyynnön samaan teokseen. Vertailu tehdään käyttäen seuraavia tunnuksia: DOI, Pubmed ID tai ISBN.

Tarkistus ei estä tekemästä uutta kaukolainapyyntöä.

**Suositus**: Kimpan päätöksen mukaan

### ILLOpacUnauthenticatedRequest
  * Don't allow / Allow OPAC users to place ILL requests without having to be logged in. 
  * Älä salli / Salli asiakkaiden tehdä kaukolainapyyntöjä verkkokirjastossa ilman kirjautumista.

Koskee Kohan verkkokirjastoa, ei toimi Finnan kanssa.

**Suositus**: Älä salli

### ILLRequestsTabs
  * Add customizable tabs to interlibrary loan requests list: 
  * Lisää muokattavia välilehtiä kaukolainapyyntölistalle: 

<img width="491" height="475" alt="kuva" src="https://github.com/user-attachments/assets/59fea12e-6a2c-4b62-9482-9cab57f46ab8" />

Jos kaukolainamoduuli on käytössä, niin lisää tällainen sääntö:

```
- name: Pyydetyt
  status:
    - REQ
    - GENREQ
- name: Valmiit
  status:
    - COMP
```

**Suositus**: Kimpan päätöksen mukaan

### LanguageToUseOnMerge
  * If set, the authority field having the given language code in its $7 subfield will be used in the bibliographic record if it exists, rather than the first field. The code can be in a short, 2 characters long form (example: ba for latin) or in a long, 8 characters long form, with the short form in position 5 and 6 starting from 1 (example: ba0yba0y for latin). A list of available codes can be found here: https://documentation.abes.fr/sudoc/formats/unmb/DonneesCodees/CodesZone104.htm#$d. **Please note that this feature is available only for UNIMARC.**
  * Jos tämä on asetettu, bibliografiseen tietueeseen raportoidaan auktoriteettikenttä, jonka $7-alikentässä on annettu tässä asetuksessa määritelty kielikoodi, jos sellainen on olemassa, ensimmäisen kentän sijaan. Koodi voi olla lyhyessä, 2 merkkiä pitkässä muodossa (esimerkiksi: ba latinalle) tai pitkässä, 8 merkkiä pitkässä muodossa, jossa lyhyt muoto on kohdissa 5 ja 6 alkaen numerosta 1 (esimerkiksi: ba0yba0y latinalle). Luettelo käytettävissä olevista koodeista löytyy täältä: https://documentation.abes.fr/sudoc/formats/unmb/DonneesCodees/CodesZone104.htm#$d. Huomioi, että tämä toiminto koskee vain UNIMARCia. 

**Suositus**: Jätä tyhjäksi

### LinkerConsiderDiacritics
  * Don't / Do consider diacritics when linking, i.e. distinguish between 'A', 'Å', 'Ä', etc. Enabling this preference may generate new authority records if AutoCreateAuthorities is enabled. 
  * Älä ota huomioon / Ota huomioon diakriitit, kun linkitetään, esim. eriytetään toisistaan 'A', 'Å', 'Ä', jne. Tämän asetuksen laittaminen päälle voi luoda uusia auktoriteettitietueita, jos AutoCreateAuthorities-järjestelmäasetus on päällä. 

**Suositus**: Ota huomioon. Meillä ei ole auktoriteetit kunnossa, mutta jos niitä sattuu syntymään, niin huomioidaan mielummin silloin diakriitit.

### OPACDisableSendList
  * Allow / Don't allow  OPAC users to email lists via a 'Send list' button. 
  * Salli / Älä salli verkkokirjaston käyttäjien lähettää listoja sähköpostilla "Lähetä lista" -napilla.

Koskee Kohan omaa verkkokirjastoa.

**Suositus**: Älä salli

### PatronSelfRegistrationAgeRestriction
  * Patron's maximum age when registering: _x_ Note: If empty, do not restrict patron's age during self registration 
  * Asiakkaan yläikäraja itserekisteröitymisessä: _x_ Huomioi: Jos tyhjä, asiakkaan itserekisteröitymistä ei rajoiteta iän mukaan 

Koskee Kohan omaa verkkokirjastoa.

**Suositus**: Jätä tyhjäksi

### PatronSelfRegistrationAlert
  * Don't show / Show an alert on staff interface home page when there are patrons in the category defined by [PatronSelfRegistrationDefaultCategory](https://staff-testing.sandboxes.ptfs-europe.co.uk/cgi-bin/koha/admin/preferences.pl?op=search&searchfield=PatronSelfRegistrationDefaultCategory).
  * Älä näytä / Näytä ilmoitus virkailijaliittymän etusivulla, jos järjestelmäasetukseseen [PatronSelfRegistrationDefaultCategory](https://siili-next.koha-suomi.fi/cgi-bin/koha/admin/preferences.pl?op=search&searchfield=PatronSelfRegistrationDefaultCategory) määritettyyn asiakastyyppiin tulee itserekisteröitymisiä.

**Suositus**: Älä näytä

### TransfersLog
  * Don't log / Log  item transfers. 
  * Älä kerää lokia / Kerää lokia niteiden kuljetuksista.

Lisää reilusti syntyvän lokin määrää.

**Suositus**: Älä kerää lokia. Voi laittaa väliaikaisesti päälle ongelmatilanteissa tai testatessa.

### FacetSortingLocale
  * Sort facet names using _x_ locale when FacetOrder is set to Alphabetical. This enables proper Unicode-aware sorting of accented characters and locale-specific alphabetical ordering.
  * Järjestä fasettien nimet käyttäen x lokaalia, kun FacetOrder-järjestelmäasetukseen on asetettu "aakkosjärjestyksessä". Tämä mahdollistaa Unicoden mukaisen diakriittisten merkkien oikeanlaisen järjestämisen ja lokaalille ominaisen aakkostusjärjestyksen. 
 
**Suositus***: Valitse valikosta Finnish

## Muuttuneet järjestelmäasetukset

### language > StaffInterfaceLanguages

Käyttöliittymässä käytettävissä olevien kielten valinta

### UseEmailReceipts > AutomaticEmailReceipts

Lähetetäänkö asiakkaille automaattisesti kuitti maksetuista maksuista ja maksujen poistoista.

### BlockExpiredPatronOpacActions

Asetuksessa oli aiemmin valittavana vain vaihtoehdot "Estä/Älä estä". Uudessa versiossa on valittava erikseen mitkä toiminnot estetään. Asetusta käytetään Finna-liitännäisessä. 

**Suositus**: Kimpan päätöksen mukaan

### LocalHoldsPriority 

Asetuksessa oli aiemmin valittavana vain vaihtoehdot "Älä priorisoi/Priorisoi". Uudessa versiossa valittavan on vaihtoehdot "Älä priorisoi/Anna kirjastolle/Anna kirjastolle ja kirjastoryhmälle/Anna kirjastoryhmälle".

**Suositus**: Kimpan päätöksen mukaan


## Poistuneet järjestelmäasetukset

### IntranetmainUserblock

Muutettu HTML-muokkaukseksi, joka mahdollistaa mm. eri kieliversioiden lisäämisen tai kirjastokohtaiset sisällöt.

### RoutingListNote

Muutettu HTML-muokkaukseksi, joka mahdollistaa mm. eri kieliversioiden lisäämisen tai kirjastokohtaiset sisällöt.

### StaffLoginInstructions 

Muutettu HTML-muokkaukseksi, joka mahdollistaa mm. eri kieliversioiden lisäämisen tai kirjastokohtaiset sisällöt.


### StaffDetailItemSelection

Niteiden valittavuus on siirtynyt taulujen asetuksiin, table id: holdings_table ja otherholdings_table


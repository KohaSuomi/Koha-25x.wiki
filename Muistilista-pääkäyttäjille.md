Muistettava tehdä versionvaihdon yhteydessä.

## Ennen versionvaihtoa

### Onko järjestelmäasetukset kunnossa?

Tarkista, että kaikki järjestelmäasetukset (myös esim. IntranetUserCSS ja IntranetUserJS) ovat oikeassa kuosissa, koska ne kopioidaan tuotantoon versionvaihdossa. 

Järjestelmäasetukset kopioidaan nexteiltä tuotantoon. 

### Onko laina- ja maksusäännöt kunnossa?

Laina- ja maksusäännöt kopioidaan nexteiltä tuotantoon. 

Nexteillä pitäisi olla lisättynä [noutamattoman varauksen maksuun liittyvät määritykset laina- ja maksusääntöihin](https://github.com/KohaSuomi/Koha-25x/issues/166) ennen sitä.


### Käy läpi JS-liitännäiset

Käy läpi kaikki JS-liitännäiset ja varmista, että tarvittavat ovat aktiivisina.

### Tee Tietuenäyttöjen mukautukset

Tee Tietuenäyttöjen mukautukset -työkalulla tarvittavat lisäykset:

* [Perustiedot-näytön määritykset](https://github.com/KohaSuomi/Koha-25x/wiki/Tietuen%C3%A4ytt%C3%B6jen-mukautukset#perustiedot-n%C3%A4ytt%C3%B6)
* [Hakutuloslistan määritykset](https://github.com/KohaSuomi/Koha-25x/wiki/Tietuen%C3%A4ytt%C3%B6jen-mukautukset#hakutuloslista)

Tietuenäyttöjen mukautukset kopioidaan nexteiltä tuotantoon.

### Ota Finnasta pois päältä kirjautuminen

Ota kirjautuminen pois käytöstä Finnasta ennen h-hetkeä eli versionvaihdon aloitusta su 22.3.2026 klo 19. Se onnistuu Finnan hallintaliittymässä "tunnistautuminen kirjastokortilla" -kohdasta. Rasti pois oman kimpan kohdalta.

## Versionvaihdon jälkeen


### Valitse mtype-indeksille auktorisoitu arvo

mtype-indeksille eli aineistotyypeille pitää valita auktorisoiduksi arvoksi MTYPE, jotta tiedonhaussa näkyy Fasetin kohdalla auktorisoidun arvon kuvaus eikä tunniste.

Mene Ylläpito -> Hakukoneen asetukset (Elasticsearch) -> Nimeketietueet -> Rullaa ihan alas Fasettien asetuksiin -> Valitse mtype-indeksille auktorisoiduksi arvoksi MTYPE -> Tallenna

![353799850-33a67511-cd59-42c8-b1e3-0d3419a58fa7](https://github.com/user-attachments/assets/1833b557-ea0a-4556-9be7-55050fadba18)

Se näyttää tältä tiedonhaussa valinnan jälkeen

![353799923-ea08eaa6-f953-40a5-8de3-3ce1dfdf7b01](https://github.com/user-attachments/assets/7d9b4776-48b0-4e0a-a952-817d2550fee8)

### Järjestä fasetit haluttuun järjestykseen

Jos joudutaan tekemään täydellinen uudelleenindeksointi, menevät fasettien järjestys hukkaan. Ne pitää järjestää uudelleen haluttuun järjestykseen indeksoinnin jälkeen.

Mene Ylläpito -> Hakukoneen asetukset (Elasticsearch) -> Nimeketietueet -> Rullaa ihan alas Fasettien asetuksiin -> Vedä hiirellä fasetit oikeaan järjestykseen -> Tallenna

### Käy läpi taulujen asetukset

Käy läpi Ylläpidossa Taulujen asetukset ja muokkaa kimpan päätöksen mukaisesti _Tallenna käyttäjän asettamat taulujen asetukset sivua vaihdettaessa_ ja _Tallenna haun ja suodatuksen tila sivun vaihtuessa_ -kohdat. Ylempi on oletuksena päällä, alempi ei ole.

<img width="578" height="150" alt="kuva" src="https://github.com/user-attachments/assets/7cfe12d7-43fb-4680-8678-7c00466df08b" />

### Tarkista HTML-muokkaukset

Tarkista, että aikaisemmin järjestelmäasetuksena olleet ohjeistukset ovat siirtyneet oikein HTML-muokkauksiksi. Esim. stafflogininstructions.

### Käy lisäämässä ja vaihtamasssa luokitussäännöksi KohaSuomi YKL-luokitusjärjestelmälle

Luokitussääntöjä ei kopioida nexteiltä, joten käy valitsemassa YKL-luokitusjärjestelmälle luokitussäännöksi KohaSuomi.

Mene Ylläpito -> Luokitusjärjestelmät

Ennen kuin voit vaihtaa luokitusoppaan (filing rule), pitää sinun ensin luoda uusi luokitusopas:

1. Valitse Uusi luokitusopas (new filing rule)
2. Luokitusoppaan tunnus (filing rule code): KohaSuomi
3. Kuvaus (description): Koha-Suomen luokitusopas
4. Luokitussysteemi (filing routine): KohaSuomi
5. Tallenna

<img width="717" height="259" alt="kuva" src="https://github.com/user-attachments/assets/c67fa49a-ba49-4d1e-b9c4-3f6851b1404c" />

6. Valitse sitten Muokkaa YKL-nimisen luokitusjärjestelmän (classification source) kohdalta.
7. Valitse Luokitusopas-valikosta (filing rule) juuri lisäämäsi KohaSuomi
8. Tallenna

Sen jälkeen YKL-luokitusjärjestelmä pitäisi näyttää tältä taulukossa:

<img width="920" height="380" alt="kuva" src="https://github.com/user-attachments/assets/d8433707-c483-41b7-8e6b-adde174b4798" />

Muut vanhat luokitusoppaat (outi/lumme/helle) voi poistaa sen jälkeen. Niitä ei enää tarvita.

### Käy valitsemassa kuvailupohjiin oikea signumbuilder

Versionvaihdossa poistuu kaikki muut signumbuilderit paitsi _signum_builder_ks.pl_ ja _fi_signumbuilder_942k_branchloc_942hm.pl_ (Vaaran kuntalyhennettä varten). Varmista, että kaikissa käytössä olevissa kuvailupohjissa on 952$o-kentässä oikea liitännäinen valittuna.

Kuvailupohjia ei kopioida nexteiltä, joten muutos pitää tehdä manuaalisesti tuotantoon.

### Pyydä Finna-toimistoa laittamaan asiakastietoihin näkyville preferred_name

Pyydä Finna-toimistoa laittamaan Finnaan (omaan ja Finna.fi) näkyville preferred_name-kenttä kimpan omien näkyvyys- ja muokattavuuspäätösten mukaisesti.

### Käy laittamassa hyllyvarauslistan tauluasetuksiin päälle valinta "Tallenna haun ja suodatuksen tila sivun vaihtuessa"

[Tiketissä #1261](https://github.com/KohaSuomi/Koha/issues/1261) on ehdotettu, että hyllyvarauslista pitäisi saada rajautumaan kirjautumiskirjaston mukaan automaattisesti. Kokeillaan kuitenkin ensin versiossa 25.05 tullutta uutta ominaisuutta, jolla saadaan taulukot muistamaan valitut suodatukset. Eli kun käyttäjä valitsee taulukosta suodatuksen ja käy muualla, muistaa taulukko valitun suodatuksen, kun käyttäjä tulee sivulle uudestaan. Suodatus pysyy tallessa session ajan eli kunnes käyttäjä kirjautuu ulos.

Valinnan saa päälle näin: Mene hyllyvarauslistalle -> valitse Määritä -> laita rasti kohtaan "Tallenna haun ja suodatuksen tila sivun vaihtuessa" -> Tallenna
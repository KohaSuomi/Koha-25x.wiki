Osa tietuenäyttöjen eli perustiedot-näytön ja hakutuloslistan mukautuksista saadaan jatkossa tehtyä uudella Tietuenäyttöjen mukautukset -työkalulla. Sinne määritetään Template Toolkitin avulla sääntöjä, mitä MARC-kenttiä näytetään kyseisillä sivuilla. Määritetyt kentät tulevat määritetyssä järjestyksessä näkyville näytöillä xslt-tiedostosta tulevien tietojen jälkeen. Työkalulla ei pysty lisäämään tietoja xslt-tiedostosta tulevien tietojen sekaan tai täydennykseksi samoille riveille.

Alla on dokumentoituna tämänhetkiset mukautukset eri kielillä.

## Perustiedot-näyttö

Lisää näin: Työkalut -> Tietuenäyttöjen mukautukset -> Luo uusi -> StaffDetailPage alasvetovalikosta -> muista valita Publication date -kohtaan se päivä, mistä lähtien haluat määritysten näkyvän (valitse tämä päivä)

Englanniksi:
```
<!-- Aineistotyyppi -->
[% IF record.subfield('942' , 'c') %]
  <span class="results_summary materialtype">
      <span class="label">Material type: </span>
      [% record.subfield('942' , 'c') %]
  </span>
[% END %]

[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
      <span class="label">Binding form: </span>
      [% record.subfield('020' , 'q') %]
  </span>
[% END %]

[% IF record.subfield('049','c') %]
  <span class="results_summary agelimit">
      <span class="label">Age limit: </span>
      [% record.subfield('049','c') %]
  </span>
[% END %]

<!-- Tuottajan maa -->

[% SET values = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag == '257' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'a' && sf.1 %]
        [% values.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF values.size %]
  <span class="results_summary producing_country">
    <span class="label">Producing country: </span>
    [% values.join(', ') %]
  </span>
[% END %]


<!-- Ilmestymistiheys -->

[% IF record.subfield('310' , 'a') %]
  <span class="results_summary publication_frequency">
      <span class="label">Current publication frequency: </span>
      [% record.subfield('310' , 'a') %]
  </span>
[% END %]

<!-- Tiedostomuoto -->

[% vals = [] %]
[% FOREACH f IN record.fields %]
  [% IF f.tag == '347' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'b' %]
        [% vals.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF vals.size %]
  <span class="results_summary encoding_format">
    <span class="label">Encoding format: </span>
    [% vals.join(', ') %]
  </span>
[% END %]

<!-- Liittyvä paikka -->

[% SET parts = [] %]
[% IF record.subfield('370','c'); parts.push(record.subfield('370','c')); END %]
[% IF record.subfield('370','f'); parts.push(record.subfield('370','f')); END %]
[% IF record.subfield('370','g'); parts.push(record.subfield('370','g')); END %]

[% IF parts.size %]
  <span class="results_summary associated_place">
      <span class="label">Associated place: </span>
      [% parts.join(', ') %]
  </span>
[% END %]


<!-- Esityskokoonpano -->
[% SET allparts = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag != '382' %]
    [% NEXT %]
  [% END %]

  [% SET mediums  = [] %]   
  [% SET soloists = [] %]

  [% FOREACH sf IN f.subfields %]
    [% IF sf.0 == 'a' %]
      [% SET m = { a => sf.1, n => '' } %]
      [% mediums.push(m) %]
    [% ELSIF sf.0 == 'n' %]
      [% SET mcount = mediums.size %]
      [% IF mcount > 0 %]
        [% SET last_idx = mcount - 1 %]
        [% IF !mediums.$last_idx.n %]
          [% SET mediums.$last_idx.n = sf.1 %]
        [% ELSE %]
          [% SET mediums.$last_idx.n = sf.1 %]
        [% END %]
      [% END %]
    [% ELSIF sf.0 == 'b' %]
      [% soloists.push(sf.1) %]
    [% END %]
  [% END %]

  [% SET parts = [] %]

  [% FOREACH m IN mediums %]
    [% IF m.a %]
      [% IF m.n %]
        [% parts.push(m.a _ ' (' _ m.n _ ')') %]
      [% ELSE %]
        [% parts.push(m.a) %]
      [% END %]
    [% END %]
  [% END %]

  [% IF soloists.size %]
    [% FOREACH b IN soloists %]
      [% parts.push(b) %]
    [% END %]
  [% END %]

  [% IF parts.size %]
    [% allparts.push(parts.join(', ')) %]
  [% END %]
[% END %]

[% IF allparts.size %]
  <span class="results_summary performance_medium">
    <span class="label">Performance medium: </span>
    [% allparts.join('; ') %]
  </span>
[% END %]

<!-- Tekijän ominaisuudet -->
[% SET parts = [] %]
[% IF record.subfield('386','m'); parts.push(record.subfield('386','m')); END %]
[% IF record.subfield('386','a'); parts.push(record.subfield('386','a')); END %]

[% IF parts.size %]
  <span class="results_summary creator_characteristics">
      <span class="label">Creator/contributor characteristics: </span>
      [% parts.join(': ') %]
  </span>
[% END %]

<!-- Luomisaika -->
[% SET values = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag == '388' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'a' %]
        [% values.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF values.size %]
  <span class="results_summary creation_time">
    <span class="label">Creation time: </span>
    [% values.join(', ') %]
  </span>
[% END %]
```

Suomeksi:
```
<!-- Aineistotyyppi -->
[% IF record.subfield('942' , 'c') %]
  <span class="results_summary materialtype">
      <span class="label">Aineistotyyppi: </span>
      [% record.subfield('942' , 'c') %]
  </span>
[% END %]

<!-- Sidosasu -->
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
      <span class="label">Sidosasu: </span>
      [% record.subfield('020' , 'q') %]
  </span>
[% END %]

<!-- Ikäraja -->
[% IF record.subfield('049','c') %]
  <span class="results_summary agelimit">
      <span class="label">Ikäraja: </span>
      [% record.subfield('049','c') %]
  </span>
[% END %]

<!-- Tuottajan maa -->
[% SET values = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag == '257' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'a' && sf.1 %]
        [% values.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF values.size %]
  <span class="results_summary producing_country">
    <span class="label">Tuottajan maa: </span>
    [% values.join(', ') %]
  </span>
[% END %]

<!-- Ilmestymistiheys -->
[% IF record.subfield('310' , 'a') %]
  <span class="results_summary publication_frequency">
      <span class="label">Nykyinen ilmestymistiheys: </span>
      [% record.subfield('310' , 'a') %]
  </span>
[% END %]

<!-- Tiedostomuoto -->
[% vals = [] %]
[% FOREACH f IN record.fields %]
  [% IF f.tag == '347' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'b' %]
        [% vals.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF vals.size %]
  <span class="results_summary encoding_format">
    <span class="label">Tiedostomuoto: </span>
    [% vals.join(', ') %]
  </span>
[% END %]

<!-- Liittyvä paikka -->
[% SET parts = [] %]
[% IF record.subfield('370','c'); parts.push(record.subfield('370','c')); END %]
[% IF record.subfield('370','f'); parts.push(record.subfield('370','f')); END %]
[% IF record.subfield('370','g'); parts.push(record.subfield('370','g')); END %]

[% IF parts.size %]
  <span class="results_summary associated_place">
      <span class="label">Liittyvä paikka: </span>
      [% parts.join(', ') %]
  </span>
[% END %]


<!-- Esityskokoonpano -->
[% SET allparts = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag != '382' %]
    [% NEXT %]
  [% END %]

  [% SET mediums  = [] %]   
  [% SET soloists = [] %]

  [% FOREACH sf IN f.subfields %]
    [% IF sf.0 == 'a' %]
      [% SET m = { a => sf.1, n => '' } %]
      [% mediums.push(m) %]
    [% ELSIF sf.0 == 'n' %]
      [% SET mcount = mediums.size %]
      [% IF mcount > 0 %]
        [% SET last_idx = mcount - 1 %]
        [% IF !mediums.$last_idx.n %]
          [% SET mediums.$last_idx.n = sf.1 %]
        [% ELSE %]
          [% SET mediums.$last_idx.n = sf.1 %]
        [% END %]
      [% END %]
    [% ELSIF sf.0 == 'b' %]
      [% soloists.push(sf.1) %]
    [% END %]
  [% END %]

  [% SET parts = [] %]

  [% FOREACH m IN mediums %]
    [% IF m.a %]
      [% IF m.n %]
        [% parts.push(m.a _ ' (' _ m.n _ ')') %]
      [% ELSE %]
        [% parts.push(m.a) %]
      [% END %]
    [% END %]
  [% END %]

  [% IF soloists.size %]
    [% FOREACH b IN soloists %]
      [% parts.push(b) %]
    [% END %]
  [% END %]

  [% IF parts.size %]
    [% allparts.push(parts.join(', ')) %]
  [% END %]
[% END %]

[% IF allparts.size %]
  <span class="results_summary performance_medium">
    <span class="label">Esityskokoonpano: </span>
    [% allparts.join('; ') %]
  </span>
[% END %]

<!-- Tekijän ominaisuudet -->
[% SET parts = [] %]
[% IF record.subfield('386','m'); parts.push(record.subfield('386','m')); END %]
[% IF record.subfield('386','a'); parts.push(record.subfield('386','a')); END %]

[% IF parts.size %]
  <span class="results_summary creator_characteristics">
      <span class="label">Tekijän ominaisuudet: </span>
      [% parts.join(': ') %]
  </span>
[% END %]

<!-- Luomisaika -->
[% SET values = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag == '388' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'a' %]
        [% values.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF values.size %]
  <span class="results_summary creation_time">
    <span class="label">Luomisaika: </span>
    [% values.join(', ') %]
  </span>
[% END %]
```

Ruotsiksi:
```
<!-- Aineistotyyppi -->
[% IF record.subfield('942' , 'c') %]
  <span class="results_summary materialtype">
      <span class="label">Materialtyp: </span>
      [% record.subfield('942' , 'c') %]
  </span>
[% END %]

<!-- Sidosasu -->
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
      <span class="label">Bokbinding: </span>
      [% record.subfield('020' , 'q') %]
  </span>
[% END %]

<!-- Ikäraja -->
[% IF record.subfield('049','c') %]
  <span class="results_summary agelimit">
      <span class="label">Åldersgräns: </span>
      [% record.subfield('049','c') %]
  </span>
[% END %]


<!-- Tuottajan maa -->
[% SET values = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag == '257' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'a' && sf.1 %]
        [% values.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF values.size %]
  <span class="results_summary producing_country">
    <span class="label">Land för produktionsenhet/-bolag: </span>
    [% values.join(', ') %]
  </span>
[% END %]


<!-- Ilmestymistiheys -->
[% IF record.subfield('310' , 'a') %]
  <span class="results_summary publication_frequency">
      <span class="label">Nuvarande utgivningsfrekvens: </span>
      [% record.subfield('310' , 'a') %]
  </span>
[% END %]

<!-- Tiedostomuoto -->
[% vals = [] %]
[% FOREACH f IN record.fields %]
  [% IF f.tag == '347' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'b' %]
        [% vals.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF vals.size %]
  <span class="results_summary encoding_format">
    <span class="label">Format för kodning: </span>
    [% vals.join(', ') %]
  </span>
[% END %]

<!-- Liittyvä paikka -->
[% SET parts = [] %]
[% IF record.subfield('370','c'); parts.push(record.subfield('370','c')); END %]
[% IF record.subfield('370','f'); parts.push(record.subfield('370','f')); END %]
[% IF record.subfield('370','g'); parts.push(record.subfield('370','g')); END %]

[% IF parts.size %]
  <span class="results_summary associated_place">
      <span class="label">Associerad plats/ort: </span>
      [% parts.join(', ') %]
  </span>
[% END %]


<!-- Esityskokoonpano -->
[% SET allparts = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag != '382' %]
    [% NEXT %]
  [% END %]

  [% SET mediums  = [] %]   
  [% SET soloists = [] %]

  [% FOREACH sf IN f.subfields %]
    [% IF sf.0 == 'a' %]
      [% SET m = { a => sf.1, n => '' } %]
      [% mediums.push(m) %]
    [% ELSIF sf.0 == 'n' %]
      [% SET mcount = mediums.size %]
      [% IF mcount > 0 %]
        [% SET last_idx = mcount - 1 %]
        [% IF !mediums.$last_idx.n %]
          [% SET mediums.$last_idx.n = sf.1 %]
        [% ELSE %]
          [% SET mediums.$last_idx.n = sf.1 %]
        [% END %]
      [% END %]
    [% ELSIF sf.0 == 'b' %]
      [% soloists.push(sf.1) %]
    [% END %]
  [% END %]

  [% SET parts = [] %]

  [% FOREACH m IN mediums %]
    [% IF m.a %]
      [% IF m.n %]
        [% parts.push(m.a _ ' (' _ m.n _ ')') %]
      [% ELSE %]
        [% parts.push(m.a) %]
      [% END %]
    [% END %]
  [% END %]

  [% IF soloists.size %]
    [% FOREACH b IN soloists %]
      [% parts.push(b) %]
    [% END %]
  [% END %]

  [% IF parts.size %]
    [% allparts.push(parts.join(', ')) %]
  [% END %]
[% END %]

[% IF allparts.size %]
  <span class="results_summary performance_medium">
    <span class="label">Uppsättning för framförande av musikaliska verk: </span>
    [% allparts.join('; ') %]
  </span>
[% END %]

<!-- Tekijän ominaisuudet -->
[% SET parts = [] %]
[% IF record.subfield('386','m'); parts.push(record.subfield('386','m')); END %]
[% IF record.subfield('386','a'); parts.push(record.subfield('386','a')); END %]

[% IF parts.size %]
  <span class="results_summary creator_characteristics">
      <span class="label">Upphovs-/medverkandekategori: </span>
      [% parts.join(': ') %]
  </span>
[% END %]

<!-- Luomisaika -->
[% SET values = [] %]

[% FOREACH f IN record.fields %]
  [% IF f.tag == '388' %]
    [% FOREACH sf IN f.subfields %]
      [% IF sf.0 == 'a' %]
        [% values.push(sf.1) %]
      [% END %]
    [% END %]
  [% END %]
[% END %]

[% IF values.size %]
  <span class="results_summary creation_time">
    <span class="label">Tidsperiod under vilken verket/uttrycket ursprungligen skapades: </span>
    [% values.join(', ') %]
  </span>
[% END %]
```

## Hakutuloslista

Lisää näin: Työkalut -> Tietuenäyttöjen mukautukset -> Luo uusi -> StaffResultsPage alasvetovalikosta -> muista valita Publication date -kohtaan se päivä, mistä lähtien haluat määritysten näkyvän (valitse tämä päivä)

Suomeksi:
```
<!-- Aineistotyyppi -->
[% IF record.subfield('942' , 'c') %]
  <span class="results_summary materialtype">
      <span class="label">Aineistotyyppi: </span>
      [% record.subfield('942' , 'c') %]
  </span>
[% END %]

<!-- Sidosasu -->
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
      <span class="label">Sidosasu: </span>
      [% record.subfield('020' , 'q') %]
  </span>
[% END %]

<!-- Ikäraja -->
[% IF record.subfield('049','c') %]
  <span class="results_summary agelimit">
      <span class="label">Ikäraja: </span>
      [% record.subfield('049','c') %]
  </span>
[% END %]

<!-- Muu luokitus -->
[% IF record.subfield('084' , 'a') %]
  <span class="results_summary ykl">
      <span class="label">Muu luokitus: </span>
      [% record.subfield('084' , 'a') %]
  </span>
[% END %]
```

Ruotsiksi:
```
<!-- Aineistotyyppi -->
[% IF record.subfield('942' , 'c') %]
  <span class="results_summary materialtype">
      <span class="label">Materialtyp: </span>
      [% record.subfield('942' , 'c') %]
  </span>
[% END %]

<!-- Sidosasu -->
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
      <span class="label">Bokbinding: </span>
      [% record.subfield('020' , 'q') %]
  </span>
[% END %]

<!-- Ikäraja -->
[% IF record.subfield('049','c') %]
  <span class="results_summary agelimit">
      <span class="label">Åldersgräns: </span>
      [% record.subfield('049','c') %]
  </span>
[% END %]

<!-- Muu luokitus -->
[% IF record.subfield('084' , 'a') %]
  <span class="results_summary ykl">
      <span class="label">Annan klassificering: </span>
      [% record.subfield('084' , 'a') %]
  </span>
[% END %]
```

Englanniksi:
```
<!-- Aineistotyyppi -->
[% IF record.subfield('942' , 'c') %]
  <span class="results_summary materialtype">
      <span class="label">Material type: </span>
      [% record.subfield('942' , 'c') %]
  </span>
[% END %]

<!-- Sidosasu -->
[% IF record.subfield('020' , 'q') %]
  <span class="results_summary binding">
      <span class="label">Binding form: </span>
      [% record.subfield('020' , 'q') %]
  </span>
[% END %]

<!-- Ikäraja -->
[% IF record.subfield('049','c') %]
  <span class="results_summary agelimit">
      <span class="label">Age limit: </span>
      [% record.subfield('049','c') %]
  </span>
[% END %]

<!-- Muu luokitus -->
[% IF record.subfield('084' , 'a') %]
  <span class="results_summary ykl">
      <span class="label">Other classification: </span>
      [% record.subfield('084' , 'a') %]
  </span>
[% END %]
```
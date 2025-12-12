Koha-Suomi ei pääsääntöisesti testaa JavaScript-rimpsuja, vaan huolehtii JS-liitännäisten siirtämisestä. Jos kimpassanne on käytössä JavaScript-rimpsuja, testatkaa ne ja lisätkää ne tälle sivulle sopivaan kohtaan.

## Toimivaksi testatut

### Siirretään varaukset alemmas asiakkaan lainaus- ja tiedot-sivuilla ja luodaan niille pudotusvalikkopiilotus

Rimpsu muokkaa odottavat varaukset pudotusvalikoiden alle, jotta suurilla varausmäärillä sivu ei veny tarpeettoman pitkäksi. Bootstrapmuutoksen vuoksi rimpsua on jouduttu tähän Kohan versioon muokkaamaan, joten tämä tulee vaihtaa, jos rimpsu on käytössä.

Testattu toimivaksi tiketissä: https://github.com/KohaSuomi/Koha-25x/issues/155

```
// Siirretään varaukset alemmas asiakkaan lainaus- ja tiedot-sivuilla ja luodaan niille pudotusvalikkopiilotus
$( document ).ready(function() {
  if ( window.location.href.indexOf("members/moremember.pl") > -1 || window.location.href.indexOf("circ/circulation.pl") > -1 ){
    var emo = $( '#holdswaiting' ).parent();
    $( '#holdswaiting' ).detach().appendTo( emo );
    $( '#holdswaiting > h4:nth-of-type(1)' ).attr("data-bs-toggle","collapse");
    $( '#holdswaiting > h4:nth-of-type(1)' ).attr("data-bs-target","#collapseOmat");
    $( '#holdswaiting > h4:nth-of-type(1)' ).addClass("collapsed");
    $( '#holdswaiting > h4:nth-of-type(1)' ).append(' <i class="fa fa-caret-down"></i>');
    $( '#holdswaiting > ul:nth-of-type(1)' ).attr("id","collapseOmat");
    $( '#holdswaiting > ul:nth-of-type(1)' ).addClass("collapse");
    $( '#holdswaiting > h4:nth-of-type(2)' ).attr("data-bs-toggle","collapse");
    $( '#holdswaiting > h4:nth-of-type(2)' ).attr("data-bs-target","#collapseMuut");
    $( '#holdswaiting > h4:nth-of-type(2)' ).addClass("collapsed");
    $( '#holdswaiting > h4:nth-of-type(2)' ).append(' <i class="fa fa-caret-down"></i>');
    $( '#holdswaiting > ul:nth-of-type(2)' ).attr("id","collapseMuut");
    $( '#holdswaiting > ul:nth-of-type(2)' ).addClass("collapse");
    $( '#holdswaiting > h4:nth-child(1)' ).click(function(){
      if ( $( '#holdswaiting > h4:nth-of-type(1) > i' ).hasClass('fa-caret-down') ){
        $( '#holdswaiting > h4:nth-of-type(1) > i' ).removeClass('fa-caret-down');
        $( '#holdswaiting > h4:nth-of-type(1) > i' ).addClass('fa-caret-up');
      }
      else if ( $( '#holdswaiting > h4:nth-of-type(1) > i' ).hasClass('fa-caret-up') ){
        $( '#holdswaiting > h4:nth-of-type(1) > i' ).removeClass('fa-caret-up');
        $( '#holdswaiting > h4:nth-of-type(1) > i' ).addClass('fa-caret-down');
      }
    });
    $( '#holdswaiting > h4:nth-of-type(2)' ).click(function(){
      if ( $( '#holdswaiting > h4:nth-of-type(2) > i' ).hasClass('fa-caret-down') ){
        $( '#holdswaiting > h4:nth-of-type(2) > i' ).removeClass('fa-caret-down');
        $( '#holdswaiting > h4:nth-of-type(2) > i' ).addClass('fa-caret-up');
      }
      else if ( $( '#holdswaiting > h4:nth-of-type(2) > i' ).hasClass('fa-caret-up') ){
        $( '#holdswaiting > h4:nth-of-type(2) > i' ).removeClass('fa-caret-up');
        $( '#holdswaiting > h4:nth-of-type(2) > i' ).addClass('fa-caret-down');
      }
    });
  }
});
//LOPPU
```
### Piilota IntranetJS-pluginit Työkalut-sivulta -> Ylläpito-sivulta

Rimpsu, joka piilottaa Työkalut-sivulta IntranetJS-liitännäiset otsikon alapuolella olevalta listalta.

Testattu toimivaksi tiketissä: https://github.com/KohaSuomi/Koha-25x/issues/159

```
/// Piilota IntranetJS-pluginit Kohan ylläpito-näkymästä liitännäisten listasta `
`$(document).ready(function () {`
  `if (window.location.href.indexOf("admin/admin-home.pl") > -1) {`
    `$('.plugin_name').closest('a').parent('dt').next('dd').hide();`
    `$('.plugin_name').closest('a').parent('dt').hide();`
`}});
```

### Nidehaun tyhjennys linkki

Vaaran nextillä testattu toimivaksi

``` 
// Nidehaun tyhjennys linkki.
function tyhjenna_valinnat() {
 window.location.reload(true);
}
$(document).ready(function() {
  $('body#catalog_itemsearch div#toolbar').append('<div class="btn-group"><a onclick="tyhjenna_valinnat(); return false;" href="#" class="btn btn-sm btn-link" id="nidehakuTyhjenna"><i class="fa fa-trash"></i><span> Tyhjennä kentät</span></a></div>');
});
//LOPPU
``` 

### Tarkan haun aineistotyyppivalintojen tyhjennys sivulla /cgi-bin/koha/catalogue/search.pl 

Vaaran nextillä testattu toimivaksi

``` 
// Tarkan haun aineistotyyppivalintojen tyhjennys sivulla /cgi-bin/koha/catalogue/search.pl 
if ($('body#catalog_advsearch').length){ 
  function poista_mtype_valinnat() {
    $('body#catalog_advsearch #advsearch-tab-mtype_panel input[id^="mtype"]').each(function() { $(this).prop('checked', false);});
  }
  $(document).ready(function() {
    $('<a id="aineistotyyppi_tyhjennys" onclick="poista_mtype_valinnat(); return false;" href="#">Tyhjennä</a>').insertAfter('body#catalog_advsearch #advsearch-tab-mtype_panel h4:first-of-type');
  });
}
//LOPPU
``` 


## Ei enää tarvita

### Lisää taattava -monivalintanappi

Tämä on tullut osaksi Kohan omia toiminnallisuuksia. Jos useampi kuin yksi asiakastyyppi on määritetty "taattavaksi", tulee Lisää taattava -nappiin alasvetovalikko, josta voi valita, minkä asiakastyypin huollettavaa halutaan lisätä.

[38429](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38429) Ambiguous patron category when adding a new guarantee

This improves adding a guarantee for a patron (+ Add guarantee). Where there is more than one patron category that can be a guarantee, the add guarantee button now includes a dropdown list of the categories. This removes the need to manually select the patron category on the patron add form – previously, if not changed, the first patron category in the list was selected by default.

```
/// ALKU ///
/* Lisää huollettava monivalintanappi. Asiakastyyppien tunnisteet pitää tarkistaa ja muuttaa tarvittaessa kimpassa käytettäviin. */
$(document).ready(function() {
  if ( !!document.getElementById("addchild") ){
    var editpatron_url = new URLSearchParams(document.getElementById("editpatron").href);
    var asiakasnumero = editpatron_url.get('borrowernumber');
    var kayttokieli = 'Suomi';

    var lapsiLinkki = "/cgi-bin/koha/members/memberentry.pl?op=add_form&categorycode=LAPSI&guarantor_id=" + asiakasnumero;
    var omatoimilapsiLinkki = "/cgi-bin/koha/members/memberentry.pl?op=add_form&categorycode=LAOMATOIMI&guarantor_id=" + asiakasnumero;
    var muuHuollettavaLinkki = "/cgi-bin/koha/members/memberentry.pl?op=add_form&categorycode=MUUHUOL&guarantor_id=" + asiakasnumero;
    var lisaaHuollettavaNappi = "<div class='btn-group'><button class='btn btn-default dropdown-toggle' data-toggle='dropdown'><i class='fa fa-plus'></i><span id='huollettavaKaannos'> Lisää huollettava.</span> <span class='caret'></span></button><ul class='dropdown-menu'><li><a href=" + lapsiLinkki + ">Lapsiasiakas, omatoimi kielletty</a></li><li><a href=" + omatoimilapsiLinkki + ">Lapsiasiakas, omatoimi sallittu</a></li><li><a href=" + muuHuollettavaLinkki + ">Huollettava, muu kuin lapsi</a></li></ul></div>";

    $( "#editpatron" ).after( lisaaHuollettavaNappi );
    $('#addchild').css('display','none');

    kayttokieli = document.getElementsByClassName('currentlanguage')[0].innerHTML;
    if (kayttokieli == 'Suomi') {
      $("#huollettavaKaannos").text(" Lisää huollettava");
    }
    else if (kayttokieli == 'Svenska') {
      $("#huollettavaKaannos").text(" Lägg till barn");
    }
    else if (kayttokieli == 'English') {
      $("#huollettavaKaannos").text(" Add child");
    }
  }    
});
/// LOPPU ///
```

### Estä näytön viertystä jumimasta

Liittyy tähän ongelmaan: https://github.com/KohaSuomi/Koha-24.05/issues/106

Yhteisön korjaus:
https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36640

Datatables on Kohassa päivitetty uudempaan versioon, jonka kanssa tätä vieritysongelmaa ei enää ole.
```
$(document).ready(function() {
  if (typeof dataTablesDefaults !== 'undefined') {
  	dataTablesDefaults.fixedHeader = false;
  }
}); 
```



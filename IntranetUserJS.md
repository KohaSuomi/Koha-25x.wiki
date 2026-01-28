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
/// Piilota IntranetJS-pluginit Kohan ylläpito-näkymästä liitännäisten listasta 
$(document).ready(function () {
  if (window.location.href.indexOf("admin/admin-home.pl") > -1) {
    $('.plugin_name').closest('a').parent('dt').next('dd').hide();
    $('.plugin_name').closest('a').parent('dt').hide();
}});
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

### Lisää käyttöoikeuksia -valikko Aseta virkailijaoikeuksia -sivulle

Vaskin tekemä js, ei käytössä kaikissa kimpoissa.<br />
Korvattu bootstrapin data-toggle data-bs-togglella.<br />
Versio: 25.05

```
// Lisää käyttäjäoikeudet monivalintanappi sivulla /cgi-bin/koha/members/member-flags.pl? Pudotusvalikkonappi lisätään lomakkeen yläreunaan ennen Tallenna-nappia.
$(document).ready(function() {
  if ( "body#pat_member-flags.pat" ){
    var asiakaspalvelu = [ "flag-4", "flag-2", "flag-29", "circulate_circulate_remaining_permissions", "circulate_force_checkout", "circulate_manage_restrictions", "circulate_override_renewals", "editcatalogue_edit_items", "editcatalogue_edit_any_item", "plugins_tool", "plugins_report", "reports_execute_reports", "reserveforothers_place_holds", "serials_receive_serials", "tools_items_batchdel", "tools_items_batchmod", "tools_label_creator", "tools_inventory", "updatecharges_manual_invoice", "updatecharges_remaining_permissions", "updatecharges_writeoff" ];
    var kevyttunnus1 = [ "flag-2", "flag-29", "circulate_circulate_remaining_permissions", "circulate_force_checkout", "circulate_override_renewals", "editcatalogue_edit_items", "editcatalogue_edit_any_item", "plugins_tool", "reserveforothers_place_holds", "tools_label_creator", "borrowers_view_borrower_infos_from_any_libraries" ];
    var kevyttunnus2 = [ "flag-2", "flag-29", "editcatalogue_edit_items", "editcatalogue_edit_any_item", "plugins_tool", "tools_items_batchdel", "tools_items_batchmod", "tools_label_creator" ];
    var kuvailu = [ "flag-14", "editcatalogue_advanced_editor", "editcatalogue_edit_catalogue", "tools_records_batchdel", "tools_records_batchmod" ];
    var hankintaJaKausijulkaisut = [ "editcatalogue_advanced_editor", "acquisition_budget_add_del", "acquisition_budget_manage", "acquisition_budget_modify", "acquisition_contracts_manage", "acquisition_group_manage", "acquisition_order_manage", "acquisition_order_receive", "acquisition_period_manage", "acquisition_planning_manage", "acquisition_vendors_manage", "acquisition_delete_baskets", "acquisition_delete_invoices", "acquisition_edit_invoices", "acquisition_merge_invoices", "acquisition_reopen_closed_invoices", "editcatalogue_edit_catalogue", "serials_check_expiration", "serials_claim_serials", "serials_create_subscription", "serials_delete_subscription", "serials_edit_subscription", "serials_receive_serials", "serials_renew_subscription" ];
    var erapaivakalenteri = [ "tools_edit_calendar" ];
    var laskutus = [ "plugins_tool", "flag-10", "borrowers_edit_borrowers", "borrowers_view_borrower_infos_from_any_libraries", "editcatalogue_edit_items" ];
    var automaatti = [ "flag-1" ];
    var esihenkilo = [ "flag-17" ];
    var paakayttaja = [ "flag-0" ];
      
    var oikeudetNappi = "<div class='btn-group'><button class='btn btn-default dropdown-toggle' data-bs-toggle='dropdown'><i class='fa fa-plus'></i> Lisää käyttöoikeuksia <span class='caret'></span></button><ul class='dropdown-menu'><li><a href=# id='asiakaspalvelu'>Asiakaspalvelu</a></li><li><a href=# id='kevyttunnus1'>Kevyttunnus 1</a></li><li><a href=# id='kevyttunnus2'>Kevyttunnus 2</a></li><li><a href=# id='kuvailu'>Kuvailu</a></li><li><a href=# id='hankintaJaKausijulkaisut'>Hankinta ja kausijulkaisut</a></li><li><a href=# id='erapaivakalenteri'>Eräpäiväkalenteri</a></li><li><a href=# id='laskutus'>Laskutus</a></li><li><a href=# id='automaatti'>Automaatti</a></li><li><a href=# id='esihenkilo'>Esihenkilö</a></li><li><a href=# id='paakayttaja'>Pääkäyttäjä</a></li></ul></div>";
  
    $( "#permissions_toolbar button.btn.btn-primary" ).before( oikeudetNappi );
    $( "#permissions_toolbar" ).css("width", " ");
          
    $('#asiakaspalvelu').click( function(){
      for (i=0; i<asiakaspalvelu.length; i++){
        if ( $('#' +asiakaspalvelu[i]).prop('checked') == false){
          $('#' +asiakaspalvelu[i]).click();
        }
      }
    });
      
    $('#kevyttunnus1').click( function(){
      for (i=0; i<kevyttunnus1.length; i++){
        if ( $('#' +kevyttunnus1[i]).prop('checked') == false){
          $('#' +kevyttunnus1[i]).click();
        }
      }
    });
      
    $('#kevyttunnus2').click( function(){
      for (i=0; i<kevyttunnus2.length; i++){
        if ( $('#' +kevyttunnus2[i]).prop('checked') == false){
          $('#' +kevyttunnus2[i]).click();
        }
      }
    });
      
    $('#kuvailu').click( function(){
      for (i=0; i<kuvailu.length; i++){
        if ( $('#' +kuvailu[i]).prop('checked') == false){
          $('#' +kuvailu[i]).click();
        }
      }
    });
      
    $('#hankintaJaKausijulkaisut').click( function(){
      for (i=0; i<hankintaJaKausijulkaisut.length; i++){
        if ( $('#' +hankintaJaKausijulkaisut[i]).prop('checked') == false){
          $('#' +hankintaJaKausijulkaisut[i]).click();
        }
      }
    });
      
    $('#erapaivakalenteri').click( function(){
      for (i=0; i<erapaivakalenteri.length; i++){
        if ( $('#' +erapaivakalenteri[i]).prop('checked') == false){
          $('#' +erapaivakalenteri[i]).click();
        }
      }
    });
      
    $('#laskutus').click( function(){
      for (i=0; i<laskutus.length; i++){
        if ( $('#' +laskutus[i]).prop('checked') == false){
          $('#' +laskutus[i]).click();
        }
      }
    });
      
    $('#automaatti').click( function(){
      for (i=0; i<automaatti.length; i++){
        if ( $('#' +automaatti[i]).prop('checked') == false){
          $('#' +automaatti[i]).click();
        }
      }
    });
      
    $('#esihenkilo').click( function(){
      for (i=0; i<esihenkilo.length; i++){
        if ( $('#' +esihenkilo[i]).prop('checked') == false){
          $('#' +esihenkilo[i]).click();
        }
      }
    });
      
    $('#paakayttaja').click( function(){
      for (i=0; i<paakayttaja.length; i++){
        if ( $('#' +paakayttaja[i]).prop('checked') == false){
          $('#' +paakayttaja[i]).click();
        }
      }
    });
      
  }
});
//LOPPU
```
### Niteen muokkauksessa nidelistan siirto niteen muokkauksen alapuolelle

Testattu Kyytin nextillä toimivaksi. Ei välttämättä enää tarvetta, koska niteen muokkaus ohjautuu suoraan muokattavan niteen lomakkeen kohdalle. Saattaa olla kuitenkin selkeämpi.

```
/// ALKU ///
/* Niteen muokkauksessa nidelistan siirto niteen muokkauksen alapuolelle */
$( document ).ready(function() {
  if (window.location.pathname == '/cgi-bin/koha/cataloguing/additem.pl') {
    $( '#cat_additem #cataloguing_additem_itemlist' ).after( $( '#cat_additem #cataloguing_additem_itemlist #itemst_wrapper' ).parents( 'div' ).html() );
    $( '#cat_additem #cataloguing_additem_itemlist #itemst_wrapper' ).parent( 'div' ).hide();
    $( '#cat_additem #cataloguing_additem_itemlist' ).prepend( $( '#cat_additem #cataloguing_additem_itemlist>.row' ) );
    $(window).scrollTop(0);
  }
});
/// LOPPU ///
```

### Z39.50-hakuikkunan koon muuttaminen suuremmaksi

Testattu Kyytin nextillä toimivaksi.

```
/// ALKU ///

/* Muuta Z39.50-hakuikkunan koko suuremmaksi. Ikkunan koko on turhan pieni hakutuloksille. */
//Cataloging > Z39.50/SRU pop-up
 //BEGIN Resize Z39.50 window
  if (document.location.href.indexOf('z3950_search.pl')>-1) window.resizeTo((screen.width * 0.7), (screen.height * 0.8)), window.moveTo(0, 0);
  $(window).on('load resize', function(){
   $('#cat_z3950_search .col-xs-6 .rows, #cat_z3950_search #z3950_search_targets').height($(this).height() * 0.75);
   $('#cat_z3950_search .col-xs-6 .rows').css('overflow-y', 'scroll');
  });
//END

/// LOPPU ///
```

### Yläpalkin linkkien siirto oikealle

Testattu Vaskin nextillä toimivaksi. Vaatii IntranetNav-asetuksessa oleviin elementteihin intranetnav-luokan lisäämisen.

```
/// ALKU ///
/* IntranetNav linkkien siirtäminen samaan kohtaan yläpalkkia kuin aiemmissa versioissa */
$( document ).ready(function() {
  var lisatietoja = $('#toplevelmenu li:last').prev();
  var siirto = $( '.intranetnav' ).detach();
  $(lisatietoja).after(siirto);
});
/// LOPPU ///
```

Esimerkki IntranetNav-linkistä. Intranetnav-luokka tulee laittaa vain ylimmän tason li-elementteihin.

```
<li class="nav-item intranetnav"><a class="nav-link" href="https://vaski.finna.fi" target="_finna"><span class="nav-link-icon"><i class="fa-solid fa-arrow-up-right-from-square" title="Finna"></i></span><span class="nav-link-text">Finna</span></a></li>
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



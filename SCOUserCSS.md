OUTI-nextiltä SCOUserCSS-järjestelmäasetuksen sisältö:

```
/*
a#account.nav-link { display: none; }
*/

/* Piilota yläreunasta Koha-logo, kielivalinta ja Ohje */
.navbar {
	display: none;
}


/*
#opacheader {
	display: none;
}
*/

/*
.btn.btn-info.btn-sm.return{
  display: none;
}
*/


/* Ulkoasumuutokset Lainaus-boksiin */
div#sco_entry_checkout.sco_entry.col {
  max-width: 500px;
  background-color: skyblue;
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

/*
.sco_entry.col-5 h4 {
 font-size: 25px;
 color: black;
}
*/

/* Ulkoasumuutokset Palautus-boksiin */
div#sco_entry_checkin.sco_entry.col {
  max-width: 500px;
  background-color: #8fe67e;
  margin: 25px 25px 55px 55px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);

}


/* h4-otsikkotason fonttikoko ja väri (Lainaus ja Palautus -otsikot) */
.sco_entry.col h4 {
 font-size: 25px;
 color: black;
}


/* Kirjastokortin numero -laatikon leveys */
div.col-3 input#patronid {
width: 100px;
}

/* Lainaa tai uusi nide -boksin ulkoasumuutokset */
#newcheckout {
  background-color: skyblue;
  max-width: 650px;
  padding: 25px 25px 25px 25px;
  -webkit-border-radius: 10px;
-moz-border-radius: 10px;
border-radius: 10px;
-webkit-box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35); 
box-shadow: 5px 5px 7px 0px rgba(0,0,0,0.35);
}

/* Lainaa tai uusi nide -boksin otsikkotason väri ja koko */
.sco_entry h2 {
 font-size: 25px;
 color: black;
}


/* Piilota Maksut-välilehti Lainauksessa */
#account-tab {
 display: none;
}


/* Piilota Kopioi-, Tulosta- ja CSV-napit */

body#sco_main.sco button.dt-button.buttons-copy.buttons-html5, button.dt-button.buttons-csv.buttons-html5, button.dt-button.buttons-print { display: none; }
```
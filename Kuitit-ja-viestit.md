## Uudet kuitit ja viestit


### BOOKING_CANCELLATION

Tämä viesti lähetetään asiakkaalle, jos hänen käyttövarauksensa perutaan.

HTML-viesti-kohtaan täppä
```
[%- PROCESS 'html_helpers.inc' -%]
[%- USE KohaDates -%]
Dear [%- INCLUDE 'patron-title.inc' patron => booking.patron -%],<br>
<br>
We regret to inform you, that the following booking has been cancelled.<br>
<br>
Title: [%- INCLUDE 'biblio-title.inc' biblio=booking.biblio link = 0 -%]<br>
<br>
Dates: [% booking.start_date | $KohaDates %] to [% booking.end_date | $KohaDates %]<br>
<br>
Reason: [% booking.cancellation_reason | html %]<br>
<br>
Kind regards<br>
<br>
[% booking.pickup_library.branchname %]
```

### BOOKING_CONFIRMATION

Tämä viesti lähetetään asiakkaalle, kun hänen käyttövarauksensa vahvistetaan.

HTML-viesti-kohtaan täppä
```
[%- PROCESS 'html_helpers.inc' -%]
[%- USE KohaDates -%]
Dear [%- INCLUDE 'patron-title.inc' patron => booking.patron -%],<br>
<br>
Your booking of [%- INCLUDE 'biblio-title.inc' biblio=booking.biblio link = 0 -%] has been confirmed.<br>
<br>
The details are:<br>
<br>
Dates: [% booking.start_date | $KohaDates %] to [% booking.end_date | $KohaDates %]<br>
<br>
Pickup at: [% booking.pickup_library.branchname %]<br>
Kind regards<br>
<br>
[% booking.pickup_library.branchname %]
```

### BOOKING_MODIFICATION

Tämä viesti lähetetään asiakkaalle, kun hänen käyttövaraustaan on muokattu.

HTML-viesti-kohtaan täppä
```
[%- PROCESS 'html_helpers.inc' -%]
[%- USE KohaDates -%]
Dear [%- INCLUDE 'patron-title.inc' patron => booking.patron -%],<br>
<br>
Your booking of [%- INCLUDE 'biblio-title.inc' biblio=booking.biblio link = 0 -%] has been modified.<br>
<br>
The new details are:<br>
<br>
Dates: [% booking.start_date | $KohaDates %] to [% booking.end_date | $KohaDates %]<br>
<br>
Pickup at: [% booking.pickup_library.branchname %]<br>
Kind regards<br>
<br>
[% booking.pickup_library.branchname %]
```
### OAI_HARVEST_REPORT

Tämä on viesti, joka lähetetään OAI-PMH:HarvestEmailReport-järjestelmäasetukseen määritettyy osoitteeseen.

```
OAI harvest report for [% servername %]:

Endpoint: [% endpoint %]
Set: [% set %]
Data format: [% dataformat %]
Record type: [% recordtype %]

[% added %] records added
[% updated %] records updated
[% deleted %] records deleted
[% skipped %] records skipped
[% in_error %] records in error
[% total %] total
```

### SFTP_FAILURE

```
SFTP upload failed:

<<sftp_status>>
```

### SFTP_SUCCESS

```
SFTP upload succeeded
```

### TICKET_ASSIGNED

Tämä viesti lähtee käyttäjälle (henkilökuntaa), jolle kuvailutietueen virheilmoitus on vastuutettu. 

HTML-viesti-kohtaan täppä.
```
[%- PROCESS 'html_helpers.inc' -%]
[%- USE Koha -%]
Dear cataloger,<br>
[%- INCLUDE 'patron-title.inc' patron => librarian -%] has assigned the following concern with <a href='[%- Koha.Preference('staffClientBaseURL') -%]/cgi-bin/koha/catalogue/detail.pl?biblionumber=[% ticket.biblio.biblionumber %]' >[%- INCLUDE 'biblio-title.inc' biblio=ticket.biblio link = 0 -%]</a> to you<br>
<br>
[%- ticket.body -%]<br>
<br>
You can action this concern from the <a href='[%- Koha.Preference('staffClientBaseURL') -%]/cgi-bin/koha/cataloguing/concerns.pl'>concern management page</a>.
```

### TRANSFER_OWNERSHIP

Tämä viesti lähtee käyttäjälle, jolle on siirretty julkisen listan omistajuus.

HTML-viesti-kohtaan täppä
```
Dear [%- INCLUDE 'patron-title.inc' patron => owner -%],<br>
<br>
A public list, titled <em>[% shelf.shelfname | html %]</em>, has been transferred to you[% IF ( librarian ) %] by [%- INCLUDE 'patron-title.inc' patron => librarian %][% END %].<br>
<br>
[% IF old_owner %]The list was previously owned by [%- INCLUDE 'patron-title.inc' patron => old_owner -%].<br><br>[% END %]
Thank you<br>
<br>
```

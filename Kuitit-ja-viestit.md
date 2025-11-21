## Uudet kuitit ja viestit


### BOOKING_CANCELLATION

Tämä viesti lähetetään asiakkaalle, jos hänen käyttövarauksensa perutaan.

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
* OAI_HARVEST_REPORT
* SFTP_FAILURE
* SFTP_SUCCESS
* TICKET_ASSIGNED
* TRANSFER_OWNERSHIP

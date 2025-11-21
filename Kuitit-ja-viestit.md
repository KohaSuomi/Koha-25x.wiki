## Uudet kuitit ja viestit


### BOOKING_CANCELLATION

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

* BOOKING_CONFIRMATION
* BOOKING_MODIFICATION
* OAI_HARVEST_REPORT
* SFTP_FAILURE
* SFTP_SUCCESS
* TICKET_ASSIGNED
* TRANSFER_OWNERSHIP

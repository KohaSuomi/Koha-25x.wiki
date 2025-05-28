Tänne kerätään uusia ominaisuuksia, jotka ovat tulleet Kohaan edellisen versionvaihdon jälkeen.

* [Koha 24.11.00 released](https://koha-community.org/koha-24-11-00-released/)
* [Koha 24.11.01 released](https://koha-community.org/koha-24-11-01-released/)
* [Koha 24.11.02 released](https://koha-community.org/koha-24-11-02-released/)
* [Koha 24.11.03 released](https://koha-community.org/koha-24-11-03-released/)
* [Koha 24.11.04 released](https://koha-community.org/koha-24-11-04-released/)
* [Koha 24.11.05 released](https://koha-community.org/koha-24-11-05-released/)
* [Koha 25.05.00 released](https://koha-community.org/koha-25-05-00-released/)

## Hankinta

* [38010](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38010) Migrate vendors to Vue

Hankinnassa toimittajien ylläpito-sivu on muutettu toimimaan [Vuella](https://fi.wikipedia.org/wiki/Vue.js).

* [38689](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38689) EDIFACT errors should log to a staff accessible location

    Summary:
    Previously, EDIFACT import errors were only visible in server logs, making troubleshooting difficult for staff.

    Fix:
    Errors are now logged in a location accessible via the staff interface, allowing easier review and follow-up.

    Impact:
    Helps acquisitions staff and sysadmins quickly identify and resolve issues with vendor data.

Koha-Suomen EDItX-versioon lisätään ominaisuus, jolla saa hyödynnettyä tätä uutta ominaisuutta. [Tiketti koha-plugin-editx #7](https://github.com/KohaSuomi/koha-plugin-editx/issues/7)

## Arkkitehtuuri

* [38664](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38664) Tidy the whole codebase

    This is an improvement to the internals of Koha, which will not cause any changes to library workflows. Release notes for developers:

    Most of the codebase is now tidy.
    .pm, .pl, .t, .tt, .inc, .vue, and .js files are, and will continue to be, kept tidy!

    Update your ktd to get:

    The new images with a pre-commit Git hook, which will be installed at ktd startup.
    The updated QA script.
    A Prettier plugin for tidying Template Toolkit files: https://gitlab.com/koha-community/prettier-plugin-template-toolkit
    For new patches you don’t need to do anything special:

    The pre-commit hook will automatically tidy files when you commit your changes.
    The QA script will check that your commits contain tidy versions of the files.

    There are two new scripts available for developers:
    misc/devel/tidy.pl – Used to tidy files.
    misc/devel/auto_rebase.pl – Automatically attempts to rebase your patches.

## Kuvailu

* [26869](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26869) Enable batch record modification to create items on existing bibs

This allows to use the MARC modification templates in combination with the batch record modifications to add items to records already in the Koha catalog. In order to add items you have to add a 952 (MARC21) or 995 (UNIMARC) field using the templates.

* [37398](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37398) Initialize a datepicker on all date/datetime fields when adding/editing items

This enhancement adds the date picker by default to all item date and datetime fields.

* [38670](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38670) Display MARC21 773$d in record detail page

This adds 773$d – Place, publisher, and date of publication to the bibliographic record detail page in staff interface and OPAC.

* [38943](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38943) Advanced catalog editor’s macro modal isn’t wide enough

This increases the size of the advanced MARC editor’s macro modal.

## Lainaus ja palautus

* [25711](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=25711) Move ExpireReservesMaxPickUpDelayCharge to the circulation rules

This adds the option to define the charge for late hold pick-ups in the circulation rules. If no value is defined in the circulation rules, the value set in the ExpireReservesMaxPickUpDelayCharge system preference will be used.

* [38356](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38356) CheckPrevCheckout should also check current loans

If AllowMultipleIssuesOnABiblio is enabled patrons can checkout multiple items from same record but these check outs were not checked by Koha. This patch changes CheckPrevCheckout system preference functionality so that it also checks patrons current check outs and displays new confirmation message “Patron has this title currently checked out:…” so that librarians now have to confirm if item will be check out to patron.

* [39141](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39141) Add search box to checkout page

When visiting the checkouts page without having selected a patron, the page was empty. Now it shows a patron search box to help in selecting the patron.

## Tietokanta

* [30888](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30888) Add a table for deletedauthorities

This adds a new database table deletedauthorities that will keep the data of deleted authority records, similar to deletedbiblio_metadata and other related tables.

## Maksut

* [23674](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=23674) Allowing notes on all entries in patron Transactions table

This enhancement adds the ability to set notes on all actions in the transaction table on the staff interface. Staff can now add notes when applying discounts, paying individual fines, writing off individual fines, issuing a payouts, voiding payments, issuing refunds, and cancelling charges.

* [33473](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=33473) Allow to send email receipts for payments/writeoff manually instead of automatically

    Summary:
    Email receipts were previously either sent automatically for all transactions or not at all, with no manual option.

    Enhancement:
    Staff can now manually email a receipt from the payment line using the new ‘Receipt’ → ‘Email’ option.
    The system preference UseEmailReceipts has been renamed to AutomaticEmailReceipts for clarity.

    Impact:
    Provides more flexibility and control over patron communication, and improves clarity in system configuration.

* [37211](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37211) All notes in the patron account transactions table should be editable

This enhancement adds the ability to edit notes in the patron transactions table. Staff can now edit notes on lines for discounts, paying individual fines, writing off individual fines, issuing a payouts, voiding payments, issuing refunds, and cancelling charges. There is a new subpermission in updatecharge to ‘edit_notes’.

* [38457](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38457) Add additional fields support to debit types

    Summary:
    Debit types were previously limited in customization, restricting the ability to store extra metadata.

    Enhancement:
    Additional fields can now be configured for debit types, allowing storage of custom financial codes or reporting data.

    Impact:
    Improves flexibility for libraries with advanced accounting or reporting requirements.

* [39177](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39177) Add additional fields support to credit types

    Summary:
    Credit types lacked support for custom data, limiting financial tracking options.

    Enhancement:
    Additional fields can now be added to credit type configurations to store extra metadata such as reporting codes.

    Impact:
    Enables better integration with external financial systems or internal reporting needs.

## Varaukset

* [20747](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=20747) Allow LocalHoldsPriority to fill by hierarchical groups system rather than individual library

This enhancement adds the ability to set the “LocalHoldsPriority” system preference to more options:
–Give Library (current behavior when on)
–Give Library and Group
–Give Library Group
–Don't give (current behavior when off).
The system preference will be updated in existing installations to match with the new options based on current settings.
Note: The holds queue needs to be rebuilt after changing the preference to update items that have already been targeted by the queue

* [35560](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35560) Use the REST API for holds history

This enhancement to a patron’s hold history section in the staff interface:
– Uses the REST API to generate the holds history page.>
– Separates the holds history into two tables: “Current holds” and “Past holds”.
– Adds filters for each table, such as Show all, Pending, Waiting, Fulfilled.

* [37860](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37860) Holds awaiting pickup table should include the patron main contact method

This adds the main contact method recorded in the user’s account to the table of holds awaiting pick-up.

## Käännökset

* [38727](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38727) Improve the translatability of the patron categories administration page

This improves the translatability of the hint text for these fields on the patron categories form (Administration > Patrons and administration > Patron categories):
– Block expired patron OPAC actions
– Exclude from local holds priority
– Checkout charge limit
– Guarantees checkout charge limit
– Guarantors with guarantees checkout charge limit

## Kaukolainat

* [38441](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38441) Allow for an ILL history check workflow stage

    Adds a workflow stage that performs a check on whether an ILL request that is about to be placed has already been placed in the past.

    This feature is enabled using the new ILLHistoryCheck system preference.

* [30200](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30200) Add customizable tabs to interlibrary loan requests list

This enhancement adds system preference ILLRequestsTabs. The preference can be configured to show tabs that can optionally group multiple statuses together in the ILL requests table. Additionally, multiple statuses can be filtered on when filtering the ill request table.
Tab format example:
– name: New
status:
– NEW
– name: Requested or reverted
status:
– REQ
– REQREV
– name: Queued
status:
– QUEUED
– name: Empty
status:
– NONEXISTENT

* [38669](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38669) Staff interface: Automatic backend screen should provide option to go back to form

This enhancement adds a “Return to form” link on the confirm backend page, so that the request details can be updated (for example, to fix a failure reason in the backend availability check).

* [38685](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38685) ILL pages have incomplete breadcrumbs

## Listat

* [38302](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38302) Inconsistent delete confirmation dialog for “Delete list” buttons

This enhancement adds a confirmation step when deleting a list from the “Your lists” and “Public lists” tabs in the staff interface. Previously, you were not asked to confirm the list deletion. This also makes it consistent with deleting a list from its contents page, where you are asked to confirm the list deletion.

* [39238](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39238) Add links toward private lists in bibliographic record detail page in staff interface

With this change the users can see links to their own private lists on the bibliographic record detail page in the staff interface.

## MARC-tietueet

* [38180](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38180) Don’t show label if 520 ind1=8 (MARC21)

This patch fixes the logic in the MARC21 XSLT files to not show a label on the 520 field if the first indicator is set to 8.

* [38873](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38873) Update MARC21 default framework to Update 39 (December 2024)

## Viestit

* [30300](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30300) Add patron expiration email to patron messaging preferences

    This adds the option to set the patron account expiration notice in the patron account’s messaging preference.

    If the MembershipExpiryDaysNotice system preference is in use, the patron account expiration notice will be activated automatically on update for all existing patron accounts.

* [30301](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=30301) Add an option to specify the patron expiration notices as mandatory by patron category

This allows to configure by patron category if a user is allowed to opt-out of the patron account expiration notice. If the noticed is enforced, the patron can only pick between the available message transport options, but not deactivate the notice entirely.

* [32211](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32211) Update sample (PRE)DUE notices to use Template Toolkit syntax

* [32216](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32216) Send MEMBERSHIP_EXPIRY notice as print

This enhancement adds print notice functionality to the membership_expiry.pl script, by adding both conditional and and forced modes.When passing only –confirm, the script will check the patron’s record for an email address.If one is found, an email notice is generated. If one is not, a print notice is used instead.By adding a -p flag, print notices will be generated, even if an email address is present.

* [36109](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36109) Port default ODUE notice to Template Toolkit syntax

* [36110](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36110) Port default OVERDUES_SLIP to Template Toolkit syntax

This enhancement replaces the default OVERDUES_SLIP syntax, converting it from Koha’s bespoke syntax to the more standard Template Toolkit syntax.

* [36112](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36112) Port default CHECKOUT_NOTE notice to Template Toolkit syntax

* [36256](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36256) Port default MEMBERSHIP_EXPIRY notice to Template Toolkit syntax

* [37989](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37989) Allow Template Toolkit for PROBLEM_REPORT notice

This makes it possible to use Template Toolkit syntax for the PROBLEM_REPORT notice linked to cataloguing concerns feature.

* [38087](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38087) Ship a default print template for the welcome notice

* [38095](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38095) Custom patron messages should have access to information about the logged-in library they were sent from

This enhancement allows branch information to be included in predefined notices templates for the Patrons (custom message) module, which defines notices that can be sent to patrons by clicking the “Add Message” button on the patron account. These notices can now use the branch tag to access information about the branch the staff member is logged into at the time they send the message. For example: [% branch.branchname %] – the logged-in branch’s name, [% branch.branchaddress1 %] – the logged-in branch’s address, etc.

* [38758](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38758) Make formatting date and datetime fields in notices a bit shorter/easier

This enhancement adds an easier way to format dates in notices, and minimise potential errors – strftime. It can be used for both date and date time fields, and is locale friendly.Examples:
– Date field: [% borrower.dateexpiry.strftime(‘%d-%m-%y’) %]
– Date and time field: [% borrower.lastseen.strftime(“%d-%m-%y %H:%M”) %]
– Locale: [% borrower.dateexpiry.strftime(“%d %B %Y”, “nl_NL”) %]







Tänne kerätään uusia ominaisuuksia ja korjauksia, jotka ovat tulleet Kohaan edellisen versionvaihdon jälkeen.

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

* [38411](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38411) When adding multiple items on receive, mandatory fields are not checked (25.05.00)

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

## Asiakkaat

* [25947](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=25947) Improve locked account message in brief patron info in staff interface

* [26744](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=26744) Log changes to extended patron attributes

The enhancements allows for the logging of patron attribute types when adding, removing, or updating them in a patron record.

* [35635](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35635) Expand patron attribute type mandatory field to allow different settings for OPAC and staff interface

This enhancement expands the patron attribute type “Mandatory” field, allowing for different configurations for the OPAC and the staff interface.

* [38532](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38532) Show both credits and debits on checkouts and details tabs in staff

This fixes the patron check out and details pages. They now show both charges and credits, for example:
– Charges: Patron has outstanding charges of 10.00.
– Credits: Patron has outstanding credits of 35.00
Previously, the pages only listed the charges – which could be misleading.

* [39452](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39452) Log cardnumber changes as distinct action within borrower logs

* [39579](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39579) Add ability to restrict patron date of birth on self registration

This new feature adds a new system preference PatronSelfRegistrationAgeRestriction to restrict the maximum age of patrons self registering.

## Raportit

* [32034](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=32034) Library branch transfers should be in the action logs

* [37050](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37050) Add select2 to SQL report multi select

When writing SQL reports with SQL runtime parameters for selecting multiple items from a list, this is now easier with a Select2-style pull-down that allows for searching and displays choices as a list with ‘x’ for easy removal of previous selections.

## Tiedonhaku

* [36729](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36729) Add publisher/distributor number (MARC21 028$a) to standard identifier search index

This enhancement adds 028$a (MARC21 – Publisher or distributor number) to the standard number (standard-identifier) search index, searchable using the Advanced search > Standard number (in the staff interface and OPAC).

Note: This change only affects new installations, or when resetting mappings. To update existing installations, either manually make the change and reindex, or reset the mappings and reindex. It may also require updating your bibliographic frameworks.

* [38694](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38694) Boost exact title matches in Elasticsearch

## Kausijulkaisut

* [35152](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35152) Convert RoutingListNote system preference to additional contents

This enhancement converts the RoutingListNote system preference to an HTML customization, making it possible to have language- and library-specific content.

NOTE: This removes the default content that was previously used in the RoutingListNote system preference. The RoutingSerials system preference was updated to mention the RoutingListNote HTML customization option.

* [37094](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37094) Improve layout of serial claims page

## Virkailijaliittymä

* [15461](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=15461) Add shelving location to holdings table as a separate column

* [35154](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=35154) Convert StaffLoginInstructions system preference to additional contents

This enhancement moves the StaffLoginInstructions system preference into HTML customizations, making it possible to have language-specific content.

* [36275](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=36275) The displayed values for ‘client ID’ and ‘secret’ need copy to clipboard buttons when managing API keys in patron accounts

This enhancement adds copy buttons to the API keys in patron accounts to make it clear and easy to copy the values correctly. There is now a tooltip to indicate a successful copy.

* [38116](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38116) Patrons search description should be built from DT’s search settings

This enhancement improves the search description (or criteria) shown above the patrons page search results table.It now displays the additional search criteria entered in the global search filter and column filters, for example:Patrons found for: Anywhere: eStandard starting with ‘a’Library=Franklin

* [38521](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38521) Add classes to reports homepage

This enhancement adds CSS classes to each of the main sections on the reports home page:
– Reports dictionary: rep_dictionary *
– Statistics wizards: rep_wizards
– Report plugins: rep_plugins
– Top lists: rep_top
– Inactive: rep_inactive
– Other: rep_other

This change also corrects the heading level for reports dictionary to an H2 (from an H5), to correctly reflect the page structure.

* [38662](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38662) Additional fields admin page hard to read

This enhancement to the Administration > Additional parameters > Additional fields page makes it easier to read. The tables are now grouped and listed alphabetically by module and table name, instead of alphabetically by database table name.

* [38663](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38663) Add additional fields to libraries

This enhancement lets you add additional fields to libraries (Koha administration > Additional parameters > Additional fields ).

* [38790](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38790) Add HTML classes to item information fields for a record – item page (moredetail.pl)

This enhancement adds CSS classes to each field on the record’s item page. This makes it easier to customize the page, for example, hiding the “Paid for?” field.
Field name: class name
Record information:
– Biblionumber: biblionumber
– Item type: itemtype
– Rental charge: rentalcharge
– Daily rental charge: rentlcharge_daily
– Hourly rental charge: rentalcharge_hourly
– ISBN: isbn
– Publication details: publication_details
– Volume: volume
– Physical details: physical_details
– Notes: biblio_note
– No. of items: item_count
Item information:
– Home library: homebranch
– Item type: itype
– Collection: ccode
– Item call number: itemcallnumber
– Copy number: copynumber
– Shelving location: location
– Replacement price: replacementprice
– Materials specified: materials
Statuses:
– Current library: holdingbranch
– Current renewals: renewals_count
– Lost status: lost
– Damaged status: damaged
– Withdrawn status: withdrawn
Priority:
– Exclude from local holds priority: local_holds_priority
– Bookable: bookable
History:
– Order date: order_info
– Accession date: dateaccessioned
– Invoice number: invoice
– Total checkouts: issues
– Last seen: datelastseen
– Last borrowed: datelastborrowed
– Last borrower: previous_borrowers
– Paid for?: paidfor
– Serial enumeration: enumchron
– Public note: itemnotes
– Non-public note: itemnotes_nonpublic

* [38994](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=38994) Add class attributes to the circulation homepage to ease customization

* [39099](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39099) Use select2 to select library limitations in item types, patron categories, and authorized values

This improves the selection of the values for the ‘Libraries limitation’ field when adding and editing:

- item types
- patron categories
- authorized value categories

Instead of selecting multiple values from a drop-down list using the Ctrl key, you can either select or start typing the value, select or press enter, then repeat to select additional values.

## Ylläpito

## Sivupohjat

* [7508](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=7508) Collapsable items on items tab

This enhancement to the staff interface bibliographic record items detail tab:

Adds a sidebar sub-menu showing barcodes (or item numbers) so that staff can jump directly to an item. (The sub-menu uses a scrollbar if the record has around 15 or more items.)
Makes each item on the page collapsible, so item details are hidden when clicking the item header.

Note: The heading for each item is “Barcode …”. For an item without a barcode, the heading is “Item number …”.

Technical changes:

JavaScript code moved from the authority and MARC editors into the global JavaScript file. This is the code that helps you jump to a specific part of a page.
staff-global.scss modified to improve the readability of the sidebar sub-menu and removes CSS which was specific to the system preferences page. This makes the sub-menus on the item details and system preferences pages consistent with each other.

* [39305](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39305) About page must warn if Plack is not running (25.05.00)

## Työkalut

* [18657](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=18657) Inventory tool should display more statuses/problems

This enhancement adds two new checkboxes to the inventory tool. One will show lost items and the other will show items without a problem when barcodes aren’t compared.

* [37360](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=37360) Add ‘protected status’ as one of the things that can be updated via batch patron modification

This enhancement to the batch patron modification tool allows superlibrarians to batch update the protected status setting for patrons, instead of having to change each patron individually. The edit patrons form now includes the “Protected” field. (The protected status option for patrons was added in Koha 23.11.

* [39628](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39628) Display ‘diff’ in action logs

Adds a “diff” column to the action logs viewer. This column will display the old (O) and new (N) values of the fields that were changed, for modules that store that information.

* [39848](https://bugs.koha-community.org/bugzilla3/show_bug.cgi?id=39848) Users without edit_catalogue permission can delete the record if no items remain from the batch item deletion tool (25.05.00)

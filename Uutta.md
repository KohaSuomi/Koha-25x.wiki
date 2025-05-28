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
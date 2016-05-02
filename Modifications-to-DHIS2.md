## Add 2 new periods to the pivot tables periods list

Adds periods MONTHS_THIS_YEAR and QUARTERS_THIS_YEAR to tab "Periods":

2.22: https://github.com/EyeSeeTea/dhis2/issues/2
2.23: https://github.com/EyeSeeTea/dhis2/issues/13

Notes:

* It uses the already existing periods in the API. Note that months/quarters in the future are also shown

## Add optional column *cumulative totals*

Adds new option *cumulative totals*

2.22: https://github.com/EyeSeeTea/dhis2/issues/3
2.23: https://github.com/EyeSeeTea/dhis2/issues/13

Notes: 

* For now this option is not saved on the DB, so it only applies to the current session.

## Add background color to legends

Adds a new color selector at dhis2-gid -> Legends for the background color. Use this color in web-pivot on table render.

2.22: https://github.com/EyeSeeTea/dhis2/issues/4
2.23: https://github.com/EyeSeeTea/dhis2/issues/13

Notes:

* Legends are in fact Map Legends, even though they are later used in web-pivot as font color.
* Issue reported upstream: https://github.com/dhis2/d2-analysis/issues/2
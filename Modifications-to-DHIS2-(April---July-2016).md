## Add 4 new periods to dhis-web-pivot 

Adds periods WEEKS_THIS_YEAR, MONTHS_THIS_YEAR, BIMONTHS_THIS_YEAR, QUARTERS_THIS_YEAR to tab *Periods*.

[dhis-api](https://www.dhis2.org/download/apidocs/org/hisp/dhis/period/RelativePeriods.html) already implements those four **_this_year* periods, so we only need to modify the Javascript part. The [web-pivot](https://github.com/EyeSeeTea/dhis2-pivot/) is a separated webapp and depends upon another package: [dhis-d2-analysis](https://github.com/EyeSeeTea/d2-analysis). Translations have been added in `dhis-web-pivot/i18n`, but the list of periods are located in `dhis-d2-analysis`.

Note that the default behaviour of the API is to return values for the future (zeros), not -as one would expect- to return values to the present day. 

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis2-web-pivot-periods.png)

## Add 4 new periods to dhis-web-visualizer

The dhis-web-visualizer webapp is part of dhis-2.23 (`dhis-2/dhis-web/dhis-web-apps/src/main/webapp/dhis-web-visualizer`). The modification is very similar to the changes applied to dhis-web-pivot: `i18n/*.properties` and `scripts/app.js`.

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis2-web-visualizer-periods.png)

## Add optional column *cumulative totals*

Add new options *row cumulative totals* and *column cumulative totals*. Those values are persisted.

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-pivot-cumulative-options.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-pivot-cumulative-show.png)

## Add background color to map-legends

Adds a new colour selector at dhis2-gis -> Legends for the background colour. 

Now this new colour is used in web pivot to render the background of a cell.

Notes:

* "Legends" are in fact "Map-legends", even though they are later used in web-pivot as font color.
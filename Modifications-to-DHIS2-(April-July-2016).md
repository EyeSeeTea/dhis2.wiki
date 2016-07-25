## Add new periods to dhis-web-pivot 

Adds periods WEEKS_THIS_YEAR, MONTHS_THIS_YEAR, BIMONTHS_THIS_YEAR, QUARTERS_THIS_YEAR to tab *Periods*.

[dhis-api](https://www.dhis2.org/download/apidocs/org/hisp/dhis/period/RelativePeriods.html) already implements two of those **_this_year* periods (MONTHS_THIS_YEAR, QUARTER_THIS_YEAR), but it was necessary to implement WEEKS_THIS_YEAR and BIMONTHS_THIS_YEAR.

We also need to change some webapps. The [web-pivot](https://github.com/EyeSeeTea/dhis2-pivot/) is a separated webapp and depends upon [dhis-d2-analysis](https://github.com/EyeSeeTea/d2-analysis). Translations are located at `dhis-web-pivot/i18n`, but the list of periods is located in `dhis-d2-analysis`.

Note that the default behaviour of the API is to return values for the future (zeros), not -as one would expect- to return values to the present day. 

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis2-web-pivot-periods.png)

## Add 4 new periods to dhis-web-visualizer

The dhis-web-visualizer webapp is part of dhis-2.23 (`dhis-2/dhis-web/dhis-web-apps/src/main/webapp/dhis-web-visualizer`). The modification is very similar to the changes applied to dhis-web-pivot: `i18n/*.properties` and `scripts/app.js`.

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis2-web-visualizer-periods.png)

## Add options *row/column cumulative totals* to web-pivot

Add new options *row cumulative totals* and *column cumulative totals*. Those values are persisted (reporttable.reporttable and reporttable.rowcumulativetotals)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-pivot-cumulative-options.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-pivot-cumulative-show.png)

## Add background colour to map-legends (dhis-gis, dhis-web-pivot)

Adds a new colour selector at dhis2-gis -> Legends for the background colour. 

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-gis-background-option.png.png)

Now this new colour is used in web pivot to render the background of a cell in web-pivot.

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-pivot-select-legend-set.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-pivot-render-table-with-background.png)

Notes that "Legends" are in fact "map legends", even though they are later used in other apps as web-pivot or web-visualizer.

## Support attribute-option-combo in data elements.

Currently, you can reference a data-element in in indicator with that syntax:

* `#{el-uid}`

You can also filter data elements that have a certain category-option-combo:

* `#{el-uid.category-option-combo-uid}`

The changes applied allow now you to further filter by the attribute option combo associated with the dataset:

* `#{el-uid.category-option-combo-uid.attribute-option-combo-uid}`

* There were two ways to implement this, either create a new operand that had those 3 fields or reuse `DataElementOperand.java` adding the new field (`attributeOptionCombo`). For simplicity we have taken the second option. 

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-maintenance-dataset.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-dataentry.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-indicator.png)
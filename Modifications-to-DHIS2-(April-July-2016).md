## Add new periods to dhis-web-pivot 

Four new periods have been added to the tab *periods* of web-pivot: WEEKS_THIS_YEAR, MONTHS_THIS_YEAR, BIMONTHS_THIS_YEAR, QUARTERS_THIS_YEAR.

[dhis](https://www.dhis2.org/download/apidocs/org/hisp/dhis/period/RelativePeriods.html) already implemented MONTHS_THIS_YEAR and QUARTER_THIS_YEAR in the API, so it was necessary to add to implement the other two.

In the client side, [web-pivot](https://github.com/EyeSeeTea/dhis2-pivot/) and [dhis-d2-analysis](https://github.com/EyeSeeTea/d2-analysis) were modified to add the new periods. Translations are located at `dhis-web-pivot/i18n`, and the checkboxes are located in `dhis-d2-analysis`.

Note that the default behaviour of the API is to return values for the future (zeros, if not present), not -as one would expect- to show only values to the present day. 

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis2-web-pivot-periods.png)

## Add new periods to dhis-web-visualizer

The webapp `dhis-web-visualizer`is part of dhis-2.23 (`dhis-2/dhis-web/dhis-web-apps/src/main/webapp/dhis-web-visualizer`). The modification required is very similar to the changes we applied to dhis-web-pivot: translations (`i18n/*.properties`) and adding the checkboxes (`scripts/app.js`).

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis2-web-visualizer-periods.png)

## Add options *row/column cumulative totals* to web-pivot

The new options are *row cumulative totals* and *column cumulative totals*. Those values must be persisted (`reporttable.reporttable[boolean]` and `reporttable.rowcumulativetotals[boolean]`), so we added them to the API.

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-pivot-cumulative-options.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-pivot-cumulative-show.png)

## Add options *cumulative totals* to web-pivot

Added option `chart.cumulative[boolean]` to the API. Added option to client: "Show cumulative values". Now all Y-dimensions are rendered showing cumulative values.

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-visualizer-new-option.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-visualizer-cumulative.png)

## Add background colour to web-pivot

The legends are in fact map-legend (dhis-gis). We first added this new field to the api: `legend.bgcolor[boolean]`, added the field to the JS code of dhis-gis and finally use it to render the table in web-pivot.

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-gis-background-option.png.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-pivot-select-legend-set.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-pivot-render-table-with-background.png)

## Support attribute-option-combo in data elements varaibles.

Currently, you can reference data-element values in a indicator using this syntax:

* `#{el-uid}`

You can also filter data elements that have a certain *category-option-combo*:

* `#{el-uid.category-option-combo-uid}`

The changes applied allow now you to further filter by the *attribute-option-combo* associated with that dataset:

* `#{el-uid.category-option-combo-uid.attribute-option-combo-uid}`

* There were two ways of implementing this: 1) create a new operand that had those 3 fields, or 2) reuse the class `DataElementOperand.java` (which encapsulates element/category-option-combo) adding this new field (`attributeOptionCombo`). For simplicity we have taken the second option (so this option is optional).

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-maintenance-dataset.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-web-dataentry.png)

![](https://raw.githubusercontent.com/wiki/EyeSeeTea/dhis2/images/dhis-indicator.png)
The popup filters in use by the filter toolbar can also be used as stand-alone simple filters and pickers. 
The scope _svyPopupFilter_ provides UX patterns with a variety of PopUp/Dialog pickers such as _dates range_ picker, _number range_  picker and _multi-select_ picker. 

The module provides out-of-the-box implementation templates for the PopUp/Dialog pickers, but is also extensible to allow for other UI types and templates.

They simple filters are meant to be used as pickers for filtering whether the toolbar filter is not applicable; while the toolbar filter is great used in conjunction with the NG Grid, there can be several scenario where an NG Grid is not available to configure your filter toolbar; you would still like to use advanced filtering pattern for your data, a common use case is to filter data in charts or in other grids types than NG Grid.
Other possible use cases for the simple filters are stand-alone pickers to be used in your form (.e.g pick arrival and return date of a route).

## Available Templates

### Date Range

Pick a range of dates between, before or after the selected date/s; it returns respectively the selected value/s as:
* [dateFrom, dateTo]
* [beforeDate]
* [afterDate]

![Date Range](https://content.screencast.com/users/paronne/folders/Jing/media/8b5a301a-4e61-4275-9dce-bb293a95333b/2019-12-31_1252.png)

### Number Range

Pick a range of Number between, smaller or greater than the selected value/s; it returns respectively the selected value/s as:
* [minValue, maxValue]
* [maxValue]
* [minValue]

![Number Range](https://content.screencast.com/users/paronne/folders/Jing/media/5e40ff5b-3bdf-4224-ad94-9874b648989b/2019-12-31_1301.png)

### Tags

Pick a list of free-text tags; the entered tags are returned as an array of String values,

![Tags](https://content.screencast.com/users/paronne/folders/Jing/media/233df1d5-d554-48da-8e76-de6754b090a6/2019-12-31_1300.png)

### Multi Select

Pick a list of multiple options; the selected values are returned as an array.
The Multi Select picker is based on the [svyLookup](https://github.com/Servoy/svyLookup/wiki) module.

![Multi Select](https://content.screencast.com/users/paronne/folders/Jing/media/8cfecec0-152a-4af6-92d1-0dbed937b5c3/2019-12-31_1300.png)

## Quick Start

It takes just a few lines of code to configure and show a filter picker. The selected record can be handled in a callback.
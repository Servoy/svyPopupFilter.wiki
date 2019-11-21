## Overview

**Table of Contents**

* [Quick Start](#quick-start)
  - [Grid Setup](#grid-setup)
  - [Init Toolbar Object](#init-toolbar-object)
* [Free Search](#free-searcn)
  - [Free Search Usage](#free-search-usage)
  - [Free Search Custom Configuration](#free-search-custom-configuration)
* [Persist Toolbar State](#persist-toolbar-state)
* [Events](#events)
* [Custom Templates](#custom-templates)
* [Custom Filters](#custom-filters)

The svyPopupFilter module provides UX patterns for table filters and other generic filter lookups.
It can be used in combination with the latest NG Data Grid component providing built-in filter capabilities.

This module provides out-of-the-box poup filters and a toolbar implementation, but is also extensible to allow for other UI types and UX patterns.

## Example

![Example Toolbar Filter](https://content.screencast.com/users/paronne/folders/Jing/media/87d054f0-f8c2-4c6c-a022-4ef820cb909d/2019-11-21_1137.png)

# Quick Start

It takes just a few components and few lines of code to configure a robust toolbar filter for an NG Grid table.
You should add into your form the following elements:
* A Data Grid component from the NG Grids Package; The filter toolbar will rely on the columns configuration of the grid.
* A List Component from the Custom Render Components Package; Will be used by the filter toolbar to render the active filters.
* A clickable element used to show the filters picker when clicked (e.g. a clickable icon)
* (Optional) a textbox to enhance the toolbar filter with a free search.

![Form Setup](https://content.screencast.com/users/paronne/folders/Jing/media/3ed5a624-4261-4617-8d34-629cbcb02ae5/2019-11-21_1147.png)

### Grid Setup

The available filters in toolbar depends on the configuration of the columns in the Data Grid. Every visible column in grid having a dataprovider and the property _filterType_ set to TEXT, DATE or NUMBER will be available in the filters toolbar. Each filterType will have it's specific UX. If the column has filterType=TEXT and has also a valuelist property, it's filter will a Multi Select list.

Note: the column dataprovider must be an existing column in the datasource or in a related datasource. Cannot be a calculation or an aggregation.

![Grid Column Setup](https://content.screencast.com/users/paronne/folders/Jing/media/41d4067a-db44-4007-ae3a-3b6f928fd0bc/2019-11-21_1229.png)

### Init Toolbar Object

Finally write few lines of code to init the toolbar filter.
Create a form variable to hold the toolbarFilter object; init the toolbarFilter object at the onLoad of your form;
show the filter picker from any event of your convenience to let the user activate any filter; propagate the click event from the List Component used to render the active filter to the toolbarFilter object to let it do it's magic.
Optionally combine the toolbar filter with a free input search.

```
// Create a form variable to hold the toolbarFilter object
/** @type {scopes.svyToolbarFilter.ListComponentFilterRender} */
var toolbarFilter;

// init the toolbarFilter object at the onLoad
function onLoad(event) {
	toolbarFilter = new scopes.svyToolbarFilter.ListComponentFilterRenderer(elements.listcomponent, elements.table);
}

// action to show the filter picker; trigger it from any UI element of your choice (.e.g filter icon)
function onActionPickFilter(event) {
	toolbarFilter.showPopupFilterPicker(elements[event.getElementName()])
}

// action to show a specific filter popup. The onClick event of the ListComponent
function onListComponentClick(entry, index, dataTarget, event) {
        // propagate the onClick event into the toolbarFilter object to show the filter popup
	toolbarFilter.onClick(entry, index, dataTarget, event);
}

// combine the toolbar filter with a free searchbox
function onActionSearch(event) {
	toolbarFilter.setSearchText(searchText);
	toolbarFilter.search();
}
```

# Free Search

As described in the [Quick Start](#quick-start), the filter toolbar can be combined with a free input search.
The free search will run against all visible columns of the grid having a dataprovider or a related dataprovider.
The free search is based on the Servoy's [svySearch](https://github.com/Servoy/svySearch/wiki); 

**Example**
```
john -smith   // matches "John Doe" and "Suxy Johnson" but not "John Smith"
+john         // matches "John Doe", but not "Suzy Johnson"
freight:>100  // matches any freight greater than $100
freight:>=100 // matches any freight greater or equal to $100
order-date:<01-01-1997  // matches any date less than 01-01-1997
order-date:<=01-01-1997  // matches any date less than or equal to 01-01-1997
order-date:01-01-1997...12-31-1997  // matches any date during the year of 1997
```

### Free Search Usage

The toolbar filter object will create a simple search using as search providers the dataproviders of the visible columns (by design) in the grid component. 
The [alias](https://github.com/Servoy/svySearch/wiki#aliases) will be based on the headerTitle, if any, otherwise is defaulted to the dataprovider name; white spaces will be removed from the alias name.
**Example**: a column with headerTitle "Order Date" will have alias "orderdate"

All columns (except for dataprovider of type Date) are defaulted to impliedsearch = true; for columns with a valuelist  [substitutions](https://github.com/Servoy/svySearch/wiki#substitutions) are generated based on the valuelist displaValue/realValue (except for valuelist based on related tables or global methods).

```
        // run a free search across all columns
	toolbarFilter.setSearchText(searchText);
	toolbarFilter.search();
```

### Free Search Custom Configuration

The toolbar filter offers programmable API allowing customization of the Free Search behavior; for instance is possible to configure the dateFormat to be used in search or add new search providers which are not available in the grid design

```
	var simpleSearch = toolbarFilter.getSimpleSearch();
	// set date format to be used in free search
	simpleSearch.setDateFormat("dd/MM/yyyy");
	// add a search provider not available in grid
	simpleSearch.addSearchProvider("orders_to_customers.customerid", "customerid", false);
```

Is also possible to customize the behavior of any searchProvider tied to a grid column

```
	// change column 3 to explicit search
	var column = elements.table.getColumn(3);
        toolbarFilter.getSearchProvider(column).setImpliedSearch(false);
```
# Persist Toolbar State

A common feature request is to store the active filters per user. 
The toolbar state can be persisted into a serializable JSON object and can be restored any moment using the toolbar object API.

```
	// persist the filter state
	var filtersState = toolbarFilter.getToolbarFiltersState();
	var key = controller.getName() + "." + elements.table.getName();
	application.setUserProperty(key, JSON.stringify(filtersState));


	// restore the filter state
	var filtersState = application.getUserProperty(key)
	// get the filter state as a JSON
	var key = controller.getName() + "." + elements.table.getName();
	toolbarFilter.restoreToolbarFiltersState(JSON.parse(filterState));
```

# Events

You can subscribe to the following toolbar object events:

### onFilterApplyEvent

This event is triggered any time a filter is applied

### onSearchCommand

# Custom Templates

# Custom Filters
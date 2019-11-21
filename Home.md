## Overview

The svyPopupFilter module provides UX patterns for table filters and other generic filter lookups.
It can be used in combination with the latest NG Data Grid component providing built-in filter capabilities.

This module provides out-of-the-box poup filters and a toolbar implementation, but is also extensible to allow for other UI types and UX patterns.


## Example

![Example Toolbar Filter](https://content.screencast.com/users/paronne/folders/Jing/media/87d054f0-f8c2-4c6c-a022-4ef820cb909d/2019-11-21_1137.png)

## Quick Start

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
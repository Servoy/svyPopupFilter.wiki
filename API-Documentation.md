## Classes

<dl>
<dt><a href="#ListComponentFilterRenderer">ListComponentFilterRenderer</a> ⇐ <code><a href="#new_AbstractToolbarFilterUX_new">AbstractToolbarFilterUX</a></code></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#FILTER_TYPES">FILTER_TYPES</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><del><a href="#applyFilters">applyFilters(filters, foundset)</a> ⇒ <code>QBSelect</code></del></dt>
<dd></dd>
<dt><del><a href="#clearFilters">clearFilters(foundset)</a></del></dt>
<dd></dd>
<dt><a href="#createFilterToolbar">createFilterToolbar(listComponent, table)</a> ⇐ <code><a href="#new_AbstractToolbarFilterUX_new">AbstractToolbarFilterUX</a></code></dt>
<dd><p>Creates a filter toolbar implementation using the custom list from the custom-rendered-components package.<br><br></p>
<p>This implementation expects an NG &quot;Data Grid&quot; table component and a &quot;Custom List&quot; component.<br><br></p>
<p>The filters offered from this implementation are generated from the table provided as follows:</p>
<ul><li>any column with its <code>filterType</code> property set to TEXT will be offered as a token popup, allowing the user to enter any number of Strings to match</li>
<li>any column with its <code>filterType</code> property set to TEXT and the <code>valuelist</code> will be offered as a lookup where the user can search for and select any number of values</li>
<li>any column with its <code>filterType</code> property set to NUMBER will be offered as a number filter with a number of operators</li>
<li>any column with its <code>filterType</code> property set to DATE will be offered as a date filter with a number of operators</li></ul>

<p>You should create a toolbar filter instance at the onLoad of your form and assign it to a form variable.</p>
<p>Make sure to re-direct the onClick event of the &quot;List Component&quot; to the toolbar.onClick(entry, index, dataTarget, event);</p>
</dd>
<dt><del><a href="#getPopupUIFormRendered">getPopupUIFormRendered()</a> ⇒ <code>PopupRendererForms</code></del></dt>
<dd></dd>
<dt><a href="#setPopupRendererForm">setPopupRendererForm(formType, form)</a></dt>
<dd></dd>
</dl>

<a name="ListComponentFilterRenderer"></a>

## ListComponentFilterRenderer ⇐ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
**Extends**: [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)  
**this**: <code>{ListComponentFilterRenderer}</code>  


* [ListComponentFilterRenderer](#ListComponentFilterRenderer) ⇐ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [._clearGridFilters()](#AbstractToolbarFilterUX+_clearGridFilters) ⇒ <code>Boolean</code>
    * [.addGridFilter(column)](#ListComponentFilterRenderer+addGridFilter)
    * [.applyFilters()](#AbstractToolbarFilterUX+applyFilters)
    * [.clearGridFilters()](#AbstractToolbarFilterUX+clearGridFilters) ⇒ <code>Boolean</code>
    * [.getColumn(dataprovider)](#AbstractToolbarFilterUX+getColumn) ⇒ <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code>
    * [.getDataProvider(entry)](#ListComponentFilterRenderer+getDataProvider) ⇒ <code>String</code>
    * [.getElement()](#AbstractToolbarFilterUX+getElement) ⇒ <code>RuntimeComponent</code>
    * [.getFilter(column)](#AbstractToolbarFilterUX+getFilter)
    * [.getFilterTagIndex(column)](#ListComponentFilterRenderer+getFilterTagIndex) ⇒ <code>Number</code>
    * [.getOrCreateToolbarFilter(column)](#AbstractToolbarFilterUX+getOrCreateToolbarFilter)
    * [.getQuery()](#AbstractToolbarFilterUX+getQuery) ⇒ <code>QBSelect</code>
    * [.getRenderTemplate()](#ListComponentFilterRenderer+getRenderTemplate) ⇒ <code>String</code>
    * [.getSearchProvider(column)](#AbstractToolbarFilterUX+getSearchProvider) ⇒ <code>scopes.svySearch.SearchProvider</code>
    * [.getSearchText()](#AbstractToolbarFilterUX+getSearchText) ⇒ <code>String</code>
    * [.getSimpleSearch()](#AbstractToolbarFilterUX+getSimpleSearch) ⇒ <code>scopes.svySearch.SimpleSearch</code>
    * [.getToolbarFiltersState()](#AbstractToolbarFilterUX+getToolbarFiltersState) ⇒ <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code>
    * [.hasActiveFilter(column)](#ListComponentFilterRenderer+hasActiveFilter) ⇒ <code>Boolean</code>
    * [.hasFilters()](#AbstractToolbarFilterUX+hasFilters) ⇒ <code>Boolean</code>
    * [.onClick(entry, index, dataTarget, event)](#ListComponentFilterRenderer+onClick)
    * [.onFilterApply(values, operator, filter, [forceApply])](#AbstractToolbarFilterUX+onFilterApply)
    * [.removeGridFilter(column)](#ListComponentFilterRenderer+removeGridFilter)
    * [.restoreToolbarFiltersState(jsonState)](#AbstractToolbarFilterUX+restoreToolbarFiltersState)
    * [.search([searchText])](#AbstractToolbarFilterUX+search)
    * [.setAutoApplyFilters(autoApply)](#AbstractToolbarFilterUX+setAutoApplyFilters) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setFilterValue(column, values, operator)](#AbstractToolbarFilterUX+setFilterValue)
    * [.setOnFilterAddedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterAddedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterApplyCallback(callback)](#AbstractToolbarFilterUX+setOnFilterApplyCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * ~~[.setOnFilterApplyEvent(callback)](#AbstractToolbarFilterUX+setOnFilterApplyEvent) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)~~
    * [.setOnFilterCreate(callback)](#AbstractToolbarFilterUX+setOnFilterCreate) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterRemovedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterRemovedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * ~~[.setOnFilterRemovedEvent(callback)](#AbstractToolbarFilterUX+setOnFilterRemovedEvent) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)~~
    * [.setOnSearchCommand(callback)](#AbstractToolbarFilterUX+setOnSearchCommand) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setSearchText()](#AbstractToolbarFilterUX+setSearchText) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.showGridFilter(column)](#AbstractToolbarFilterUX+showGridFilter) ⇒ <code>Boolean</code>
    * [.showPopupFilter(column, event)](#AbstractToolbarFilterUX+showPopupFilter)
    * [.showPopupFilterPicker(target)](#AbstractToolbarFilterUX+showPopupFilterPicker)
    * [.updateGridFilter(dataprovider, displayValues)](#ListComponentFilterRenderer+updateGridFilter)
    * [new ListComponentFilterRenderer(listComponent, table)](#new_ListComponentFilterRenderer_new)


* * *

<a name="AbstractToolbarFilterUX+_clearGridFilters"></a>

### listComponentFilterRenderer.\_clearGridFilters() ⇒ <code>Boolean</code>
Clears all grid filters
Internal implementation, will take care to clear the filters and update the UI
Will not trigger the event onFilterRemovedEvent

**Overrides**: [<code>\_clearGridFilters</code>](#AbstractToolbarFilterUX+_clearGridFilters)  
**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="ListComponentFilterRenderer+addGridFilter"></a>

### listComponentFilterRenderer.addGridFilter(column)
**Overrides**: [<code>addGridFilter</code>](#AbstractToolbarFilterUX+addGridFilter)  
**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+applyFilters"></a>

### listComponentFilterRenderer.applyFilters()
**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="AbstractToolbarFilterUX+clearGridFilters"></a>

### listComponentFilterRenderer.clearGridFilters() ⇒ <code>Boolean</code>
Clears all grid filters

**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="AbstractToolbarFilterUX+getColumn"></a>

### listComponentFilterRenderer.getColumn(dataprovider) ⇒ <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code>
Returns the table column for the given dataprovider

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| dataprovider | <code>String</code> | 


* * *

<a name="ListComponentFilterRenderer+getDataProvider"></a>

### listComponentFilterRenderer.getDataProvider(entry) ⇒ <code>String</code>
Called when the mouse is clicked on a list entry.

**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| entry | <code>object</code> | 


* * *

<a name="AbstractToolbarFilterUX+getElement"></a>

### listComponentFilterRenderer.getElement() ⇒ <code>RuntimeComponent</code>
Returns the element used to display the filters

**Overrides**: [<code>getElement</code>](#AbstractToolbarFilterUX+getElement)  
**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="AbstractToolbarFilterUX+getFilter"></a>

### listComponentFilterRenderer.getFilter(column)
**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="ListComponentFilterRenderer+getFilterTagIndex"></a>

### listComponentFilterRenderer.getFilterTagIndex(column) ⇒ <code>Number</code>
**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+getOrCreateToolbarFilter"></a>

### listComponentFilterRenderer.getOrCreateToolbarFilter(column)
**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+getQuery"></a>

### listComponentFilterRenderer.getQuery() ⇒ <code>QBSelect</code>
Applies all filters and returns the query for this toolbar

**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="ListComponentFilterRenderer+getRenderTemplate"></a>

### listComponentFilterRenderer.getRenderTemplate() ⇒ <code>String</code>
**this**: <code>{ListComponentFilterRenderer}</code>  


* * *

<a name="AbstractToolbarFilterUX+getSearchProvider"></a>

### listComponentFilterRenderer.getSearchProvider(column) ⇒ <code>scopes.svySearch.SearchProvider</code>
Returns the SearchProvider for the given column

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+getSearchText"></a>

### listComponentFilterRenderer.getSearchText() ⇒ <code>String</code>
Returns the search text for the simple search

**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="AbstractToolbarFilterUX+getSimpleSearch"></a>

### listComponentFilterRenderer.getSimpleSearch() ⇒ <code>scopes.svySearch.SimpleSearch</code>
Returns the SimpleSearch

**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="AbstractToolbarFilterUX+getToolbarFiltersState"></a>

### listComponentFilterRenderer.getToolbarFiltersState() ⇒ <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code>
Returns the filters' state of the toolbar

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code> - jsonState  
**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="ListComponentFilterRenderer+hasActiveFilter"></a>

### listComponentFilterRenderer.hasActiveFilter(column) ⇒ <code>Boolean</code>
**Overrides**: [<code>hasActiveFilter</code>](#AbstractToolbarFilterUX+hasActiveFilter)  
**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+hasFilters"></a>

### listComponentFilterRenderer.hasFilters() ⇒ <code>Boolean</code>
Returns true if the table has any column it can filter on

**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="ListComponentFilterRenderer+onClick"></a>

### listComponentFilterRenderer.onClick(entry, index, dataTarget, event)
Called when the mouse is clicked on a list entry.

**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| entry | <code>object</code> | 
| index | <code>Number</code> | 
| dataTarget | <code>string</code> | 
| event | <code>JSEvent</code> | 


* * *

<a name="AbstractToolbarFilterUX+onFilterApply"></a>

### listComponentFilterRenderer.onFilterApply(values, operator, filter, [forceApply])
**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type | Description |
| --- | --- | --- |
| values | <code>Array</code> |  |
| operator | <code>String</code> |  |
| filter | <code>scopes.svyPopupFilter.AbstractPopupFilter</code> |  |
| [forceApply] | <code>Boolean</code> | Default false. |


* * *

<a name="ListComponentFilterRenderer+removeGridFilter"></a>

### listComponentFilterRenderer.removeGridFilter(column)
**Overrides**: [<code>removeGridFilter</code>](#AbstractToolbarFilterUX+removeGridFilter)  
**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+restoreToolbarFiltersState"></a>

### listComponentFilterRenderer.restoreToolbarFiltersState(jsonState)
Restores the filters' state

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| jsonState | <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+search"></a>

### listComponentFilterRenderer.search([searchText])
Applies all filters and executes the search

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type | Description |
| --- | --- | --- |
| [searchText] | <code>String</code> | optional searchText to search for; if not provided here, call setSearchText() to set the search criteria before performing the search |


* * *

<a name="AbstractToolbarFilterUX+setAutoApplyFilters"></a>

### listComponentFilterRenderer.setAutoApplyFilters(autoApply) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| autoApply | <code>Boolean</code> | 


* * *

<a name="AbstractToolbarFilterUX+setFilterValue"></a>

### listComponentFilterRenderer.setFilterValue(column, values, operator)
Sets a filter value for the given column

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 
| values | <code>Array</code> | 
| operator | <code>String</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterAddedCallback"></a>

### listComponentFilterRenderer.setOnFilterAddedCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a filter has been added

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterApplyCallback"></a>

### listComponentFilterRenderer.setOnFilterApplyCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever the filter is applied<br>
The callback method receives an array of values, the operator and the filter as arguments

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterApplyEvent"></a>

### ~~listComponentFilterRenderer.setOnFilterApplyEvent(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)~~
***Deprecated***

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterCreate"></a>

### listComponentFilterRenderer.setOnFilterCreate(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Allows to provide a method that will be called when the filter for a specific column is created<br>
That method then can create and return any filter that will then be used for this column

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | function that receives an aggrid-groupingtable Column as argument and must return a scopes.svyPopupFilter.AbstractPopupFilter |


* * *

<a name="AbstractToolbarFilterUX+setOnFilterRemovedCallback"></a>

### listComponentFilterRenderer.setOnFilterRemovedCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a filter is removed

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterRemovedEvent"></a>

### ~~listComponentFilterRenderer.setOnFilterRemovedEvent(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)~~
***Deprecated***

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnSearchCommand"></a>

### listComponentFilterRenderer.setOnSearchCommand(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Set the onSearchCommand function to override the search behavior.
You can add custom conditions to the filter query object;

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| callback | <code>function</code> | 

**Example**  
```js
<pre>function onSearch(query, fs) {
  // add custom conditions to the query
  query.where.add(query.columns.orderdate.not.isNull);
  
  // apply the query to the foundset
  fs.loadRecords(query);
}
</pre>
```

* * *

<a name="AbstractToolbarFilterUX+setSearchText"></a>

### listComponentFilterRenderer.setSearchText() ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets the search text for the simple search

**this**: <code>{AbstractToolbarFilterUX}</code>  


* * *

<a name="AbstractToolbarFilterUX+showGridFilter"></a>

### listComponentFilterRenderer.showGridFilter(column) ⇒ <code>Boolean</code>
**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+showPopupFilter"></a>

### listComponentFilterRenderer.showPopupFilter(column, event)
**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 
| event | <code>JSEvent</code> | 


* * *

<a name="AbstractToolbarFilterUX+showPopupFilterPicker"></a>

### listComponentFilterRenderer.showPopupFilterPicker(target)
Shows the filter picker popup

**this**: <code>{AbstractToolbarFilterUX}</code>  


| Param | Type |
| --- | --- |
| target | <code>RuntimeComponent</code> | 


* * *

<a name="ListComponentFilterRenderer+updateGridFilter"></a>

### listComponentFilterRenderer.updateGridFilter(dataprovider, displayValues)
**Overrides**: [<code>updateGridFilter</code>](#AbstractToolbarFilterUX+updateGridFilter)  
**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| dataprovider | <code>String</code> | 
| displayValues | <code>Array</code> | 


* * *

<a name="new_ListComponentFilterRenderer_new"></a>

### new ListComponentFilterRenderer(listComponent, table)
Filter Toolbar implementation using the custom list from the custom-rendered-components package.
This implementation requires a "List Component" element and an "Data-Grid" element.
You should create a toolbar filter instance at the onLoad of your form and assign it to a form variable.
Make sure to re-direct the onClick event of the "List Component" to the toolbar.onClick(entry, index, dataTarget, event);



| Param | Type |
| --- | --- |
| listComponent | <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist&gt;</code> \| <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist\_abs&gt;</code> | 
| table | <code>RuntimeWebComponent.&lt;aggrid-groupingtable&gt;</code> \| <code>RuntimeWebComponent.&lt;aggrid-groupingtable\_abs&gt;</code> | 

**Example**  
```js
<pre>
//keep track of toolbarFilter object in a form variable
var toolbarFilter;

//init the toolbarFilter at the onLoad.
function onLoad(event) {
 toolbarFilter = new scopes.svyToolbarFilter.ListComponentFilterRenderer(elements.filterToolbar, elements.table)
}

//propagate the onClick event of the "List Component" to the toolbar filter.
function onClick(entry, index, dataTarget, event) {
 toolbarFilter.onClick(entry,index,dataTarget,event);
}

//optionally set a searchText for a cross-field search to further filter the result set
function search() {
 toolbarFilter.setSearchText(searchText);
 toolbarFilter.search();
}
</pre>
```

* * *

<a name="applyFilters"></a>

## ~~applyFilters(filters, foundset) ⇒ <code>QBSelect</code>~~
***Deprecated***



| Param | Type |
| --- | --- |
| filters | <code>[ &#x27;Array&#x27; ].&lt;scopes.svyPopupFilter.AbstractPopupFilter&gt;</code> | 
| foundset | <code>JSFoundSet</code> | 


* * *

<a name="clearFilters"></a>

## ~~clearFilters(foundset)~~
***Deprecated***



| Param | Type |
| --- | --- |
| foundset | <code>JSFoundSet</code> | 


* * *

<a name="createFilterToolbar"></a>

## createFilterToolbar(listComponent, table) ⇐ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Creates a filter toolbar implementation using the custom list from the custom-rendered-components package.<br><br>

This implementation expects an NG "Data Grid" table component and a "Custom List" component.<br><br>

The filters offered from this implementation are generated from the table provided as follows:

<ul><li>any column with its <code>filterType</code> property set to TEXT will be offered as a token popup, allowing the user to enter any number of Strings to match</li>
<li>any column with its <code>filterType</code> property set to TEXT and the <code>valuelist</code> will be offered as a lookup where the user can search for and select any number of values</li>
<li>any column with its <code>filterType</code> property set to NUMBER will be offered as a number filter with a number of operators</li>
<li>any column with its <code>filterType</code> property set to DATE will be offered as a date filter with a number of operators</li></ul>

You should create a toolbar filter instance at the onLoad of your form and assign it to a form variable.

Make sure to re-direct the onClick event of the "List Component" to the toolbar.onClick(entry, index, dataTarget, event);

**Extends**: [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)  
**this**: <code>{ListComponentFilterRenderer}</code>  


| Param | Type |
| --- | --- |
| listComponent | <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist&gt;</code> \| <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist\_abs&gt;</code> | 
| table | <code>RuntimeWebComponent.&lt;aggrid-groupingtable&gt;</code> \| <code>RuntimeWebComponent.&lt;aggrid-groupingtable\_abs&gt;</code> | 

**Example**  
```js
<pre>
//keep track of toolbarFilter object in a form variable
var toolbarFilter;

//init the toolbarFilter at the onLoad.
function onLoad(event) {
 toolbarFilter = scopes.svyToolbarFilter.createFilterToolbar(elements.filterToolbar, elements.table)
}

//propagate the onClick event of the "Custom List" component to the toolbar filter.
function onClick(entry, index, dataTarget, event) {
 toolbarFilter.onClick(entry, index, dataTarget, event);
}

//optionally set a searchText for a cross-field search to further filter the result set
function search() {
 toolbarFilter.search(searchText);
}
</pre>
```

* * *

<a name="getPopupUIFormRendered"></a>

## ~~getPopupUIFormRendered() ⇒ <code>PopupRendererForms</code>~~
***Deprecated***



* * *

<a name="setPopupRendererForm"></a>

## setPopupRendererForm(formType, form)


| Param | Type | Description |
| --- | --- | --- |
| formType | <code>String</code> | any of the FILTER_TYPES |
| form | <code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code> \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | the form to set |


* * *

<a name="FILTER_TYPES"></a>

## FILTER\_TYPES


* * *


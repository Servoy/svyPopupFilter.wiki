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
<dt><a href="#setPopupRendererForm">setPopupRendererForm(formType, form)</a></dt>
<dd></dd>
</dl>

<a name="ListComponentFilterRenderer"></a>

## ListComponentFilterRenderer ⇐ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
**Extends**: [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)  


* [ListComponentFilterRenderer](#ListComponentFilterRenderer) ⇐ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.clearGridFilters()](#AbstractToolbarFilterUX+clearGridFilters) ⇒ <code>Boolean</code>
    * [.getElement()](#AbstractToolbarFilterUX+getElement) ⇒ <code>RuntimeComponent</code>
    * [.getQuery()](#AbstractToolbarFilterUX+getQuery) ⇒ <code>QBSelect</code>
    * [.getSearchProvider(column)](#AbstractToolbarFilterUX+getSearchProvider) ⇒ <code>scopes.svySearch.SearchProvider</code>
    * [.getSearchText()](#AbstractToolbarFilterUX+getSearchText) ⇒ <code>String</code>
    * [.getSimpleSearch()](#AbstractToolbarFilterUX+getSimpleSearch) ⇒ <code>scopes.svySearch.SimpleSearch</code>
    * [.getToolbarFiltersState()](#AbstractToolbarFilterUX+getToolbarFiltersState) ⇒ <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code>
    * [.hasFilters()](#AbstractToolbarFilterUX+hasFilters) ⇒ <code>Boolean</code>
    * [.onClick(entry, index, dataTarget, event)](#ListComponentFilterRenderer+onClick)
    * [.restoreToolbarFiltersState(jsonState)](#AbstractToolbarFilterUX+restoreToolbarFiltersState)
    * [.search([searchText])](#AbstractToolbarFilterUX+search)
    * [.setAutoApplyFilters(autoApply)](#AbstractToolbarFilterUX+setAutoApplyFilters) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setFilterValue(column, values, operator)](#AbstractToolbarFilterUX+setFilterValue)
    * [.setOnFilterAddedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterAddedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterApplyCallback(callback)](#AbstractToolbarFilterUX+setOnFilterApplyCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterCreate(callback)](#AbstractToolbarFilterUX+setOnFilterCreate) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterRemovedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterRemovedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnSearchCommand(callback)](#AbstractToolbarFilterUX+setOnSearchCommand) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setSearchText()](#AbstractToolbarFilterUX+setSearchText) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.showPopupFilterPicker(target)](#AbstractToolbarFilterUX+showPopupFilterPicker)
    * [new ListComponentFilterRenderer(listComponent, table)](#new_ListComponentFilterRenderer_new)


* * *

<a name="AbstractToolbarFilterUX+clearGridFilters"></a>

### listComponentFilterRenderer.clearGridFilters() ⇒ <code>Boolean</code>
Clears all grid filters



* * *

<a name="AbstractToolbarFilterUX+getElement"></a>

### listComponentFilterRenderer.getElement() ⇒ <code>RuntimeComponent</code>
Returns the element used to display the filters

**Overrides**: [<code>getElement</code>](#AbstractToolbarFilterUX+getElement)  


* * *

<a name="AbstractToolbarFilterUX+getQuery"></a>

### listComponentFilterRenderer.getQuery() ⇒ <code>QBSelect</code>
Applies all filters and returns the query for this toolbar



* * *

<a name="AbstractToolbarFilterUX+getSearchProvider"></a>

### listComponentFilterRenderer.getSearchProvider(column) ⇒ <code>scopes.svySearch.SearchProvider</code>
Returns the SearchProvider for the given column



| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+getSearchText"></a>

### listComponentFilterRenderer.getSearchText() ⇒ <code>String</code>
Returns the search text for the simple search



* * *

<a name="AbstractToolbarFilterUX+getSimpleSearch"></a>

### listComponentFilterRenderer.getSimpleSearch() ⇒ <code>scopes.svySearch.SimpleSearch</code>
Returns the SimpleSearch



* * *

<a name="AbstractToolbarFilterUX+getToolbarFiltersState"></a>

### listComponentFilterRenderer.getToolbarFiltersState() ⇒ <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code>
Returns the filters' state of the toolbar

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code> - jsonState  


* * *

<a name="AbstractToolbarFilterUX+hasFilters"></a>

### listComponentFilterRenderer.hasFilters() ⇒ <code>Boolean</code>
Returns true if the table has any column it can filter on



* * *

<a name="ListComponentFilterRenderer+onClick"></a>

### listComponentFilterRenderer.onClick(entry, index, dataTarget, event)
Called when the mouse is clicked on a list entry.



| Param | Type |
| --- | --- |
| entry | <code>object</code> | 
| index | <code>Number</code> | 
| dataTarget | <code>string</code> | 
| event | <code>JSEvent</code> | 


* * *

<a name="AbstractToolbarFilterUX+restoreToolbarFiltersState"></a>

### listComponentFilterRenderer.restoreToolbarFiltersState(jsonState)
Restores the filters' state



| Param | Type |
| --- | --- |
| jsonState | <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+search"></a>

### listComponentFilterRenderer.search([searchText])
Applies all filters and executes the search



| Param | Type | Description |
| --- | --- | --- |
| [searchText] | <code>String</code> | optional searchText to search for; if not provided here, call setSearchText() to set the search criteria before performing the search |


* * *

<a name="AbstractToolbarFilterUX+setAutoApplyFilters"></a>

### listComponentFilterRenderer.setAutoApplyFilters(autoApply) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)


| Param | Type |
| --- | --- |
| autoApply | <code>Boolean</code> | 


* * *

<a name="AbstractToolbarFilterUX+setFilterValue"></a>

### listComponentFilterRenderer.setFilterValue(column, values, operator)
Sets a filter value for the given column



| Param | Type |
| --- | --- |
| column | <code>[ &#x27;CustomType&#x27; ].&lt;aggrid-groupingtable.column&gt;</code> | 
| values | <code>Array</code> | 
| operator | <code>String</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterAddedCallback"></a>

### listComponentFilterRenderer.setOnFilterAddedCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a filter has been added



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterApplyCallback"></a>

### listComponentFilterRenderer.setOnFilterApplyCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever the filter is applied<br>
The callback method receives an array of values, the operator and the filter as arguments



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterCreate"></a>

### listComponentFilterRenderer.setOnFilterCreate(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Allows to provide a method that will be called when the filter for a specific column is created<br>
That method then can create and return any filter that will then be used for this column



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | function that receives an aggrid-groupingtable Column as argument and must return a scopes.svyPopupFilter.AbstractPopupFilter |


* * *

<a name="AbstractToolbarFilterUX+setOnFilterRemovedCallback"></a>

### listComponentFilterRenderer.setOnFilterRemovedCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a filter is removed



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnSearchCommand"></a>

### listComponentFilterRenderer.setOnSearchCommand(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Set the onSearchCommand function to override the search behavior.
You can add custom conditions to the filter query object;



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



* * *

<a name="AbstractToolbarFilterUX+showPopupFilterPicker"></a>

### listComponentFilterRenderer.showPopupFilterPicker(target)
Shows the filter picker popup



| Param | Type |
| --- | --- |
| target | <code>RuntimeComponent</code> | 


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

<a name="setPopupRendererForm"></a>

## setPopupRendererForm(formType, form)


| Param | Type | Description |
| --- | --- | --- |
| formType | <code>String</code> | any of the FILTER_TYPES |
| form | <code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code> \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | the form to set |


* * *

<a name="FILTER_TYPES"></a>

## FILTER\_TYPES


* [FILTER_TYPES](#FILTER_TYPES)
    * [.DATE](#FILTER_TYPES.DATE)
    * [.NUMBER](#FILTER_TYPES.NUMBER)
    * [.SELECT](#FILTER_TYPES.SELECT)
    * [.TOKEN](#FILTER_TYPES.TOKEN)


* * *

<a name="FILTER_TYPES.DATE"></a>

### FILTER_TYPES.DATE
Date filter



* * *

<a name="FILTER_TYPES.NUMBER"></a>

### FILTER_TYPES.NUMBER
Number filter



* * *

<a name="FILTER_TYPES.SELECT"></a>

### FILTER_TYPES.SELECT
Select filter



* * *

<a name="FILTER_TYPES.TOKEN"></a>

### FILTER_TYPES.TOKEN
Tokens filter



* * *


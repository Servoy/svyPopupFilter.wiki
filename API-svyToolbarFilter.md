## Classes

<dl>
<dt><a href="#ListComponentFilterRenderer">ListComponentFilterRenderer</a> ⇐ <code><a href="#new_AbstractToolbarFilterUX_new">AbstractToolbarFilterUX</a></code></dt>
<dd></dd>
<dt><a href="#NgGridListComponentFilterRenderer">NgGridListComponentFilterRenderer</a> ⇐ <code><a href="#ListComponentFilterRenderer">ListComponentFilterRenderer</a></code></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#FILTER_TYPES">FILTER_TYPES</a></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#createFilterToolbar">createFilterToolbar(listComponent, tableOrFoundSet)</a> ⇒ <code><a href="#NgGridListComponentFilterRenderer">NgGridListComponentFilterRenderer</a></code></dt>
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
<dt><a href="#createSimpleFilterToolbar">createSimpleFilterToolbar(listComponent, [foundsetToFilter])</a> ⇒ <code><a href="#ListComponentFilterRenderer">ListComponentFilterRenderer</a></code></dt>
<dd><p>Creates a filter toolbar implementation using the custom list from the custom-rendered-components package.<br><br></p>
<p>This implementation expects a &quot;Custom List&quot; component. An optional foundset to be filtered can be provided. If not given, the foundset of the form of the given list component is used.<br><br></p>
<p>Filters to be offered need to be added via the API method <code>addFilter(titleText, dataProvider, filterType)</code>.<br><br></p>
<p>You should create a toolbar filter instance at the onLoad of your form and assign it to a form variable.<br><br></p>
<p>Make sure to re-direct the onClick event of the &quot;List Component&quot; to the toolbar.onClick(entry, index, dataTarget, event);</p>
</dd>
<dt><a href="#getConfigSortPickerAlphabetically">getConfigSortPickerAlphabetically()</a> ⇒ <code>Boolean</code></dt>
<dd><p>Returns true if the filter picker is sorted alphabetically</p>
</dd>
<dt><a href="#setConfigDateDisplayFormat">setConfigDateDisplayFormat(displayFormat)</a></dt>
<dd><p>Sets global display date format to be used</p>
</dd>
<dt><a href="#setConfigSortPickerAlphabetically">setConfigSortPickerAlphabetically(sortAlphabetically)</a></dt>
<dd><p>Sort the the filter picker alphabetically.
Default sort is based on column&#39;s position in grid.</p>
</dd>
<dt><a href="#setConfigUseNonVisibleColumns">setConfigUseNonVisibleColumns(useNonVisibleColumns)</a></dt>
<dd><p>Use only visible columns of the grid when set to false</p>
</dd>
<dt><a href="#setPopupDefaultOperator">setPopupDefaultOperator(formType, operator)</a></dt>
<dd></dd>
<dt><a href="#setPopupRendererForm">setPopupRendererForm(formType, form)</a></dt>
<dd></dd>
</dl>

<a name="ListComponentFilterRenderer"></a>

## ListComponentFilterRenderer ⇐ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
**Extends**: [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)  


* [ListComponentFilterRenderer](#ListComponentFilterRenderer) ⇐ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.addFilter(titleText, dataProvider, filterType)](#AbstractToolbarFilterUX+addFilter) ⇒ [<code>Filter</code>](#new_Filter_new)
    * [.applyFilters()](#AbstractToolbarFilterUX+applyFilters) ⇒ <code>Boolean</code>
    * [.clearFilterUI()](#AbstractToolbarFilterUX+clearFilterUI) ⇒ <code>Boolean</code>
    * [.executeSearch([searchText])](#AbstractToolbarFilterUX+executeSearch)
    * [.getActiveFilters()](#AbstractToolbarFilterUX+getActiveFilters) ⇒ <code>[ &#x27;Array&#x27; ].&lt;scopes.svyPopupFilter.AbstractPopupFilter&gt;</code>
    * [.getDataSource()](#AbstractToolbarFilterUX+getDataSource) ⇒ <code>String</code>
    * [.getDefaultSearch()](#AbstractToolbarFilterUX+getDefaultSearch) ⇒ <code>scopes.svySearch.SimpleSearch</code>
    * [.getElement()](#AbstractToolbarFilterUX+getElement) ⇒ <code>RuntimeComponent</code>
    * [.getFilter(dataprovider)](#AbstractToolbarFilterUX+getFilter) ⇒ [<code>Filter</code>](#new_Filter_new)
    * [.getFilters()](#AbstractToolbarFilterUX+getFilters) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Filter&gt;</code>](#new_Filter_new)
    * [.getFoundSet()](#AbstractToolbarFilterUX+getFoundSet) ⇒ <code>JSFoundSet</code>
    * [.getQuery()](#AbstractToolbarFilterUX+getQuery) ⇒ <code>QBSelect</code>
    * [.getSearchProvider(columnOrDataProvider)](#AbstractToolbarFilterUX+getSearchProvider) ⇒ <code>scopes.svySearch.SearchProvider</code>
    * [.getSearchText()](#AbstractToolbarFilterUX+getSearchText) ⇒ <code>String</code>
    * [.getSimpleSearch()](#AbstractToolbarFilterUX+getSimpleSearch) ⇒ <code>scopes.svySearch.SimpleSearch</code>
    * [.getToolbarFiltersState()](#AbstractToolbarFilterUX+getToolbarFiltersState) ⇒ <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code>
    * [.hasFilters()](#AbstractToolbarFilterUX+hasFilters) ⇒ <code>Boolean</code>
    * [.onClick(entry, index, dataTarget, event)](#ListComponentFilterRenderer+onClick)
    * [.removeFilter(filter)](#AbstractToolbarFilterUX+removeFilter)
    * [.restoreToolbarFiltersState(jsonState)](#AbstractToolbarFilterUX+restoreToolbarFiltersState)
    * [.search([searchText])](#AbstractToolbarFilterUX+search)
    * [.setAutoApplyFilters(autoApply)](#AbstractToolbarFilterUX+setAutoApplyFilters) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setFilterValue(filter, values, operator)](#AbstractToolbarFilterUX+setFilterValue)
    * [.setOnFilterAddedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterAddedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterApplyCallback(callback)](#AbstractToolbarFilterUX+setOnFilterApplyCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterApplyQueryCondition(callback)](#AbstractToolbarFilterUX+setOnFilterApplyQueryCondition) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterCreate(callback)](#AbstractToolbarFilterUX+setOnFilterCreate) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterRemovedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterRemovedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnSearchCommand(callback)](#AbstractToolbarFilterUX+setOnSearchCommand) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setSearchText()](#AbstractToolbarFilterUX+setSearchText) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.showPopupFilterPicker(target)](#AbstractToolbarFilterUX+showPopupFilterPicker)
    * [.autoApply](#AbstractToolbarFilterUX+autoApply) : <code>Boolean</code>
    * [.filters](#AbstractToolbarFilterUX+filters) : [<code>[ &#x27;Array&#x27; ].&lt;Filter&gt;</code>](#new_Filter_new)
    * [new ListComponentFilterRenderer(listComponent, [foundsetToFilter])](#new_ListComponentFilterRenderer_new)


* * *

<a name="AbstractToolbarFilterUX+addFilter"></a>

### listComponentFilterRenderer.addFilter(titleText, dataProvider, filterType) ⇒ [<code>Filter</code>](#new_Filter_new)


| Param | Type | Description |
| --- | --- | --- |
| titleText | <code>String</code> |  |
| dataProvider | <code>String</code> |  |
| filterType | <code>String</code> | any of the FILTER_TYPES enum values |


* * *

<a name="AbstractToolbarFilterUX+applyFilters"></a>

### listComponentFilterRenderer.applyFilters() ⇒ <code>Boolean</code>
Applies all filters

**Returns**: <code>Boolean</code> - true if records are loaded, false otherwise  


* * *

<a name="AbstractToolbarFilterUX+clearFilterUI"></a>

### listComponentFilterRenderer.clearFilterUI() ⇒ <code>Boolean</code>
Clears all filters from the UI and fires the onFilterRemovedEvent



* * *

<a name="AbstractToolbarFilterUX+executeSearch"></a>

### listComponentFilterRenderer.executeSearch([searchText])
Executes the search



| Param | Type | Description |
| --- | --- | --- |
| [searchText] | <code>String</code> | optional searchText to search for; if not provided here, call setSearchText() to set the search criteria before performing the search |


* * *

<a name="AbstractToolbarFilterUX+getActiveFilters"></a>

### listComponentFilterRenderer.getActiveFilters() ⇒ <code>[ &#x27;Array&#x27; ].&lt;scopes.svyPopupFilter.AbstractPopupFilter&gt;</code>


* * *

<a name="AbstractToolbarFilterUX+getDataSource"></a>

### listComponentFilterRenderer.getDataSource() ⇒ <code>String</code>
Returns the datasource to be filtered as the datasource of the form the filter UI Component is on<p>
This method can be overwritten by subclasses to return for example the datasource of an NG Grid



* * *

<a name="AbstractToolbarFilterUX+getDefaultSearch"></a>

### listComponentFilterRenderer.getDefaultSearch() ⇒ <code>scopes.svySearch.SimpleSearch</code>


* * *

<a name="AbstractToolbarFilterUX+getElement"></a>

### listComponentFilterRenderer.getElement() ⇒ <code>RuntimeComponent</code>
Returns the element used to display the filters

**Overrides**: [<code>getElement</code>](#AbstractToolbarFilterUX+getElement)  


* * *

<a name="AbstractToolbarFilterUX+getFilter"></a>

### listComponentFilterRenderer.getFilter(dataprovider) ⇒ [<code>Filter</code>](#new_Filter_new)
Returns the Filter for the given dataprovider



| Param | Type |
| --- | --- |
| dataprovider | <code>String</code> | 


* * *

<a name="AbstractToolbarFilterUX+getFilters"></a>

### listComponentFilterRenderer.getFilters() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Filter&gt;</code>](#new_Filter_new)


* * *

<a name="AbstractToolbarFilterUX+getFoundSet"></a>

### listComponentFilterRenderer.getFoundSet() ⇒ <code>JSFoundSet</code>
Returns the foundset to be filtered as the foundset of the form the filter UI Component is on<p>
This method can be overwritten by subclasses to return for example the foundset of an NG Grid



* * *

<a name="AbstractToolbarFilterUX+getQuery"></a>

### listComponentFilterRenderer.getQuery() ⇒ <code>QBSelect</code>
Applies all filters and returns the query for this toolbar



* * *

<a name="AbstractToolbarFilterUX+getSearchProvider"></a>

### listComponentFilterRenderer.getSearchProvider(columnOrDataProvider) ⇒ <code>scopes.svySearch.SearchProvider</code>
Returns the SearchProvider for the given column or dataprovider



| Param | Type |
| --- | --- |
| columnOrDataProvider | <code>CustomType.&lt;aggrid-groupingtable.column&gt;</code> \| <code>String</code> | 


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
Returns true if the toolbar has any dataprovider it can filter on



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

<a name="AbstractToolbarFilterUX+removeFilter"></a>

### listComponentFilterRenderer.removeFilter(filter)
Removes the given filter



| Param | Type |
| --- | --- |
| filter | [<code>Filter</code>](#new_Filter_new) | 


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

### listComponentFilterRenderer.setFilterValue(filter, values, operator)
Sets a filter value for the given filter



| Param | Type |
| --- | --- |
| filter | [<code>Filter</code>](#new_Filter_new) | 
| values | <code>Array</code> | 
| operator | <code>String</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterAddedCallback"></a>

### listComponentFilterRenderer.setOnFilterAddedCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a filter has been added<p>

The callback method receives the Filter object of the filter added as argument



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

<a name="AbstractToolbarFilterUX+setOnFilterApplyQueryCondition"></a>

### listComponentFilterRenderer.setOnFilterApplyQueryCondition(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a query for a given filter is applied<p>
This can be used to either modify the filter before the query is created
or to enhance the provided QBSelect yourself<p>
To prevent the filter from adding criteria to the query as it would normally do, the method being
called can return <code>false</code><p>
The method called receives these parameters<ul>

<code>@param {QBSelect} qbSelect the query to enhance</code></br>
<code>@param {String} dataprovider the column/dataprovider of this filter</code></br>
<code>@param {String} operator the operator used</code></br>
<code>@param {Array} values the filter's values</code></br>
<code>@param {scopes.svyPopupFilter.AbstractPopupFilter} filter the filter object</code></br></ul>



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterCreate"></a>

### listComponentFilterRenderer.setOnFilterCreate(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Allows to provide a method that will be called when the filter UI for a specific dataprovider is created<br>
That method then can create and return any filter that will then be used for this column



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | function that receives the Filter object as argument and must return a scopes.svyPopupFilter.AbstractPopupFilter |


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

<a name="AbstractToolbarFilterUX+autoApply"></a>

### listComponentFilterRenderer.autoApply : <code>Boolean</code>


* * *

<a name="AbstractToolbarFilterUX+filters"></a>

### listComponentFilterRenderer.filters : [<code>[ &#x27;Array&#x27; ].&lt;Filter&gt;</code>](#new_Filter_new)


* * *

<a name="new_ListComponentFilterRenderer_new"></a>

### new ListComponentFilterRenderer(listComponent, [foundsetToFilter])
Filter Toolbar implementation using the custom list from the custom-rendered-components package.
This implementation requires a "List Component" element and a foundset to filter.
You should create a toolbar filter instance at the onLoad of your form and assign it to a form variable.
Make sure to re-direct the onClick event of the "List Component" to the toolbar.onClick(entry, index, dataTarget, event);



| Param | Type |
| --- | --- |
| listComponent | <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist&gt;</code> \| <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist\_abs&gt;</code> | 
| [foundsetToFilter] | <code>JSFoundSet</code> | 

**Example**  
```js
<pre>
//keep track of toolbarFilter object in a form variable
var toolbarFilter;

//init the toolbarFilter at the onLoad.
function onLoad(event) {
 toolbarFilter = new scopes.svyToolbarFilter.ListComponentFilterRenderer(elements.filterToolbar, foundset)
}

//propagate the onClick event of the "List Component" to the toolbar filter.
function onClick(entry, index, dataTarget, event) {
 toolbarFilter.onClick(entry, index, dataTarget, event);
}

//optionally set a searchText for a cross-field search to further filter the result set
function search() {
 toolbarFilter.setSearchText(searchText);
 toolbarFilter.search();
}
</pre>
```

* * *

<a name="NgGridListComponentFilterRenderer"></a>

## NgGridListComponentFilterRenderer ⇐ [<code>ListComponentFilterRenderer</code>](#ListComponentFilterRenderer)
**Extends**: [<code>ListComponentFilterRenderer</code>](#ListComponentFilterRenderer)  


* [NgGridListComponentFilterRenderer](#NgGridListComponentFilterRenderer) ⇐ [<code>ListComponentFilterRenderer</code>](#ListComponentFilterRenderer)
    * [.addFilter(titleText, dataProvider, filterType)](#AbstractToolbarFilterUX+addFilter) ⇒ [<code>Filter</code>](#new_Filter_new)
    * [.applyFilters()](#AbstractToolbarFilterUX+applyFilters) ⇒ <code>Boolean</code>
    * [.clearFilterUI()](#AbstractToolbarFilterUX+clearFilterUI) ⇒ <code>Boolean</code>
    * [.executeSearch([searchText])](#AbstractToolbarFilterUX+executeSearch)
    * [.getActiveFilters()](#AbstractToolbarFilterUX+getActiveFilters) ⇒ <code>[ &#x27;Array&#x27; ].&lt;scopes.svyPopupFilter.AbstractPopupFilter&gt;</code>
    * [.getDataSource()](#NgGridListComponentFilterRenderer+getDataSource) ⇒ <code>String</code>
    * [.getDefaultSearch()](#AbstractToolbarFilterUX+getDefaultSearch) ⇒ <code>scopes.svySearch.SimpleSearch</code>
    * [.getElement()](#AbstractToolbarFilterUX+getElement) ⇒ <code>RuntimeComponent</code>
    * [.getFilter(dataprovider)](#AbstractToolbarFilterUX+getFilter) ⇒ [<code>Filter</code>](#new_Filter_new)
    * [.getFilters()](#NgGridListComponentFilterRenderer+getFilters) ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Filter&gt;</code>](#new_Filter_new)
        * [~filters](#NgGridListComponentFilterRenderer+getFilters..filters)
    * [.getFoundSet()](#NgGridListComponentFilterRenderer+getFoundSet) ⇒ <code>JSFoundSet</code>
    * [.getQuery()](#AbstractToolbarFilterUX+getQuery) ⇒ <code>QBSelect</code>
    * [.getSearchProvider(columnOrDataProvider)](#AbstractToolbarFilterUX+getSearchProvider) ⇒ <code>scopes.svySearch.SearchProvider</code>
    * [.getSearchText()](#AbstractToolbarFilterUX+getSearchText) ⇒ <code>String</code>
    * [.getSimpleSearch()](#AbstractToolbarFilterUX+getSimpleSearch) ⇒ <code>scopes.svySearch.SimpleSearch</code>
    * [.getToolbarFiltersState()](#AbstractToolbarFilterUX+getToolbarFiltersState) ⇒ <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code>
    * [.hasFilters()](#AbstractToolbarFilterUX+hasFilters) ⇒ <code>Boolean</code>
    * [.onClick(entry, index, dataTarget, event)](#ListComponentFilterRenderer+onClick)
    * [.removeFilter(filter)](#AbstractToolbarFilterUX+removeFilter)
    * [.restoreToolbarFiltersState(jsonState)](#AbstractToolbarFilterUX+restoreToolbarFiltersState)
    * [.search([searchText])](#AbstractToolbarFilterUX+search)
    * [.setAutoApplyFilters(autoApply)](#AbstractToolbarFilterUX+setAutoApplyFilters) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setFilterValue(filter, values, operator)](#AbstractToolbarFilterUX+setFilterValue)
    * [.setOnFilterAddedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterAddedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterApplyCallback(callback)](#AbstractToolbarFilterUX+setOnFilterApplyCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterApplyQueryCondition(callback)](#AbstractToolbarFilterUX+setOnFilterApplyQueryCondition) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterCreate(callback)](#AbstractToolbarFilterUX+setOnFilterCreate) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnFilterRemovedCallback(callback)](#AbstractToolbarFilterUX+setOnFilterRemovedCallback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setOnSearchCommand(callback)](#AbstractToolbarFilterUX+setOnSearchCommand) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.setSearchText()](#AbstractToolbarFilterUX+setSearchText) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
    * [.showPopupFilterPicker(target)](#AbstractToolbarFilterUX+showPopupFilterPicker)
    * [.autoApply](#AbstractToolbarFilterUX+autoApply) : <code>Boolean</code>
    * [new NgGridListComponentFilterRenderer(listComponent, tableComponent)](#new_NgGridListComponentFilterRenderer_new)


* * *

<a name="AbstractToolbarFilterUX+addFilter"></a>

### ngGridListComponentFilterRenderer.addFilter(titleText, dataProvider, filterType) ⇒ [<code>Filter</code>](#new_Filter_new)


| Param | Type | Description |
| --- | --- | --- |
| titleText | <code>String</code> |  |
| dataProvider | <code>String</code> |  |
| filterType | <code>String</code> | any of the FILTER_TYPES enum values |


* * *

<a name="AbstractToolbarFilterUX+applyFilters"></a>

### ngGridListComponentFilterRenderer.applyFilters() ⇒ <code>Boolean</code>
Applies all filters

**Returns**: <code>Boolean</code> - true if records are loaded, false otherwise  


* * *

<a name="AbstractToolbarFilterUX+clearFilterUI"></a>

### ngGridListComponentFilterRenderer.clearFilterUI() ⇒ <code>Boolean</code>
Clears all filters from the UI and fires the onFilterRemovedEvent



* * *

<a name="AbstractToolbarFilterUX+executeSearch"></a>

### ngGridListComponentFilterRenderer.executeSearch([searchText])
Executes the search



| Param | Type | Description |
| --- | --- | --- |
| [searchText] | <code>String</code> | optional searchText to search for; if not provided here, call setSearchText() to set the search criteria before performing the search |


* * *

<a name="AbstractToolbarFilterUX+getActiveFilters"></a>

### ngGridListComponentFilterRenderer.getActiveFilters() ⇒ <code>[ &#x27;Array&#x27; ].&lt;scopes.svyPopupFilter.AbstractPopupFilter&gt;</code>


* * *

<a name="NgGridListComponentFilterRenderer+getDataSource"></a>

### ngGridListComponentFilterRenderer.getDataSource() ⇒ <code>String</code>
Returns the datasource to be filtered as the datasource of the NG Grid

**Overrides**: [<code>getDataSource</code>](#AbstractToolbarFilterUX+getDataSource)  


* * *

<a name="AbstractToolbarFilterUX+getDefaultSearch"></a>

### ngGridListComponentFilterRenderer.getDefaultSearch() ⇒ <code>scopes.svySearch.SimpleSearch</code>


* * *

<a name="AbstractToolbarFilterUX+getElement"></a>

### ngGridListComponentFilterRenderer.getElement() ⇒ <code>RuntimeComponent</code>
Returns the element used to display the filters



* * *

<a name="AbstractToolbarFilterUX+getFilter"></a>

### ngGridListComponentFilterRenderer.getFilter(dataprovider) ⇒ [<code>Filter</code>](#new_Filter_new)
Returns the Filter for the given dataprovider



| Param | Type |
| --- | --- |
| dataprovider | <code>String</code> | 


* * *

<a name="NgGridListComponentFilterRenderer+getFilters"></a>

### ngGridListComponentFilterRenderer.getFilters() ⇒ [<code>[ &#x27;Array&#x27; ].&lt;Filter&gt;</code>](#new_Filter_new)
Returns all filters of this ToolbarFilter

**Overrides**: [<code>getFilters</code>](#AbstractToolbarFilterUX+getFilters)  


* * *

<a name="NgGridListComponentFilterRenderer+getFilters..filters"></a>

#### getFilters~filters
Array<Filter>



* * *

<a name="NgGridListComponentFilterRenderer+getFoundSet"></a>

### ngGridListComponentFilterRenderer.getFoundSet() ⇒ <code>JSFoundSet</code>
Returns the foundset to be filtered as the foundset of the NG Grid

**Overrides**: [<code>getFoundSet</code>](#AbstractToolbarFilterUX+getFoundSet)  


* * *

<a name="AbstractToolbarFilterUX+getQuery"></a>

### ngGridListComponentFilterRenderer.getQuery() ⇒ <code>QBSelect</code>
Applies all filters and returns the query for this toolbar



* * *

<a name="AbstractToolbarFilterUX+getSearchProvider"></a>

### ngGridListComponentFilterRenderer.getSearchProvider(columnOrDataProvider) ⇒ <code>scopes.svySearch.SearchProvider</code>
Returns the SearchProvider for the given column or dataprovider



| Param | Type |
| --- | --- |
| columnOrDataProvider | <code>CustomType.&lt;aggrid-groupingtable.column&gt;</code> \| <code>String</code> | 


* * *

<a name="AbstractToolbarFilterUX+getSearchText"></a>

### ngGridListComponentFilterRenderer.getSearchText() ⇒ <code>String</code>
Returns the search text for the simple search



* * *

<a name="AbstractToolbarFilterUX+getSimpleSearch"></a>

### ngGridListComponentFilterRenderer.getSimpleSearch() ⇒ <code>scopes.svySearch.SimpleSearch</code>
Returns the SimpleSearch



* * *

<a name="AbstractToolbarFilterUX+getToolbarFiltersState"></a>

### ngGridListComponentFilterRenderer.getToolbarFiltersState() ⇒ <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code>
Returns the filters' state of the toolbar

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code> - jsonState  


* * *

<a name="AbstractToolbarFilterUX+hasFilters"></a>

### ngGridListComponentFilterRenderer.hasFilters() ⇒ <code>Boolean</code>
Returns true if the toolbar has any dataprovider it can filter on



* * *

<a name="ListComponentFilterRenderer+onClick"></a>

### ngGridListComponentFilterRenderer.onClick(entry, index, dataTarget, event)
Called when the mouse is clicked on a list entry.



| Param | Type |
| --- | --- |
| entry | <code>object</code> | 
| index | <code>Number</code> | 
| dataTarget | <code>string</code> | 
| event | <code>JSEvent</code> | 


* * *

<a name="AbstractToolbarFilterUX+removeFilter"></a>

### ngGridListComponentFilterRenderer.removeFilter(filter)
Removes the given filter



| Param | Type |
| --- | --- |
| filter | [<code>Filter</code>](#new_Filter_new) | 


* * *

<a name="AbstractToolbarFilterUX+restoreToolbarFiltersState"></a>

### ngGridListComponentFilterRenderer.restoreToolbarFiltersState(jsonState)
Restores the filters' state



| Param | Type |
| --- | --- |
| jsonState | <code>[ &#x27;Array&#x27; ].&lt;{id: String, dataprovider: String, operator: String, params: Object, text: String, values: Array}&gt;</code> | 


* * *

<a name="AbstractToolbarFilterUX+search"></a>

### ngGridListComponentFilterRenderer.search([searchText])
Applies all filters and executes the search



| Param | Type | Description |
| --- | --- | --- |
| [searchText] | <code>String</code> | optional searchText to search for; if not provided here, call setSearchText() to set the search criteria before performing the search |


* * *

<a name="AbstractToolbarFilterUX+setAutoApplyFilters"></a>

### ngGridListComponentFilterRenderer.setAutoApplyFilters(autoApply) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)


| Param | Type |
| --- | --- |
| autoApply | <code>Boolean</code> | 


* * *

<a name="AbstractToolbarFilterUX+setFilterValue"></a>

### ngGridListComponentFilterRenderer.setFilterValue(filter, values, operator)
Sets a filter value for the given filter



| Param | Type |
| --- | --- |
| filter | [<code>Filter</code>](#new_Filter_new) | 
| values | <code>Array</code> | 
| operator | <code>String</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterAddedCallback"></a>

### ngGridListComponentFilterRenderer.setOnFilterAddedCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a filter has been added<p>

The callback method receives the Filter object of the filter added as argument



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterApplyCallback"></a>

### ngGridListComponentFilterRenderer.setOnFilterApplyCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever the filter is applied<br>
The callback method receives an array of values, the operator and the filter as arguments



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterApplyQueryCondition"></a>

### ngGridListComponentFilterRenderer.setOnFilterApplyQueryCondition(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a query for a given filter is applied<p>
This can be used to either modify the filter before the query is created
or to enhance the provided QBSelect yourself<p>
To prevent the filter from adding criteria to the query as it would normally do, the method being
called can return <code>false</code><p>
The method called receives these parameters<ul>

<code>@param {QBSelect} qbSelect the query to enhance</code></br>
<code>@param {String} dataprovider the column/dataprovider of this filter</code></br>
<code>@param {String} operator the operator used</code></br>
<code>@param {Array} values the filter's values</code></br>
<code>@param {scopes.svyPopupFilter.AbstractPopupFilter} filter the filter object</code></br></ul>



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnFilterCreate"></a>

### ngGridListComponentFilterRenderer.setOnFilterCreate(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Allows to provide a method that will be called when the filter UI for a specific dataprovider is created<br>
That method then can create and return any filter that will then be used for this column



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | function that receives the Filter object as argument and must return a scopes.svyPopupFilter.AbstractPopupFilter |


* * *

<a name="AbstractToolbarFilterUX+setOnFilterRemovedCallback"></a>

### ngGridListComponentFilterRenderer.setOnFilterRemovedCallback(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets a callback method that is fired whenever a filter is removed



| Param | Type |
| --- | --- |
| callback | <code>function</code> | 


* * *

<a name="AbstractToolbarFilterUX+setOnSearchCommand"></a>

### ngGridListComponentFilterRenderer.setOnSearchCommand(callback) ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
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

### ngGridListComponentFilterRenderer.setSearchText() ⇒ [<code>AbstractToolbarFilterUX</code>](#new_AbstractToolbarFilterUX_new)
Sets the search text for the simple search



* * *

<a name="AbstractToolbarFilterUX+showPopupFilterPicker"></a>

### ngGridListComponentFilterRenderer.showPopupFilterPicker(target)
Shows the filter picker popup



| Param | Type |
| --- | --- |
| target | <code>RuntimeComponent</code> | 


* * *

<a name="AbstractToolbarFilterUX+autoApply"></a>

### ngGridListComponentFilterRenderer.autoApply : <code>Boolean</code>


* * *

<a name="new_NgGridListComponentFilterRenderer_new"></a>

### new NgGridListComponentFilterRenderer(listComponent, tableComponent)


| Param | Type |
| --- | --- |
| listComponent | <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist&gt;</code> \| <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist\_abs&gt;</code> | 
| tableComponent | <code>RuntimeWebComponent.&lt;aggrid-groupingtable&gt;</code> \| <code>RuntimeWebComponent.&lt;aggrid-groupingtable\_abs&gt;</code> | 


* * *

<a name="createFilterToolbar"></a>

## createFilterToolbar(listComponent, tableOrFoundSet) ⇒ [<code>NgGridListComponentFilterRenderer</code>](#NgGridListComponentFilterRenderer)
Creates a filter toolbar implementation using the custom list from the custom-rendered-components package.<br><br>

This implementation expects an NG "Data Grid" table component and a "Custom List" component.<br><br>

The filters offered from this implementation are generated from the table provided as follows:

<ul><li>any column with its <code>filterType</code> property set to TEXT will be offered as a token popup, allowing the user to enter any number of Strings to match</li>
<li>any column with its <code>filterType</code> property set to TEXT and the <code>valuelist</code> will be offered as a lookup where the user can search for and select any number of values</li>
<li>any column with its <code>filterType</code> property set to NUMBER will be offered as a number filter with a number of operators</li>
<li>any column with its <code>filterType</code> property set to DATE will be offered as a date filter with a number of operators</li></ul>

You should create a toolbar filter instance at the onLoad of your form and assign it to a form variable.

Make sure to re-direct the onClick event of the "List Component" to the toolbar.onClick(entry, index, dataTarget, event);



| Param | Type |
| --- | --- |
| listComponent | <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist&gt;</code> \| <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist\_abs&gt;</code> | 
| tableOrFoundSet | <code>RuntimeWebComponent.&lt;aggrid-groupingtable&gt;</code> \| <code>RuntimeWebComponent.&lt;aggrid-groupingtable\_abs&gt;</code> | 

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

<a name="createSimpleFilterToolbar"></a>

## createSimpleFilterToolbar(listComponent, [foundsetToFilter]) ⇒ [<code>ListComponentFilterRenderer</code>](#ListComponentFilterRenderer)
Creates a filter toolbar implementation using the custom list from the custom-rendered-components package.<br><br>

This implementation expects a "Custom List" component. An optional foundset to be filtered can be provided. If not given, the foundset of the form of the given list component is used.<br><br>

Filters to be offered need to be added via the API method <code>addFilter(titleText, dataProvider, filterType)</code>.<br><br>

You should create a toolbar filter instance at the onLoad of your form and assign it to a form variable.<br><br>

Make sure to re-direct the onClick event of the "List Component" to the toolbar.onClick(entry, index, dataTarget, event);



| Param | Type | Description |
| --- | --- | --- |
| listComponent | <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist&gt;</code> \| <code>RuntimeWebComponent.&lt;customrenderedcomponents-customlist\_abs&gt;</code> | the component to render the filter |
| [foundsetToFilter] | <code>JSFoundSet</code> | optional foundset to filter; if not provided, the foundset of the form containing the listComponent element will be filtered |

**Example**  
```js
<pre>
//keep track of toolbarFilter object in a form variable
var toolbarFilter;

//init the toolbarFilter at the onLoad.
function onLoad(event) {
 	toolbarFilter = scopes.svyToolbarFilter.createSimpleFilterToolbar(elements.filters);
 
 	var filter = toolbarFilter.addFilter('Customer', 'customerid', scopes.svyToolbarFilter.FILTER_TYPES.SELECT);
 	filter.setValueList('vlPopupCustomers');
 
		toolbarFilter.addFilter('City', 'shipcity', scopes.svyToolbarFilter.FILTER_TYPES.TOKEN);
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

<a name="getConfigSortPickerAlphabetically"></a>

## getConfigSortPickerAlphabetically() ⇒ <code>Boolean</code>
Returns true if the filter picker is sorted alphabetically


**Since**: v1.3.0  

* * *

<a name="setConfigDateDisplayFormat"></a>

## setConfigDateDisplayFormat(displayFormat)
Sets global display date format to be used



| Param | Type |
| --- | --- |
| displayFormat | <code>String</code> | 


* * *

<a name="setConfigSortPickerAlphabetically"></a>

## setConfigSortPickerAlphabetically(sortAlphabetically)
Sort the the filter picker alphabetically.
Default sort is based on column's position in grid.


**Since**: v1.3.0  

| Param | Type | Description |
| --- | --- | --- |
| sortAlphabetically | <code>Boolean</code> | Default false. |


* * *

<a name="setConfigUseNonVisibleColumns"></a>

## setConfigUseNonVisibleColumns(useNonVisibleColumns)
Use only visible columns of the grid when set to false


**Since**: v1.1.0  

| Param | Type | Description |
| --- | --- | --- |
| useNonVisibleColumns | <code>Boolean</code> | Default true. |


* * *

<a name="setPopupDefaultOperator"></a>

## setPopupDefaultOperator(formType, operator)

**Since**: v1.1.0  

| Param | Type | Description |
| --- | --- | --- |
| formType | <code>String</code> | any of the FILTER_TYPES |
| operator | <code>String</code> | the default operator to be used. Use enum value from scopes.svyToolbarFilter.OPERATOR |

**Example**  
```js
<pre>
 // change default operator for TEXT token filters.
 scopes.svyToolbarFilter.setPopupDefaultOperator(scopes.svyToolbarFilter.FILTER_TYPES.TOKEN, scopes.svyPopupFilter.OPERATOR.LIKE);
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
    * [.CHECK](#FILTER_TYPES.CHECK)
    * [.DATE](#FILTER_TYPES.DATE)
    * [.INTEGER](#FILTER_TYPES.INTEGER)
    * [.NUMBER](#FILTER_TYPES.NUMBER)
    * [.SELECT](#FILTER_TYPES.SELECT)
    * [.TOKEN](#FILTER_TYPES.TOKEN)


* * *

<a name="FILTER_TYPES.CHECK"></a>

### FILTER_TYPES.CHECK
Check filter



* * *

<a name="FILTER_TYPES.DATE"></a>

### FILTER_TYPES.DATE
Date filter



* * *

<a name="FILTER_TYPES.INTEGER"></a>

### FILTER_TYPES.INTEGER
INTEGER filter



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


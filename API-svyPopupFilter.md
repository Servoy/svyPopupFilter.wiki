## Classes

<dl>
<dt><a href="#AbstractPopupFilter">AbstractPopupFilter</a></dt>
<dd></dd>
<dt><a href="#SvyCheckFilter">SvyCheckFilter</a> ⇐ <code><a href="#AbstractPopupFilter">AbstractPopupFilter</a></code></dt>
<dd></dd>
<dt><a href="#SvyDateFilter">SvyDateFilter</a> ⇐ <code><a href="#AbstractPopupFilter">AbstractPopupFilter</a></code></dt>
<dd></dd>
<dt><a href="#SvyIntegerFilter">SvyIntegerFilter</a> ⇐ <code><a href="#AbstractPopupFilter">AbstractPopupFilter</a></code></dt>
<dd></dd>
<dt><a href="#SvyNumberFilter">SvyNumberFilter</a> ⇐ <code><a href="#AbstractPopupFilter">AbstractPopupFilter</a></code></dt>
<dd></dd>
<dt><a href="#SvySelectFilter">SvySelectFilter</a> ⇐ <code><a href="#AbstractPopupFilter">AbstractPopupFilter</a></code></dt>
<dd></dd>
<dt><a href="#SvyTokenFilter">SvyTokenFilter</a> ⇐ <code><a href="#AbstractPopupFilter">AbstractPopupFilter</a></code></dt>
<dd></dd>
</dl>

## Functions

<dl>
<dt><a href="#applyLocaleStrings">applyLocaleStrings(formName, formType)</a></dt>
<dd><p>Applies the locale strings set on svyToolbarFilter.TOOLBAR_LOCALE to the matching elements 
for the given form identifier which is one of TOOLBAR_LOCALE&#39;s main properties</p>
</dd>
<dt><a href="#createCheckFilter">createCheckFilter()</a> ⇒ <code><a href="#SvyCheckFilter">SvyCheckFilter</a></code></dt>
<dd></dd>
<dt><a href="#createDateFilter">createDateFilter()</a> ⇒ <code><a href="#SvyDateFilter">SvyDateFilter</a></code></dt>
<dd></dd>
<dt><a href="#createIntegerFilter">createIntegerFilter()</a> ⇒ <code><a href="#SvyIntegerFilter">SvyIntegerFilter</a></code></dt>
<dd></dd>
<dt><a href="#createNumberFilter">createNumberFilter()</a> ⇒ <code><a href="#SvyNumberFilter">SvyNumberFilter</a></code></dt>
<dd></dd>
<dt><a href="#createSelectFilter">createSelectFilter(dataProvider, lookup)</a> ⇒ <code><a href="#SvySelectFilter">SvySelectFilter</a></code></dt>
<dd></dd>
<dt><a href="#createTokenFilter">createTokenFilter()</a> ⇒ <code><a href="#SvyTokenFilter">SvyTokenFilter</a></code></dt>
<dd></dd>
<dt><a href="#getVersion">getVersion()</a> ⇒ <code>String</code></dt>
<dd><p>Gets the version of this module</p>
</dd>
</dl>

<a name="AbstractPopupFilter"></a>

## AbstractPopupFilter


* [AbstractPopupFilter](#AbstractPopupFilter)
    * [.addParam(param)](#AbstractPopupFilter+addParam)
    * [.clearParams()](#AbstractPopupFilter+clearParams)
    * [.createPopUp(callback)](#AbstractPopupFilter+createPopUp) ⇒ <code>plugins.window.FormPopup</code>
    * [.createWindow([x], [y], [width], [height], [jsWindowType])](#AbstractPopupFilter+createWindow) ⇒ <code>JSWindow</code>
    * [.getDataProvider()](#AbstractPopupFilter+getDataProvider) ⇒ <code>String</code>
    * [.getID()](#AbstractPopupFilter+getID) ⇒ <code>String</code>
    * [.getOperator()](#AbstractPopupFilter+getOperator) ⇒ <code>String</code>
    * [.getParams()](#AbstractPopupFilter+getParams) ⇒ <code>Array</code>
    * [.getState()](#AbstractPopupFilter+getState) ⇒ <code>Object</code>
    * [.getText()](#AbstractPopupFilter+getText) ⇒ <code>String</code>
    * [.getValues()](#AbstractPopupFilter+getValues) ⇒ <code>Array</code>
    * [.removeParam(index)](#AbstractPopupFilter+removeParam)
    * [.restoreState(jsonState)](#AbstractPopupFilter+restoreState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.setDataProvider(dataProvider)](#AbstractPopupFilter+setDataProvider)
    * [.setOperator(operator)](#AbstractPopupFilter+setOperator)
    * [.setRendererForm(popupFilterForm)](#AbstractPopupFilter+setRendererForm)
    * [.setText(text)](#AbstractPopupFilter+setText)
    * [.setValues(values)](#AbstractPopupFilter+setValues)
    * [.showModalWindow([callback], [x], [y], [width], [height])](#AbstractPopupFilter+showModalWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [.showPopUp(callback, target, [width], [height])](#AbstractPopupFilter+showPopUp)
    * [.showWindow(win, [callback])](#AbstractPopupFilter+showWindow) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>


* * *

<a name="AbstractPopupFilter+addParam"></a>

### abstractPopupFilter.addParam(param)
Add a params to be added into the onSelect callback arguments



| Param | Type |
| --- | --- |
| param | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+clearParams"></a>

### abstractPopupFilter.clearParams()
Clear the params



* * *

<a name="AbstractPopupFilter+createPopUp"></a>

### abstractPopupFilter.createPopUp(callback) ⇒ <code>plugins.window.FormPopup</code>
Creates and returns the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="AbstractPopupFilter+createWindow"></a>

### abstractPopupFilter.createWindow([x], [y], [width], [height], [jsWindowType]) ⇒ <code>JSWindow</code>
**Returns**: <code>JSWindow</code> - returns a JSWindow which can be used to show the popupFilter in it using popupFilter.showWindow(window)  


| Param | Type | Description |
| --- | --- | --- |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [jsWindowType] | <code>Number</code> | Type of window; should be an option of JSWindow, Default JSWindow.MODAL_DIALOG |


* * *

<a name="AbstractPopupFilter+getDataProvider"></a>

### abstractPopupFilter.getDataProvider() ⇒ <code>String</code>
Gets the popupFilter dataprovider



* * *

<a name="AbstractPopupFilter+getID"></a>

### abstractPopupFilter.getID() ⇒ <code>String</code>
Gets the filter name



* * *

<a name="AbstractPopupFilter+getOperator"></a>

### abstractPopupFilter.getOperator() ⇒ <code>String</code>


* * *

<a name="AbstractPopupFilter+getParams"></a>

### abstractPopupFilter.getParams() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+getState"></a>

### abstractPopupFilter.getState() ⇒ <code>Object</code>


* * *

<a name="AbstractPopupFilter+getText"></a>

### abstractPopupFilter.getText() ⇒ <code>String</code>
Gets the popupFilter text



* * *

<a name="AbstractPopupFilter+getValues"></a>

### abstractPopupFilter.getValues() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+removeParam"></a>

### abstractPopupFilter.removeParam(index)
Removes a param at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="AbstractPopupFilter+restoreState"></a>

### abstractPopupFilter.restoreState(jsonState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)


| Param | Type |
| --- | --- |
| jsonState | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+setDataProvider"></a>

### abstractPopupFilter.setDataProvider(dataProvider)
Sets the popupFilter dataprovider



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setOperator"></a>

### abstractPopupFilter.setOperator(operator)


| Param | Type | Description |
| --- | --- | --- |
| operator | <code>String</code> | a value from scopes.svyPopupFilter.OPERATOR |


* * *

<a name="AbstractPopupFilter+setRendererForm"></a>

### abstractPopupFilter.setRendererForm(popupFilterForm)


| Param | Type |
| --- | --- |
| popupFilterForm | [<code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code>](#AbstractPopupFilter) \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | 


* * *

<a name="AbstractPopupFilter+setText"></a>

### abstractPopupFilter.setText(text)
Sets the popupFilter text



| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setValues"></a>

### abstractPopupFilter.setValues(values)


| Param | Type |
| --- | --- |
| values | <code>Array</code> | 


* * *

<a name="AbstractPopupFilter+showModalWindow"></a>

### abstractPopupFilter.showModalWindow([callback], [x], [y], [width], [height]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a modal Window

**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showPopUp"></a>

### abstractPopupFilter.showPopUp(callback, target, [width], [height])
Shows the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showWindow"></a>

### abstractPopupFilter.showWindow(win, [callback]) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a Window

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| win | <code>JSWindow</code> | the JSWindow object to show |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="SvyCheckFilter"></a>

## SvyCheckFilter ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
**Extends**: [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)  


* [SvyCheckFilter](#SvyCheckFilter) ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.addParam(param)](#AbstractPopupFilter+addParam)
    * [.clearParams()](#AbstractPopupFilter+clearParams)
    * [.createPopUp(callback)](#AbstractPopupFilter+createPopUp) ⇒ <code>plugins.window.FormPopup</code>
    * [.createWindow([x], [y], [width], [height], [jsWindowType])](#AbstractPopupFilter+createWindow) ⇒ <code>JSWindow</code>
    * [.getDataProvider()](#AbstractPopupFilter+getDataProvider) ⇒ <code>String</code>
    * [.getID()](#AbstractPopupFilter+getID) ⇒ <code>String</code>
    * [.getOperator()](#AbstractPopupFilter+getOperator) ⇒ <code>String</code>
    * [.getParams()](#AbstractPopupFilter+getParams) ⇒ <code>Array</code>
    * [.getState()](#AbstractPopupFilter+getState) ⇒ <code>Object</code>
    * [.getText()](#AbstractPopupFilter+getText) ⇒ <code>String</code>
    * [.getValues()](#AbstractPopupFilter+getValues) ⇒ <code>Array</code>
    * [.removeParam(index)](#AbstractPopupFilter+removeParam)
    * [.restoreState(jsonState)](#AbstractPopupFilter+restoreState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.setDataProvider(dataProvider)](#AbstractPopupFilter+setDataProvider)
    * [.setOperator(operator)](#AbstractPopupFilter+setOperator)
    * [.setRendererForm(popupFilterForm)](#AbstractPopupFilter+setRendererForm)
    * [.setText(text)](#AbstractPopupFilter+setText)
    * [.setValues(values)](#AbstractPopupFilter+setValues)
    * [.showModalWindow([callback], [x], [y], [width], [height])](#AbstractPopupFilter+showModalWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [.showPopUp(callback, target, [width], [height])](#AbstractPopupFilter+showPopUp)
    * [.showWindow(win, [callback])](#AbstractPopupFilter+showWindow) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>


* * *

<a name="AbstractPopupFilter+addParam"></a>

### svyCheckFilter.addParam(param)
Add a params to be added into the onSelect callback arguments



| Param | Type |
| --- | --- |
| param | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+clearParams"></a>

### svyCheckFilter.clearParams()
Clear the params



* * *

<a name="AbstractPopupFilter+createPopUp"></a>

### svyCheckFilter.createPopUp(callback) ⇒ <code>plugins.window.FormPopup</code>
Creates and returns the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="AbstractPopupFilter+createWindow"></a>

### svyCheckFilter.createWindow([x], [y], [width], [height], [jsWindowType]) ⇒ <code>JSWindow</code>
**Returns**: <code>JSWindow</code> - returns a JSWindow which can be used to show the popupFilter in it using popupFilter.showWindow(window)  


| Param | Type | Description |
| --- | --- | --- |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [jsWindowType] | <code>Number</code> | Type of window; should be an option of JSWindow, Default JSWindow.MODAL_DIALOG |


* * *

<a name="AbstractPopupFilter+getDataProvider"></a>

### svyCheckFilter.getDataProvider() ⇒ <code>String</code>
Gets the popupFilter dataprovider



* * *

<a name="AbstractPopupFilter+getID"></a>

### svyCheckFilter.getID() ⇒ <code>String</code>
Gets the filter name



* * *

<a name="AbstractPopupFilter+getOperator"></a>

### svyCheckFilter.getOperator() ⇒ <code>String</code>


* * *

<a name="AbstractPopupFilter+getParams"></a>

### svyCheckFilter.getParams() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+getState"></a>

### svyCheckFilter.getState() ⇒ <code>Object</code>


* * *

<a name="AbstractPopupFilter+getText"></a>

### svyCheckFilter.getText() ⇒ <code>String</code>
Gets the popupFilter text



* * *

<a name="AbstractPopupFilter+getValues"></a>

### svyCheckFilter.getValues() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+removeParam"></a>

### svyCheckFilter.removeParam(index)
Removes a param at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="AbstractPopupFilter+restoreState"></a>

### svyCheckFilter.restoreState(jsonState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)


| Param | Type |
| --- | --- |
| jsonState | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+setDataProvider"></a>

### svyCheckFilter.setDataProvider(dataProvider)
Sets the popupFilter dataprovider



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setOperator"></a>

### svyCheckFilter.setOperator(operator)


| Param | Type | Description |
| --- | --- | --- |
| operator | <code>String</code> | a value from scopes.svyPopupFilter.OPERATOR |


* * *

<a name="AbstractPopupFilter+setRendererForm"></a>

### svyCheckFilter.setRendererForm(popupFilterForm)


| Param | Type |
| --- | --- |
| popupFilterForm | [<code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code>](#AbstractPopupFilter) \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | 


* * *

<a name="AbstractPopupFilter+setText"></a>

### svyCheckFilter.setText(text)
Sets the popupFilter text



| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setValues"></a>

### svyCheckFilter.setValues(values)


| Param | Type |
| --- | --- |
| values | <code>Array</code> | 


* * *

<a name="AbstractPopupFilter+showModalWindow"></a>

### svyCheckFilter.showModalWindow([callback], [x], [y], [width], [height]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a modal Window

**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showPopUp"></a>

### svyCheckFilter.showPopUp(callback, target, [width], [height])
Shows the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showWindow"></a>

### svyCheckFilter.showWindow(win, [callback]) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a Window

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| win | <code>JSWindow</code> | the JSWindow object to show |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="SvyDateFilter"></a>

## SvyDateFilter ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
**Extends**: [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)  


* [SvyDateFilter](#SvyDateFilter) ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.addParam(param)](#AbstractPopupFilter+addParam)
    * [.clearParams()](#AbstractPopupFilter+clearParams)
    * [.createPopUp(callback)](#AbstractPopupFilter+createPopUp) ⇒ <code>plugins.window.FormPopup</code>
    * [.createWindow([x], [y], [width], [height], [jsWindowType])](#AbstractPopupFilter+createWindow) ⇒ <code>JSWindow</code>
    * [.getDataProvider()](#AbstractPopupFilter+getDataProvider) ⇒ <code>String</code>
    * [.getID()](#AbstractPopupFilter+getID) ⇒ <code>String</code>
    * [.getOperator()](#AbstractPopupFilter+getOperator) ⇒ <code>String</code>
    * [.getParams()](#AbstractPopupFilter+getParams) ⇒ <code>Array</code>
    * [.getState()](#AbstractPopupFilter+getState) ⇒ <code>Object</code>
    * [.getText()](#AbstractPopupFilter+getText) ⇒ <code>String</code>
    * [.getValues()](#AbstractPopupFilter+getValues) ⇒ <code>Array</code>
    * [.removeParam(index)](#AbstractPopupFilter+removeParam)
    * [.restoreState(jsonState)](#AbstractPopupFilter+restoreState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.setDataProvider(dataProvider)](#AbstractPopupFilter+setDataProvider)
    * [.setOperator(operator)](#AbstractPopupFilter+setOperator)
    * [.setRendererForm(popupFilterForm)](#AbstractPopupFilter+setRendererForm)
    * [.setText(text)](#AbstractPopupFilter+setText)
    * [.setValues(values)](#AbstractPopupFilter+setValues)
    * [.showModalWindow([callback], [x], [y], [width], [height])](#AbstractPopupFilter+showModalWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [.showPopUp(callback, target, [width], [height])](#AbstractPopupFilter+showPopUp)
    * [.showWindow(win, [callback])](#AbstractPopupFilter+showWindow) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>


* * *

<a name="AbstractPopupFilter+addParam"></a>

### svyDateFilter.addParam(param)
Add a params to be added into the onSelect callback arguments



| Param | Type |
| --- | --- |
| param | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+clearParams"></a>

### svyDateFilter.clearParams()
Clear the params



* * *

<a name="AbstractPopupFilter+createPopUp"></a>

### svyDateFilter.createPopUp(callback) ⇒ <code>plugins.window.FormPopup</code>
Creates and returns the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="AbstractPopupFilter+createWindow"></a>

### svyDateFilter.createWindow([x], [y], [width], [height], [jsWindowType]) ⇒ <code>JSWindow</code>
**Returns**: <code>JSWindow</code> - returns a JSWindow which can be used to show the popupFilter in it using popupFilter.showWindow(window)  


| Param | Type | Description |
| --- | --- | --- |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [jsWindowType] | <code>Number</code> | Type of window; should be an option of JSWindow, Default JSWindow.MODAL_DIALOG |


* * *

<a name="AbstractPopupFilter+getDataProvider"></a>

### svyDateFilter.getDataProvider() ⇒ <code>String</code>
Gets the popupFilter dataprovider



* * *

<a name="AbstractPopupFilter+getID"></a>

### svyDateFilter.getID() ⇒ <code>String</code>
Gets the filter name



* * *

<a name="AbstractPopupFilter+getOperator"></a>

### svyDateFilter.getOperator() ⇒ <code>String</code>


* * *

<a name="AbstractPopupFilter+getParams"></a>

### svyDateFilter.getParams() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+getState"></a>

### svyDateFilter.getState() ⇒ <code>Object</code>


* * *

<a name="AbstractPopupFilter+getText"></a>

### svyDateFilter.getText() ⇒ <code>String</code>
Gets the popupFilter text



* * *

<a name="AbstractPopupFilter+getValues"></a>

### svyDateFilter.getValues() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+removeParam"></a>

### svyDateFilter.removeParam(index)
Removes a param at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="AbstractPopupFilter+restoreState"></a>

### svyDateFilter.restoreState(jsonState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)


| Param | Type |
| --- | --- |
| jsonState | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+setDataProvider"></a>

### svyDateFilter.setDataProvider(dataProvider)
Sets the popupFilter dataprovider



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setOperator"></a>

### svyDateFilter.setOperator(operator)


| Param | Type | Description |
| --- | --- | --- |
| operator | <code>String</code> | a value from scopes.svyPopupFilter.OPERATOR |


* * *

<a name="AbstractPopupFilter+setRendererForm"></a>

### svyDateFilter.setRendererForm(popupFilterForm)


| Param | Type |
| --- | --- |
| popupFilterForm | [<code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code>](#AbstractPopupFilter) \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | 


* * *

<a name="AbstractPopupFilter+setText"></a>

### svyDateFilter.setText(text)
Sets the popupFilter text



| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setValues"></a>

### svyDateFilter.setValues(values)


| Param | Type |
| --- | --- |
| values | <code>Array</code> | 


* * *

<a name="AbstractPopupFilter+showModalWindow"></a>

### svyDateFilter.showModalWindow([callback], [x], [y], [width], [height]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a modal Window

**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showPopUp"></a>

### svyDateFilter.showPopUp(callback, target, [width], [height])
Shows the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showWindow"></a>

### svyDateFilter.showWindow(win, [callback]) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a Window

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| win | <code>JSWindow</code> | the JSWindow object to show |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="SvyIntegerFilter"></a>

## SvyIntegerFilter ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
**Extends**: [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)  


* [SvyIntegerFilter](#SvyIntegerFilter) ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.addParam(param)](#AbstractPopupFilter+addParam)
    * [.clearParams()](#AbstractPopupFilter+clearParams)
    * [.createPopUp(callback)](#AbstractPopupFilter+createPopUp) ⇒ <code>plugins.window.FormPopup</code>
    * [.createWindow([x], [y], [width], [height], [jsWindowType])](#AbstractPopupFilter+createWindow) ⇒ <code>JSWindow</code>
    * [.getDataProvider()](#AbstractPopupFilter+getDataProvider) ⇒ <code>String</code>
    * [.getID()](#AbstractPopupFilter+getID) ⇒ <code>String</code>
    * [.getOperator()](#AbstractPopupFilter+getOperator) ⇒ <code>String</code>
    * [.getParams()](#AbstractPopupFilter+getParams) ⇒ <code>Array</code>
    * [.getState()](#AbstractPopupFilter+getState) ⇒ <code>Object</code>
    * [.getText()](#AbstractPopupFilter+getText) ⇒ <code>String</code>
    * [.getValues()](#AbstractPopupFilter+getValues) ⇒ <code>Array</code>
    * [.removeParam(index)](#AbstractPopupFilter+removeParam)
    * [.restoreState(jsonState)](#AbstractPopupFilter+restoreState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.setDataProvider(dataProvider)](#AbstractPopupFilter+setDataProvider)
    * [.setOperator(operator)](#AbstractPopupFilter+setOperator)
    * [.setRendererForm(popupFilterForm)](#AbstractPopupFilter+setRendererForm)
    * [.setText(text)](#AbstractPopupFilter+setText)
    * [.setValues(values)](#AbstractPopupFilter+setValues)
    * [.showModalWindow([callback], [x], [y], [width], [height])](#AbstractPopupFilter+showModalWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [.showPopUp(callback, target, [width], [height])](#AbstractPopupFilter+showPopUp)
    * [.showWindow(win, [callback])](#AbstractPopupFilter+showWindow) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>


* * *

<a name="AbstractPopupFilter+addParam"></a>

### svyIntegerFilter.addParam(param)
Add a params to be added into the onSelect callback arguments



| Param | Type |
| --- | --- |
| param | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+clearParams"></a>

### svyIntegerFilter.clearParams()
Clear the params



* * *

<a name="AbstractPopupFilter+createPopUp"></a>

### svyIntegerFilter.createPopUp(callback) ⇒ <code>plugins.window.FormPopup</code>
Creates and returns the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="AbstractPopupFilter+createWindow"></a>

### svyIntegerFilter.createWindow([x], [y], [width], [height], [jsWindowType]) ⇒ <code>JSWindow</code>
**Returns**: <code>JSWindow</code> - returns a JSWindow which can be used to show the popupFilter in it using popupFilter.showWindow(window)  


| Param | Type | Description |
| --- | --- | --- |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [jsWindowType] | <code>Number</code> | Type of window; should be an option of JSWindow, Default JSWindow.MODAL_DIALOG |


* * *

<a name="AbstractPopupFilter+getDataProvider"></a>

### svyIntegerFilter.getDataProvider() ⇒ <code>String</code>
Gets the popupFilter dataprovider



* * *

<a name="AbstractPopupFilter+getID"></a>

### svyIntegerFilter.getID() ⇒ <code>String</code>
Gets the filter name



* * *

<a name="AbstractPopupFilter+getOperator"></a>

### svyIntegerFilter.getOperator() ⇒ <code>String</code>


* * *

<a name="AbstractPopupFilter+getParams"></a>

### svyIntegerFilter.getParams() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+getState"></a>

### svyIntegerFilter.getState() ⇒ <code>Object</code>


* * *

<a name="AbstractPopupFilter+getText"></a>

### svyIntegerFilter.getText() ⇒ <code>String</code>
Gets the popupFilter text



* * *

<a name="AbstractPopupFilter+getValues"></a>

### svyIntegerFilter.getValues() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+removeParam"></a>

### svyIntegerFilter.removeParam(index)
Removes a param at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="AbstractPopupFilter+restoreState"></a>

### svyIntegerFilter.restoreState(jsonState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)


| Param | Type |
| --- | --- |
| jsonState | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+setDataProvider"></a>

### svyIntegerFilter.setDataProvider(dataProvider)
Sets the popupFilter dataprovider



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setOperator"></a>

### svyIntegerFilter.setOperator(operator)


| Param | Type | Description |
| --- | --- | --- |
| operator | <code>String</code> | a value from scopes.svyPopupFilter.OPERATOR |


* * *

<a name="AbstractPopupFilter+setRendererForm"></a>

### svyIntegerFilter.setRendererForm(popupFilterForm)


| Param | Type |
| --- | --- |
| popupFilterForm | [<code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code>](#AbstractPopupFilter) \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | 


* * *

<a name="AbstractPopupFilter+setText"></a>

### svyIntegerFilter.setText(text)
Sets the popupFilter text



| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setValues"></a>

### svyIntegerFilter.setValues(values)


| Param | Type |
| --- | --- |
| values | <code>Array</code> | 


* * *

<a name="AbstractPopupFilter+showModalWindow"></a>

### svyIntegerFilter.showModalWindow([callback], [x], [y], [width], [height]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a modal Window

**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showPopUp"></a>

### svyIntegerFilter.showPopUp(callback, target, [width], [height])
Shows the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showWindow"></a>

### svyIntegerFilter.showWindow(win, [callback]) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a Window

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| win | <code>JSWindow</code> | the JSWindow object to show |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="SvyNumberFilter"></a>

## SvyNumberFilter ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
**Extends**: [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)  


* [SvyNumberFilter](#SvyNumberFilter) ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.addParam(param)](#AbstractPopupFilter+addParam)
    * [.clearParams()](#AbstractPopupFilter+clearParams)
    * [.createPopUp(callback)](#AbstractPopupFilter+createPopUp) ⇒ <code>plugins.window.FormPopup</code>
    * [.createWindow([x], [y], [width], [height], [jsWindowType])](#AbstractPopupFilter+createWindow) ⇒ <code>JSWindow</code>
    * [.getDataProvider()](#AbstractPopupFilter+getDataProvider) ⇒ <code>String</code>
    * [.getID()](#AbstractPopupFilter+getID) ⇒ <code>String</code>
    * [.getOperator()](#AbstractPopupFilter+getOperator) ⇒ <code>String</code>
    * [.getParams()](#AbstractPopupFilter+getParams) ⇒ <code>Array</code>
    * [.getState()](#AbstractPopupFilter+getState) ⇒ <code>Object</code>
    * [.getText()](#AbstractPopupFilter+getText) ⇒ <code>String</code>
    * [.getValues()](#AbstractPopupFilter+getValues) ⇒ <code>Array</code>
    * [.removeParam(index)](#AbstractPopupFilter+removeParam)
    * [.restoreState(jsonState)](#AbstractPopupFilter+restoreState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.setDataProvider(dataProvider)](#AbstractPopupFilter+setDataProvider)
    * [.setOperator(operator)](#AbstractPopupFilter+setOperator)
    * [.setRendererForm(popupFilterForm)](#AbstractPopupFilter+setRendererForm)
    * [.setText(text)](#AbstractPopupFilter+setText)
    * [.setValues(values)](#AbstractPopupFilter+setValues)
    * [.showModalWindow([callback], [x], [y], [width], [height])](#AbstractPopupFilter+showModalWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [.showPopUp(callback, target, [width], [height])](#AbstractPopupFilter+showPopUp)
    * [.showWindow(win, [callback])](#AbstractPopupFilter+showWindow) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>


* * *

<a name="AbstractPopupFilter+addParam"></a>

### svyNumberFilter.addParam(param)
Add a params to be added into the onSelect callback arguments



| Param | Type |
| --- | --- |
| param | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+clearParams"></a>

### svyNumberFilter.clearParams()
Clear the params



* * *

<a name="AbstractPopupFilter+createPopUp"></a>

### svyNumberFilter.createPopUp(callback) ⇒ <code>plugins.window.FormPopup</code>
Creates and returns the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="AbstractPopupFilter+createWindow"></a>

### svyNumberFilter.createWindow([x], [y], [width], [height], [jsWindowType]) ⇒ <code>JSWindow</code>
**Returns**: <code>JSWindow</code> - returns a JSWindow which can be used to show the popupFilter in it using popupFilter.showWindow(window)  


| Param | Type | Description |
| --- | --- | --- |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [jsWindowType] | <code>Number</code> | Type of window; should be an option of JSWindow, Default JSWindow.MODAL_DIALOG |


* * *

<a name="AbstractPopupFilter+getDataProvider"></a>

### svyNumberFilter.getDataProvider() ⇒ <code>String</code>
Gets the popupFilter dataprovider



* * *

<a name="AbstractPopupFilter+getID"></a>

### svyNumberFilter.getID() ⇒ <code>String</code>
Gets the filter name



* * *

<a name="AbstractPopupFilter+getOperator"></a>

### svyNumberFilter.getOperator() ⇒ <code>String</code>


* * *

<a name="AbstractPopupFilter+getParams"></a>

### svyNumberFilter.getParams() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+getState"></a>

### svyNumberFilter.getState() ⇒ <code>Object</code>


* * *

<a name="AbstractPopupFilter+getText"></a>

### svyNumberFilter.getText() ⇒ <code>String</code>
Gets the popupFilter text



* * *

<a name="AbstractPopupFilter+getValues"></a>

### svyNumberFilter.getValues() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+removeParam"></a>

### svyNumberFilter.removeParam(index)
Removes a param at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="AbstractPopupFilter+restoreState"></a>

### svyNumberFilter.restoreState(jsonState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)


| Param | Type |
| --- | --- |
| jsonState | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+setDataProvider"></a>

### svyNumberFilter.setDataProvider(dataProvider)
Sets the popupFilter dataprovider



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setOperator"></a>

### svyNumberFilter.setOperator(operator)


| Param | Type | Description |
| --- | --- | --- |
| operator | <code>String</code> | a value from scopes.svyPopupFilter.OPERATOR |


* * *

<a name="AbstractPopupFilter+setRendererForm"></a>

### svyNumberFilter.setRendererForm(popupFilterForm)


| Param | Type |
| --- | --- |
| popupFilterForm | [<code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code>](#AbstractPopupFilter) \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | 


* * *

<a name="AbstractPopupFilter+setText"></a>

### svyNumberFilter.setText(text)
Sets the popupFilter text



| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setValues"></a>

### svyNumberFilter.setValues(values)


| Param | Type |
| --- | --- |
| values | <code>Array</code> | 


* * *

<a name="AbstractPopupFilter+showModalWindow"></a>

### svyNumberFilter.showModalWindow([callback], [x], [y], [width], [height]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a modal Window

**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showPopUp"></a>

### svyNumberFilter.showPopUp(callback, target, [width], [height])
Shows the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showWindow"></a>

### svyNumberFilter.showWindow(win, [callback]) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a Window

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| win | <code>JSWindow</code> | the JSWindow object to show |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="SvySelectFilter"></a>

## SvySelectFilter ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
**Extends**: [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)  


* [SvySelectFilter](#SvySelectFilter) ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.addParam(param)](#AbstractPopupFilter+addParam)
    * [.clearParams()](#AbstractPopupFilter+clearParams)
    * [.createPopUp(callback)](#SvySelectFilter+createPopUp) ⇒ <code>plugins.window.FormPopup</code>
    * [.createWindow([x], [y], [width], [height], [jsWindowType])](#SvySelectFilter+createWindow) ⇒ <code>JSWindow</code>
    * [.getDataProvider()](#AbstractPopupFilter+getDataProvider) ⇒ <code>String</code>
    * [.getID()](#AbstractPopupFilter+getID) ⇒ <code>String</code>
    * [.getLookup()](#SvySelectFilter+getLookup) ⇒ <code>scopes.svyLookup.Lookup</code>
    * [.getOperator()](#AbstractPopupFilter+getOperator) ⇒ <code>String</code>
    * [.getParams()](#AbstractPopupFilter+getParams) ⇒ <code>Array</code>
    * [.getState()](#SvySelectFilter+getState) ⇒ <code>Object</code>
    * [.getText()](#AbstractPopupFilter+getText) ⇒ <code>String</code>
    * [.getValues()](#AbstractPopupFilter+getValues) ⇒ <code>Array</code>
    * [.removeParam(index)](#AbstractPopupFilter+removeParam)
    * [.restoreState(jsonState)](#SvySelectFilter+restoreState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.setDataProvider(dataProvider)](#AbstractPopupFilter+setDataProvider)
    * [.setOperator(operator)](#AbstractPopupFilter+setOperator)
    * [.setRendererForm(popupFilterForm)](#AbstractPopupFilter+setRendererForm)
    * [.setText(text)](#AbstractPopupFilter+setText)
    * [.setValues(values)](#SvySelectFilter+setValues)
    * [.showModalWindow([callback], [x], [y], [width], [height])](#SvySelectFilter+showModalWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [.showPopUp(callback, target, [width], [height])](#SvySelectFilter+showPopUp)
    * [.showWindow(win, [callback])](#SvySelectFilter+showWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [new SvySelectFilter(dataProvider, lookup)](#new_SvySelectFilter_new)


* * *

<a name="AbstractPopupFilter+addParam"></a>

### svySelectFilter.addParam(param)
Add a params to be added into the onSelect callback arguments



| Param | Type |
| --- | --- |
| param | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+clearParams"></a>

### svySelectFilter.clearParams()
Clear the params



* * *

<a name="SvySelectFilter+createPopUp"></a>

### svySelectFilter.createPopUp(callback) ⇒ <code>plugins.window.FormPopup</code>
Creates and returns the popupFilter

**Overrides**: [<code>createPopUp</code>](#AbstractPopupFilter+createPopUp)  


| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="SvySelectFilter+createWindow"></a>

### svySelectFilter.createWindow([x], [y], [width], [height], [jsWindowType]) ⇒ <code>JSWindow</code>
**Overrides**: [<code>createWindow</code>](#AbstractPopupFilter+createWindow)  
**Returns**: <code>JSWindow</code> - returns a JSWindow which can be used to show the popupFilter in it using popupFilter.showWindow(window)  


| Param | Type | Description |
| --- | --- | --- |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [jsWindowType] | <code>Number</code> | Type of window; should be an option of JSWindow, Default JSWindow.MODAL_DIALOG |


* * *

<a name="AbstractPopupFilter+getDataProvider"></a>

### svySelectFilter.getDataProvider() ⇒ <code>String</code>
Gets the popupFilter dataprovider



* * *

<a name="AbstractPopupFilter+getID"></a>

### svySelectFilter.getID() ⇒ <code>String</code>
Gets the filter name



* * *

<a name="SvySelectFilter+getLookup"></a>

### svySelectFilter.getLookup() ⇒ <code>scopes.svyLookup.Lookup</code>


* * *

<a name="AbstractPopupFilter+getOperator"></a>

### svySelectFilter.getOperator() ⇒ <code>String</code>


* * *

<a name="AbstractPopupFilter+getParams"></a>

### svySelectFilter.getParams() ⇒ <code>Array</code>


* * *

<a name="SvySelectFilter+getState"></a>

### svySelectFilter.getState() ⇒ <code>Object</code>
**Overrides**: [<code>getState</code>](#AbstractPopupFilter+getState)  


* * *

<a name="AbstractPopupFilter+getText"></a>

### svySelectFilter.getText() ⇒ <code>String</code>
Gets the popupFilter text



* * *

<a name="AbstractPopupFilter+getValues"></a>

### svySelectFilter.getValues() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+removeParam"></a>

### svySelectFilter.removeParam(index)
Removes a param at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="SvySelectFilter+restoreState"></a>

### svySelectFilter.restoreState(jsonState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
**Overrides**: [<code>restoreState</code>](#AbstractPopupFilter+restoreState)  


| Param | Type |
| --- | --- |
| jsonState | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+setDataProvider"></a>

### svySelectFilter.setDataProvider(dataProvider)
Sets the popupFilter dataprovider



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setOperator"></a>

### svySelectFilter.setOperator(operator)


| Param | Type | Description |
| --- | --- | --- |
| operator | <code>String</code> | a value from scopes.svyPopupFilter.OPERATOR |


* * *

<a name="AbstractPopupFilter+setRendererForm"></a>

### svySelectFilter.setRendererForm(popupFilterForm)


| Param | Type |
| --- | --- |
| popupFilterForm | [<code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code>](#AbstractPopupFilter) \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | 


* * *

<a name="AbstractPopupFilter+setText"></a>

### svySelectFilter.setText(text)
Sets the popupFilter text



| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="SvySelectFilter+setValues"></a>

### svySelectFilter.setValues(values)
**Overrides**: [<code>setValues</code>](#AbstractPopupFilter+setValues)  


| Param | Type |
| --- | --- |
| values | <code>Array</code> | 


* * *

<a name="SvySelectFilter+showModalWindow"></a>

### svySelectFilter.showModalWindow([callback], [x], [y], [width], [height]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a modal Window

**Overrides**: [<code>showModalWindow</code>](#AbstractPopupFilter+showModalWindow)  
**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="SvySelectFilter+showPopUp"></a>

### svySelectFilter.showPopUp(callback, target, [width], [height])
Shows the popupFilter

**Overrides**: [<code>showPopUp</code>](#AbstractPopupFilter+showPopUp)  


| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="SvySelectFilter+showWindow"></a>

### svySelectFilter.showWindow(win, [callback]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a Window

**Overrides**: [<code>showWindow</code>](#AbstractPopupFilter+showWindow)  
**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| win | <code>JSWindow</code> | the JSWindow object to show |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<String|Date|Number>} popupFilterValues, {String} operator , {AbstractPopupFilter} popupFilter |


* * *

<a name="new_SvySelectFilter_new"></a>

### new SvySelectFilter(dataProvider, lookup)


| Param | Type | Description |
| --- | --- | --- |
| dataProvider | <code>String</code> | will override the lookupDataProvider |
| lookup | <code>scopes.svyLookup.Lookup</code> |  |


* * *

<a name="SvyTokenFilter"></a>

## SvyTokenFilter ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
**Extends**: [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)  


* [SvyTokenFilter](#SvyTokenFilter) ⇐ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.addParam(param)](#AbstractPopupFilter+addParam)
    * [.clearParams()](#AbstractPopupFilter+clearParams)
    * [.createPopUp(callback)](#AbstractPopupFilter+createPopUp) ⇒ <code>plugins.window.FormPopup</code>
    * [.createWindow([x], [y], [width], [height], [jsWindowType])](#AbstractPopupFilter+createWindow) ⇒ <code>JSWindow</code>
    * [.getDataProvider()](#AbstractPopupFilter+getDataProvider) ⇒ <code>String</code>
    * [.getID()](#AbstractPopupFilter+getID) ⇒ <code>String</code>
    * [.getOperator()](#AbstractPopupFilter+getOperator) ⇒ <code>String</code>
    * [.getParams()](#AbstractPopupFilter+getParams) ⇒ <code>Array</code>
    * [.getState()](#AbstractPopupFilter+getState) ⇒ <code>Object</code>
    * [.getText()](#AbstractPopupFilter+getText) ⇒ <code>String</code>
    * [.getValues()](#AbstractPopupFilter+getValues) ⇒ <code>Array</code>
    * [.removeParam(index)](#AbstractPopupFilter+removeParam)
    * [.restoreState(jsonState)](#AbstractPopupFilter+restoreState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)
    * [.setDataProvider(dataProvider)](#AbstractPopupFilter+setDataProvider)
    * [.setOperator(operator)](#AbstractPopupFilter+setOperator)
    * [.setRendererForm(popupFilterForm)](#AbstractPopupFilter+setRendererForm)
    * [.setText(text)](#AbstractPopupFilter+setText)
    * [.setValues(values)](#AbstractPopupFilter+setValues)
    * [.showModalWindow([callback], [x], [y], [width], [height])](#AbstractPopupFilter+showModalWindow) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
    * [.showPopUp(callback, target, [width], [height])](#AbstractPopupFilter+showPopUp)
    * [.showWindow(win, [callback])](#AbstractPopupFilter+showWindow) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>


* * *

<a name="AbstractPopupFilter+addParam"></a>

### svyTokenFilter.addParam(param)
Add a params to be added into the onSelect callback arguments



| Param | Type |
| --- | --- |
| param | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+clearParams"></a>

### svyTokenFilter.clearParams()
Clear the params



* * *

<a name="AbstractPopupFilter+createPopUp"></a>

### svyTokenFilter.createPopUp(callback) ⇒ <code>plugins.window.FormPopup</code>
Creates and returns the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="AbstractPopupFilter+createWindow"></a>

### svyTokenFilter.createWindow([x], [y], [width], [height], [jsWindowType]) ⇒ <code>JSWindow</code>
**Returns**: <code>JSWindow</code> - returns a JSWindow which can be used to show the popupFilter in it using popupFilter.showWindow(window)  


| Param | Type | Description |
| --- | --- | --- |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the pop-up. Optional. Default is component width |
| [height] | <code>Number</code> | The height of the pop-up. Optional. Default is form height. |
| [jsWindowType] | <code>Number</code> | Type of window; should be an option of JSWindow, Default JSWindow.MODAL_DIALOG |


* * *

<a name="AbstractPopupFilter+getDataProvider"></a>

### svyTokenFilter.getDataProvider() ⇒ <code>String</code>
Gets the popupFilter dataprovider



* * *

<a name="AbstractPopupFilter+getID"></a>

### svyTokenFilter.getID() ⇒ <code>String</code>
Gets the filter name



* * *

<a name="AbstractPopupFilter+getOperator"></a>

### svyTokenFilter.getOperator() ⇒ <code>String</code>


* * *

<a name="AbstractPopupFilter+getParams"></a>

### svyTokenFilter.getParams() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+getState"></a>

### svyTokenFilter.getState() ⇒ <code>Object</code>


* * *

<a name="AbstractPopupFilter+getText"></a>

### svyTokenFilter.getText() ⇒ <code>String</code>
Gets the popupFilter text



* * *

<a name="AbstractPopupFilter+getValues"></a>

### svyTokenFilter.getValues() ⇒ <code>Array</code>


* * *

<a name="AbstractPopupFilter+removeParam"></a>

### svyTokenFilter.removeParam(index)
Removes a param at the specified index



| Param | Type |
| --- | --- |
| index | <code>Number</code> | 


* * *

<a name="AbstractPopupFilter+restoreState"></a>

### svyTokenFilter.restoreState(jsonState) ⇒ [<code>AbstractPopupFilter</code>](#AbstractPopupFilter)


| Param | Type |
| --- | --- |
| jsonState | <code>Object</code> | 


* * *

<a name="AbstractPopupFilter+setDataProvider"></a>

### svyTokenFilter.setDataProvider(dataProvider)
Sets the popupFilter dataprovider



| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setOperator"></a>

### svyTokenFilter.setOperator(operator)


| Param | Type | Description |
| --- | --- | --- |
| operator | <code>String</code> | a value from scopes.svyPopupFilter.OPERATOR |


* * *

<a name="AbstractPopupFilter+setRendererForm"></a>

### svyTokenFilter.setRendererForm(popupFilterForm)


| Param | Type |
| --- | --- |
| popupFilterForm | [<code>RuntimeForm.&lt;AbstractPopupFilter&gt;</code>](#AbstractPopupFilter) \| <code>RuntimeForm.&lt;AbstractLookup&gt;</code> | 


* * *

<a name="AbstractPopupFilter+setText"></a>

### svyTokenFilter.setText(text)
Sets the popupFilter text



| Param | Type |
| --- | --- |
| text | <code>String</code> | 


* * *

<a name="AbstractPopupFilter+setValues"></a>

### svyTokenFilter.setValues(values)


| Param | Type |
| --- | --- |
| values | <code>Array</code> | 


* * *

<a name="AbstractPopupFilter+showModalWindow"></a>

### svyTokenFilter.showModalWindow([callback], [x], [y], [width], [height]) ⇒ <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a modal Window

**Returns**: <code>Array.&lt;JSRecord&gt;</code> \| <code>Array.&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| [x] | <code>Number</code> |  |
| [y] | <code>Number</code> |  |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showPopUp"></a>

### svyTokenFilter.showPopUp(callback, target, [width], [height])
Shows the popupFilter



| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |
| target | <code>RuntimeComponent</code> | The component to show relative to |
| [width] | <code>Number</code> | The width of the popupFilter. Optional. Default is same as target component |
| [height] | <code>Number</code> | The height of the popupFilter. Optional. Default is implementation-specifc. |


* * *

<a name="AbstractPopupFilter+showWindow"></a>

### svyTokenFilter.showWindow(win, [callback]) ⇒ <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code>
Shows the popupFilter in a Window

**Returns**: <code>[ &#x27;Array&#x27; ].&lt;(String\|Date\|Number)&gt;</code> - returns the selected records; if the popupFilterDataprovider has been set instead it returns the popupFilterDataprovider values on the selected records. Returns null if the window is closed without a selection or an empty selection  


| Param | Type | Description |
| --- | --- | --- |
| win | <code>JSWindow</code> | the JSWindow object to show |
| [callback] | <code>function</code> | The function that will be called when a selection is made; the callback returns the following arguments: {Array<JSRecord>} record, {Array<String|Date|Number>} popupFilterValue , {AbstractPopupFilter} popupFilter |


* * *

<a name="LOCALE"></a>

## LOCALE

**Properties**

| Name | Default |
| --- | --- |
| filterPopupMenu | <code>{&quot;addFilter&quot;:&quot;Add filter&quot;}</code> | 
| svyCheckPopupFilter | <code>{&quot;labelChecked&quot;:&quot;Yes&quot;,&quot;labelUnchecked&quot;:&quot;No&quot;}</code> | 
| svyDatePopupFilter | <code>{&quot;labelTitle&quot;:&quot;Date&quot;,&quot;labelToday&quot;:&quot;Today&quot;,&quot;labelTomorrow&quot;:&quot;Tomorrow&quot;,&quot;labelThisWeek&quot;:&quot;This week&quot;,&quot;labelNextWeek&quot;:&quot;Next week&quot;,&quot;labelThisMonth&quot;:&quot;This month&quot;,&quot;labelNextMonth&quot;:&quot;Next month&quot;,&quot;labelThisYear&quot;:&quot;This year&quot;,&quot;labelLastYear&quot;:&quot;Last year&quot;,&quot;operator&quot;:&quot;&quot;}</code> | 
| svyTokenPopupFilter | <code>{&quot;searchbox&quot;:&quot;&quot;,&quot;labelRemoveAll&quot;:&quot;Remove all&quot;}</code> | 
| svySelectPopupFilter | <code>{&quot;searchText&quot;:&quot;&quot;,&quot;labelSelectAll&quot;:&quot;Select all&quot;,&quot;labelDeselectAll&quot;:&quot;Deselect all&quot;}</code> | 
| svyIntegerPopupFilter | <code>{&quot;labelTitle&quot;:&quot;Type filter value...&quot;,&quot;labelEqualTo&quot;:&quot;Equal to&quot;,&quot;labelGreater&quot;:&quot;Bigger than&quot;,&quot;labelSmaller&quot;:&quot;Smaller than&quot;,&quot;labelBetween&quot;:&quot;Between&quot;}</code> | 
| svyNumberPopupFilter | <code>{&quot;labelTitle&quot;:&quot;Type filter value...&quot;,&quot;labelEqualTo&quot;:&quot;Equal to&quot;,&quot;labelGreater&quot;:&quot;Bigger than&quot;,&quot;labelSmaller&quot;:&quot;Smaller than&quot;,&quot;labelBetween&quot;:&quot;Between&quot;}</code> | 


* * *

<a name="OPERATOR"></a>

## OPERATOR

**Properties**

| Name | Default | Description |
| --- | --- | --- |
| IS_NULL | <code>isNull</code> |  |
| NOT_NULL | <code>!isNull</code> |  |
| EQUALS | <code>eq</code> |  |
| EQUALS_OR_NULL | <code>^||eq</code> |  |
| LIKE | <code>like</code> | All values starting with search input e.g. LIKE SEARCH_WORD% |
| LIKE_CONTAINS | <code>like_contains</code> | All values containing search input e.g. LIKE %SEARCH_WORD% |
| GREATER_EQUAL | <code>ge</code> |  |
| GREATER_THEN | <code>gt</code> |  |
| SMALLER_EQUAL | <code>le</code> |  |
| SMALLER_THEN | <code>lt</code> |  |
| BETWEEN | <code>BETWEEN</code> |  |
| IS_IN | <code>IN</code> |  |


* * *

<a name="STYLING"></a>

## STYLING

**Properties**

| Name | Default |
| --- | --- |
| MUTLI_SELECT_ICON_COLUMN_WIDTH | <code>50</code> | 
| MULTI_SELECT_SHOW_TILE_HEADERS | <code>true</code> | 
| CLOSE_ICON | <code>fa fa-close</code> | 
| REMOVE_ICON | <code>fa fa-trash</code> | 
| EXCLUDE_ICON | <code>fas fa-minus-circle</code> | 
| INCLUDE_ICON | <code>fas fa-check-circle</code> | 
| OPEN_FILTER_ICON | <code>fas fa-angle-down</code> | 
| REMOVE_FILTER_ICON | <code>fas fa-times</code> | 


* * *

<a name="applyLocaleStrings"></a>

## applyLocaleStrings(formName, formType)
Applies the locale strings set on svyToolbarFilter.TOOLBAR_LOCALE to the matching elements 
for the given form identifier which is one of TOOLBAR_LOCALE's main properties



| Param | Type |
| --- | --- |
| formName | <code>String</code> | 
| formType | <code>String</code> | 


* * *

<a name="createCheckFilter"></a>

## createCheckFilter() ⇒ [<code>SvyCheckFilter</code>](#SvyCheckFilter)


* * *

<a name="createDateFilter"></a>

## createDateFilter() ⇒ [<code>SvyDateFilter</code>](#SvyDateFilter)


* * *

<a name="createIntegerFilter"></a>

## createIntegerFilter() ⇒ [<code>SvyIntegerFilter</code>](#SvyIntegerFilter)


* * *

<a name="createNumberFilter"></a>

## createNumberFilter() ⇒ [<code>SvyNumberFilter</code>](#SvyNumberFilter)


* * *

<a name="createSelectFilter"></a>

## createSelectFilter(dataProvider, lookup) ⇒ [<code>SvySelectFilter</code>](#SvySelectFilter)


| Param | Type |
| --- | --- |
| dataProvider | <code>String</code> | 
| lookup | <code>scopes.svyLookup.Lookup</code> | 


* * *

<a name="createTokenFilter"></a>

## createTokenFilter() ⇒ [<code>SvyTokenFilter</code>](#SvyTokenFilter)


* * *

<a name="getVersion"></a>

## getVersion() ⇒ <code>String</code>
Gets the version of this module

**Returns**: <code>String</code> - the version of the module using the format Major.Minor.Revision  


* * *


# How to create custom templates for the toolbar filter

If you want to create your own templates used for any of the filter types (DATE, NUMBER, TEXT as tokens or TEXT as select list), you can do that by inheriting from one of the base forms provided. The module features a number of base forms in this hierarchy:

**AbstractPopupFilter**
* AbstractNumberPopupFilter
  * svyNumberPopupFilter
* AbstractDatePopupFilter
  * svyDatePopupFilter
* AbstractTokenPopupFilter
  * svyTokenPopupFilter

**AbstractLookupMulti (svyLookup)**
* svySelectPopupFilter

The abstract forms have no UI, while the implementations starting with `svy` do. The svySelectPopupFilter is a special case, because it inherits a form from the `svyLookup` project this extension requires.

# Use cases

There is probably two use cases to create your own templates:

### 1. Adjust some aspects like translation in the forms provided

In this scenario you are most likely fastest when you inherit any of the forms prefixed with `svy` and modify them to your needs.

### 2. Create a filter offering additional functionality

In this scenario you will inherit any of the Abstract forms and build the UI yourself.

## Adjusting existing filter forms

For example, you may want to translate the strings used on the date filter. So you would start to create a new form in your solution by inheriting svyDatePopupFilter. You will get something like this in developer:

![test](https://github.com/Servoy/svyPopupFilter/wiki/screenshots/custom-date-popup-filter.png)

Now you can translate or re-label buttons (as shown in the example), change the appearance or whatever you want to adjust. For more customization options (for example if you want to remove buttons), the form could also be duplicated instead of inherited. In that case you take over some responsibility for its functionality as well.

Once your form is ready, you need to make the filter use it. That can be done via the method

`scopes.svyToolbarFilter.setPopupRendererForm(formType, form)`

which makes the filter use the given form for the given formType where a filter is used. In the example above, the call looks like this

`scopes.svyToolbarFilter.setPopupRendererForm(scopes.svyToolbarFilter.FILTER_TYPES.DATE, forms.myCustomDateFilter)`

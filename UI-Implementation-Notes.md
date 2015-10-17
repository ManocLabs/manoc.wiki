[ this page should be updated for Manoc 3 ]


Manoc UI is based on JQuery, JQueryUI and JQDataTable

### Global menu and breadcrumb
All the menu related definitions and macros are in `includes/menu.` and used by `wrapper.tt`.

Metadata in the page template defines the section of the accordion to select and the path in the breadcrumbs using three variable: section, subsection, title. E.g.

    [% META
       title='Edit'
       subsection='Rack'
       section='Asset' -%]

### Datatables
* templates that want to use the plugin dataTable must declare a variable [%use_table=1%]

### TT Utility macros
see macros.tt

### Forms
* Forms are created via HTML::Formhandler ( http://search.cpan.org/~gshank/HTML-FormHandler-0.40017/lib/HTML/FormHandler.pm ). To create a new basic form define a new class in lib/Manoc/Form that declares form fields in a Moose-like style. Forms are rendered by lib/Manoc/FormRenderTable.pm 
* Inside the controller simply invoke method "process()" of HTML::Formhandler object to validate the form and update the model (within a single invocation process method)

### Backref
* A backref is a reference to a page to be displayed at the end of the processing of a form (in case of success and in the case in which the button discard is pushed)
* Inside controllers set parameter "default_backref" in the stash to configure the page to load at the end of the processing of the form
* The Catalyst action "/follow_backref" redirects the user to the page previously set (or alternatively to the default one)

### Plugins
See the [Plugin Guide](https://github.com/ManocLabs/manoc/wiki/Plugins)

### Misc
* if variable "def_tab=x" is passed through the url, the page will be displayed with the tab number x as default
* templates that want to use the plugin jExpand must declare a variable [%use_exp_table=1%]

### Popup windows
Deprecated!! Popup windows are rendered using the popup=1 parameter in their URL, mapped to a stash variable popup_mode, honoured by wrapper.tt
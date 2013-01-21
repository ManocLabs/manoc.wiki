### JQuery

### Datatables
* templates that want to use the plugin dataTable must declare a variable [%use_table=1%]

### TT Utility macros
see macros.tt

### Forms
* Forms are created via HTML::Formhandler ( http://search.cpan.org/~gshank/HTML-FormHandler-0.40017/lib/HTML/FormHandler.pm ). To create a new basic form define a new class in lib/Manoc/Form that declares form fields in a Moose-like style. Forms are rendered by lib/Manoc/FormRenderTable.pm 
* Inside the controller simply invoke method "process()" of HTML::Formhandler object to validate the form and update the model (within a single invocation process method)

### Popup windows
* popup windows are rendered using the popup=1 parameter in their URL, mapped to a stash variable popup_mode, honoured by wrapper.tt

### Misc
* if variable "def_tab=x" is passed through the url, the page will be displayed with the tab number x as default
* templates that want to use the plugin jExpand must declare a variable [%use_exp_table=1%]
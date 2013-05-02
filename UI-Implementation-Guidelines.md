### JQuery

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

### Popup windows
* popup windows are rendered using the popup=1 parameter in their URL, mapped to a stash variable popup_mode, honoured by wrapper.tt

### Plugins
* In this moment the plugin system is used to extend the capabilities of the search engine but is not excluded that in the future the system will be generalized
* In order to implements new plugins you have to:
  * Create a new folder inside lib/Manoc/Plugin
  * Put inside this folder a class named _Init.pm_ that implements the _load()_ method. This method will be invoked before the creation of the Manoc object and the most important operation that this method will perform is to register himself to the plugin registry calling the utility subroutine _Manoc::_add_plugin(\<plugin_name>, {type => 'search'});_
  * Create a driver class, that extends Manoc::Search::Driver, named _Driver.pm_ that implements the search's work and returns a number of Manoc::Search::Item objects that represent the result objects. The driver must have a subroutine named "search_\<plugin_name>" (e.g. if the plugin's name is ipphone the subroutine's name will be "search_ipphone").
  * An Item.pm class, that extends Manoc::Search::Item or Manoc::Search::Item::Group, that describes the searches results of the plugin.

### Misc
* if variable "def_tab=x" is passed through the url, the page will be displayed with the tab number x as default
* templates that want to use the plugin jExpand must declare a variable [%use_exp_table=1%]
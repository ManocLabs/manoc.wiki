[ this page should be updated for Manoc 3 ]

Manoc UI is based on Bootstrap, JQuery, DataTables (formely JQDataTable)

# Page layout 

All manoc pages are rendered using "wrapper.tt" wrapper. Wrapping can be avoided setting no_wrapper => 1 in the stash, which is automatically set for xhr requests.

Page title can be defined, in order of priority, by  a "title" key in Catalyst stash,  page.title and template.title meta variables.

# Datatables

Serverside table processins is supported by Manoc::ControllerRole::JQDatatable

[ TODO ]

# Forms

Forms are created via HTML::Formhandler. A few classes and roles has been created in order to streamline form management. 

## Roles

* Manoc::Form::TraitFor::Theme role for enabling Bootstrap3 form rendering with HTML::FormHandler::Widget::Theme::Bootstrap3

* Manoc::Form::TraitFor::SaveButton role for adding a BS3 'Save' button

* Manoc::Form::TraitFor::Horizontal use this role for horizontal forms

* Manoc::Form::TraitFor::CSRF - Role for CSRF in Manoc forms, works together with the auto method in Manoc::Controller::Root and Manoc::CatalystRole::RequestToken


## Base class

Most of Manoc forms extends `Manoc::Form::Base` which in turn extends `HTML::FormHandler::Model::DBIC` and includes `Manoc::Form::TraitFor::Theme` and `Manoc::Form::TraitFor::CSRF`. Manoc base form constructor requires a ctx parameter which should be initialized using Catalyst context, in order to get CSRF support working.

# Other goodies

* selectize.js
* typeahead
* bootbox
* Ajax form (experimental) use `('#form-name').manocAjaxForm()`
* collapsible rows

# CRUD support and Controller Roles

                       +----------------+
                       |   CommonCRUD   |
                       +-------+--------+
                               ^
                               |
           +----------------------------------------+
           |                   |                    |
    +------+------+    +-------+--------+    +------+------+
    | ObjectList  |    |    ResultSet   |    | ObjectForm  |
    +-------------+    +----------------+    +------+------+
                                                    ^
                                                    |
                                             +------+------+
                                             |   Object    |
                                             +-------------+


* Manoc::ControllerRole::ResultSet - Role for controllers accessing resultset
* Manoc::ControllerRole::Object - Role for controllers accessing a row
* Manoc::ControllerRole::ObjectForm - Role for creating/editing a row using a form
* Manoc::ControllerRole::ObjectList - Role for controllers accessing a list of rows 


# TT Utility macros

see macros.tt

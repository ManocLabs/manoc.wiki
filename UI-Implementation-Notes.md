[ this page should be updated for Manoc 3 ]

Manoc UI is based on Bootstrap, JQuery, DataTables (formely JQDataTable)

# Page layout 

All manoc pages are rendered using "wrapper.tt" wrapper. Wrapping can be avoided setting no_wrapper => 1 in the stash, which is automatically set for xhr requests.

Page title can be defined, in order of priority, by  a "title" key in Catalyst stash,  page.title and template.title meta variables.

# Datatables

Serverside table processins is supported by Manoc::ControllerRole::JQDatatable

[ TODO ]

# Forms

Forms are created via HTML::Formhandler

# Other goodies

* selectize.js
* typeahead
* bootbox

# TT Utility macros

see macros.tt

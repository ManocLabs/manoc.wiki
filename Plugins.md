## How to write a search plugin
1. Create new folder inside lib/Manoc/Plugin/<MyPlugin>
1. Create class Manoc::Plugin::<MyPlugin>::Init that implements the load() method. 
This method will be invoked before the creation of the Manoc object and must register himself to the plugin registry calling the utility subroutine Manoc::_add_plugin(<plugin_name>, {type => 'search'});
1. Create the driver class Manoc::Plugin::<MyPlugin>::Driver, that extends Manoc::Search::Driver.
This class must implement a method named "search_<myplugin>" (e.g. if the plugin's name is ipphone the subroutine's name will be "search_ipphone") that returns a list of Manoc::Search::Item objects representing the result.  
1. Create an Item.pm class, that extends Manoc::Search::Item or Manoc::Search::Item::Group, that describes the search results of the plugin.
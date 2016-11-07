Please note: plugin support has been removed in Manoc 3

## How to write a search plugin
1. Create new folder inside lib/Manoc/Plugin/<i>MyPlugin</i>
1. Create class Manoc::Plugin::<i>MyPlugin</i>::Init that implements the load() method. 
This method will be invoked before the creation of the Manoc object and must register himself to the plugin registry calling the utility subroutine Manoc::_add_plugin(<i>myplugin</i>, {type => 'search'});
1. Create an Item.pm class, that extends Manoc::Search::Item or Manoc::Search::Item::Group, that describes the search results of the plugin.
1. Create the driver class Manoc::Plugin::<i>MyPlugin</i>::Driver, that extends Manoc::Search::Driver.
This class must implement a method named "search_<i>myplugin</i>" (e.g. if the plugin name is ipphone the subroutine name will be "search_ipphone") that adds a list of Manoc::Search::Item objects to the result object representing the result.

        sub search_myplugin {
          my ( $self, $query, $result ) = @_;
          my $schema = $self->engine->schema;
    
          my $it = $schema->resultset('MyTable')->search( { foo => 1 } );
          while ( my $e = $it->next ) {
            $result->add_item( Manoc::Plugin::MyPlugin::Item->new({ ... })
          }
        }

1. Create a render.tt file that implements a macro called <myplugin> to render MyPlugin::Item objects

        [% MACRO myplugin(item) BLOCK-%]
        ...
        [% END-%]

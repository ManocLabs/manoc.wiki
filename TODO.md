### Manoc 2.2
* RHEL 7 support
    * port to perl 5.16 and current CPAN DONE
* UI restyling
    * 80% done
* Remove popups from:
    * device/create DONE
    * readme in home page
* Restyling NetDB pages:
    * VLAN Range same section as VLAN
    * VTP section
 * Faster datadumper DONE

### Manoc 2.3
* REST based Netwalker
* REST based ArpSniffer
* rewrite Manoc::Controller::IPRange: better error handling in form checks, factorize checks in create and edit, use stash to pass error messages. 
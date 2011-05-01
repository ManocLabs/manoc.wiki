* Restyling NetDB pages:
    * VLAN Range same section as VLAN
    * VTP section
* remove dependency on MySQL inet_aton function to sort or compare IP address using zero filled octects
    * add filters to IPRange to write zero 
  <https://github.com/gmambro/manoc/commit/96dffd6a2f1139d37758c4b8c1dc2930555bc19b>
    * modify IPRange controller
    * modify Search::Driver::IpRange
    * modify IP controller
* Netwalker
* rewrite Manoc::Controller::IPRange: better error handling in form checks, factorize checks in create and edit, use stash to pass error messages. 
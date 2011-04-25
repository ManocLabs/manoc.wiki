* Restyling NetDB pages:
    * VLAN Range same section as VLAN
    * VTP section
* remoev dependency on MySQL inet_aton function to sort or compare IP address using zero filled octects
    * add filters to IPRange to write zero 
  <https://github.com/gmambro/manoc/commit/96dffd6a2f1139d37758c4b8c1dc2930555bc19b>
    * rewrite IPRange controller
    * rewrite Search::Driver::IpRange
    * rewrite IP controller
* Netwalker
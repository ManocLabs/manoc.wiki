* removed dependency on MySQL inet_aton function to sort or compare IP address using zero filled octects
    * added filters to IPRange to write zero 
  <https://github.com/gmambro/manoc/commit/96dffd6a2f1139d37758c4b8c1dc2930555bc19b>
    * modified IPRange controller
    * modified Search::Driver::IpRange
    * modified IP controller
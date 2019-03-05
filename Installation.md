These are the recommended instructions on how to your Magento 2 Extension for Ajax add to cart.
# Installation

You then need to register the module as enabled in Magento 2.

`php bin/magento module:enable Man_Addtocartpopup`

`php bin/magento setup:upgrade`

`php bin/magento setup:di:compile`

`php bin/magento setup:static-content:deploy -f`

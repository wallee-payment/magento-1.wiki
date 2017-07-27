## Prerequisites

1. If you don't already have one, create a [Wallee](https://wallee.com/) account and set up a space.
2. Create an application user that is allowed to access the space you want to link to the Magento store.
3. Setup at least one each of processor, payment method and connector configuration.

## Installation

1. Upload the extension files to the store's root directory using FTP/SSH.
2. Clear the store's cache.

## Configuration

1. Navigate to System > Configuration > Wallee Payment in your Magento store's backend and enter the Wallee 
application user's access information.

![Application user configuration](images/application-user-configuration.png)

2. Switch to the **Website scope ** to enter the space id. The website scope can be switched inside the backend on the top left corner.

![Space configuration](images/space-id-configuration.png)

3. On saving the configuration, the payment methods are created in the Magento store and the necessary webhooks are set up.

### Payment Method Configuration

Most of the configuration of payment methods is done in Wallee. After following the steps of the basic configuration, the Wallee payment method configurations will be automatically synchronized into the Magento store. There are however a few payment method settings in the Magento store as well in System > Configuration > Payment Methods. To see the Wallee payment methods, you need to switch to the Website scope.

![Payment method configuration](images/payment-method-configuration.png)
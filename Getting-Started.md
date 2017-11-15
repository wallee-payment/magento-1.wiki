## Prerequisites

1. If you don't already have one, create a [wallee](https://wallee.com/) account, set up a space and sign up for a Magento account.
2. Create an application user that is allowed to access the space you want to link to the Magento store. Navigate to your wallee account > application user and create your application user. The user ID and the authentication key will be shown to you. Make sure to write this information down.
3. Make sure that you grant the application users the necessary rights (Account Admin) in order to configure the webhooks, payment methods etc. out of your WooCommerce store.
4. Setup at least one processor, one payment method and a connector configuration. More Information about the processor concept can be found in the [documentation](https://app-wallee.com/doc/payment/processor-concept).
5. If your are using Magento 1.6.x you need to install the [Magento compatibility module](https://github.com/wallee-payment/magento-fix-1.6).

## Installation

1. Upload the extension files to your store's root directory using FTP/SSH.
2. Login to the backend of your Magento store.

## Configuration

1. Navigate to System > Configuration > wallee Payment in your Magento store's backend and enter the wallee 
application user's access information.

![Application user configuration](images/application-user-configuration.png)

2. You need to switch the scope to **Main Website** to enter the space id. The website scope can be switched inside the backend on the top left corner.

![Space configuration](images/space-id-configuration.png)

3. After saving the configuration, the payment methods are created in the Magento store and the necessary webhooks are set up.

### Payment Method Configuration

Most of the configuration of payment methods is done in wallee. After following the steps of the basic configuration, the wallee payment method configurations will be synchronized automatically into the Magento store. There are just a few payment method settings in the Magento store as well in System > Configuration > Payment Methods. To see the wallee payment methods, you need to switch to the website scope.

![Payment method configuration](images/payment-method-configuration.png)


## Further information

Have a look at our documentation to get to know wallee in more details. There are a lot of interesting features that could be beneficial to you and save you a lot of money and time in your daily operations. Below there is just a list of the most important and most used features. 

* [ESR Orange Einzahlungsscheine](https://wallee.com/features/esr.html)
* [Document Templates](https://wallee.com/features/document-handling.html)
* [Integrated Processors](https://app-wallee.com/en/processors)
* [E-Mail Templates](https://wallee.com/features/document-handling.html)
* [Cloud Printing](https://wallee.com/features/cloud-printing.html)
* [Payment Routing](https://wallee.com/features/intelligent-payment-routing.html)


## Support

If you have questions use the support form in your space or use the [online form](https://wallee.com/support.html).



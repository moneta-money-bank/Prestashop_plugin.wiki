# Installation of Moneta Plugin for PrestaShop 1.6

## Introduction
This manual is for the installation, configuration and the use of the payment module for PrestaShop 1.6 and Moneta Gateway.

System requirements:
* PHP 7.1 or greater, refer to https://www.php.net/downloads.php 
*	Download PrestaShop1.6 from https://www.prestashop.com/en/previous-versions and install it
* 	MySQL 5.6 or greater (or MariaDB 10 or greater)
* 	Moneta Gateway Merchant ID / password
* 	Moneta Gateway plugin distribution package: download the code as a zip file, unzip it, create a new folder called "moneta", copy the extracted files to the moneta folder and zip it to create "moneta.zip".

Before we dive into installation part, we have the below assumptions:
* You have installed PHP and PrestaShop 1.6 properly
* You have PrestaShop 1.6 administrator login details

Notes: 
* We recommend before getting started you take a full backup of your website.
* Installation & screenshots are based on PrestaShop 1.6.18 version

## Installation & Configuration
1.	Install the module like any PrestaShop module by going to Modules and Services > Module and Services page, click on the button ‘Add a new module’ on the top right, then select the .zip file from local and click on ‘Upload this module’ button.
![install1 6](https://user-images.githubusercontent.com/20408449/64261172-00297500-cf24-11e9-9f40-8df8d5b04936.png)
2.	Once installed you should see the message: "The module was successfully downloaded".
![install2](https://user-images.githubusercontent.com/20408449/64261568-a2e1f380-cf24-11e9-92ec-17d6117fe383.png)
3.	Then, click green Install button to install the module. Once you finish the installation, you will see the configuration page.
![install3](https://user-images.githubusercontent.com/20408449/64261681-ca38c080-cf24-11e9-9ad2-3182a4bce1e6.png)
4.	On the configuration page you will see the following form fields which must be populated. Please enter them with below values and click ‘Save’ button. All fields are required.
### Integration Options Panel
* Iframe/Redirect field: there are three options to choose: Iframe/Redirect/Hosted Payment page
* Sandbox mode: enable the ‘YES’ for sandbox, otherwise, the ‘NO’ for live.
* Refund possibility: enable the ‘YES’ for supporting ‘refund’ function in order detail page, otherwise, the ‘NO’ disables the refund functionality in order detail page 
### EVO Connection Settings
* Merchant ID: replace with your merchant ID, should be several digits e.g. 666888
* Password: replace with your API password, should be several digits e.g. 1234
* ID Brand: replace with your brand ID, should be several digits e.g. 222
![configure1](https://user-images.githubusercontent.com/20408449/64262094-7aa6c480-cf25-11e9-9fe1-76e12052a6fc.png)
## Refunds
To carry out a refund is simple.
1.	Just go to the Orders > Orders, it will show all the finished order lists.
![refunds1](https://user-images.githubusercontent.com/20408449/64262686-5f888480-cf26-11e9-9372-6f143540d460.png)
2.	Click on the order which you want to make the refund, then it goes to the order detail page.
![refund2](https://user-images.githubusercontent.com/20408449/64262784-8a72d880-cf26-11e9-9223-b9f093273eec.png)
3.	Scroll down to the ‘ORDERS FROM PAYMENT GATEWAY’ panel, and input amount to be refunded, then click on the button ‘MAKE REFUND’.
![refunds3](https://user-images.githubusercontent.com/20408449/64263175-23095880-cf27-11e9-8edf-9c04af9a2800.png)
4.	You will see the green ‘Order refunded’ message. This can be verified in the merchant's back office tool as well.
![refunds4](https://user-images.githubusercontent.com/20408449/64263312-5ba93200-cf27-11e9-8e87-db54f6d9c9c2.png)
## Security

1. Do I need to use SSL/TLS on my payment pages?

Yes, for a couple of reasons:
* It's more secure. In particular, it significantly reduces your risk of being exposed to a man-in-the-middle attack.
* Users correctly feel more comfortable sharing their payment information on pages visibly served over HTTPS. Your conversion rate is likely to be higher if your pages are served over SSL/TLS, too.

2. What if I don't want to set up SSL/TLS yet?
* You can test your page--but not live transactions--before installing your SSL/TLS certificate. You don't need to enable HTTPS until you're ready to go live.
* To test live transactions without your own SSL/TLS certificate, you could host your site with a provider that provides a secure subdomain.

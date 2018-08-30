Welcome to the bbk-invoice-payments wiki!
# Configure Cybsersource profile
Go to https://ebctest.cybersource.com/ebctest/hpa/HPAGeneralSettingsLoad.do and create a new Web/Mobile profile
![Cybsersource](http://104.46.49.0/docs/invoice-payment/cybersource.png)

# Install the plugin
Install the provided plugin just as you would any other plugin and activate it. Once active you will see a new menu option on the left sidebar on the dashboard named "Invoice Payments"
![Plugins](http://104.46.49.0/docs/invoice-payment/plugins.png)

# Setup the plugin
Using the details from the Cybsersource profile settings. Populate the plugin settings page. If you don't have a KES profile, leave it bank. However ensure you have at least the KES or USD profile set. Also if your are using a live profile ensure you check live mode

![Settings](http://104.46.49.0/docs/invoice-payment/settings.png)

# Setup the payment Page
Create a new page  and add the shortcode "[invoice_payment_form]". This page is the one that is exposed on the front end to capture customer data. It can be linked via a menu
![Payment Page](http://104.46.49.0/docs/invoice-payment/payment_page.png)

# Setup the callback Page
Create the page on which the customer will be returned once a customer will be returned once payment is done. Add the short code "[payment_merchant_return]" Note the URL and go back to the settings page and update the return page
![Receipt Page](http://104.46.49.0/docs/invoice-payment/receipt-page.png)

# Making payments--customers
Direct your customer to the payment page configure above. The client will enter their details
![Making Payment  Page](http://104.46.49.0/docs/invoice-payment/payment-form.png)
Once they enter their details they will be directed to cybsercource where they will enter their card data.
On successful processing of payment the user will be redirected back to the receipt/callback page
![Callback Page](http://104.46.49.0/docs/invoice-payment/return.png)

#Payments Dashboard
Your customer facing team ca use the backend to view payments made 
![Payments Page](http://104.46.49.0/docs/invoice-payment/payment_list.png)

#Email
An email receipt is sent to the customer and cc to your team
![Email](http://104.46.49.0/docs/invoice-payment/email.png)


In order for your Madloba website to be able to send e-mails, you'll have to indicate SMTP settings, during the Madloba installation.

There are several ways to get SMTP configured on your website. Here are some options, you can choose to follow one of them:

* Your web hosting provider

  Check out the website of your web hosting provider, they may provide SMTP integration as part of their services.

* Mandrill

  [Mandrill](https://mandrill.com/) is the great email infrastructure service that runs behind [MailChimp](http://mailchimp.com/). After creating an account on Mandrill, this service will provide you 12000 free e-mail to be sent per month, which is very decent.

  Once your account is created, and you login to the admin panel, you'll have to go to "Settings", and then create a "New API key". After this is done, you'll have  everything you need to indicate your SMTP settings in your 'set_environment_variables.sh' script (see [installation guide](https://github.com/etiennebaque/madloba/wiki/Madloba-installation-guide)).

* Gmail

  (details to come soon)
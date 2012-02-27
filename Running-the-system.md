In order to run the Online Scout Manager Extender System you need to follow these steps.

1. Download the code and extract it to a directory of your choosing
1. Contact Ed at [Online Scout Manager](https://www.onlinescoutmanager.co.uk) to get an API ID and token
1. Goto [recaptcha](http://recaptcha.net/whyrecaptcha.html) and setup a private/public key pair
1. Copy config/database.yml.example to config/database.yml and edit it to match your environment
1. Setup the database as normal for a rails app (rake db:setup)
1. Create any config/environments/#{Rails.env}_custom.rb files which you need to (this way any changes you need to make to the environment settings won't be removed by an update)
1. Integrate it into your web serving architecture (running OSMX in the production environment uses unicorn).

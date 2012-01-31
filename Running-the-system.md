In order to run the Online Scout Manager Extender System you need to follow these steps.

1. Download the code and extract it to a directory of your choosing
1. Setup the database as normal for a rails app (rake db:setup)
1. Contact Ed at [Online Scout Manager](https://www.onlinescoutmanager.co.uk) to get an API ID and token, set them in the following environment variables:
    * osmx_osm_id - this is the API ID Ed gives you
    * osmx_osm_token - this is the API token Ed gives you
1. Goto [recaptcha](http://recaptcha.net/whyrecaptcha.html) and setup a private/public key pair and set them in the following environment variables:
    * osmx_recaptcha_public_key - the public key
    * osmx_recaptcha_private_key - the private key
1. Integrate it into your web serving architecture (running OSMX in the production environment uses unicorn).


For each of the environment variables their is a hierarchy of:

1. osmx_variable_name_environment
2. osmx_variable_name
3. variable_name

environment should be replaced with the rails environment the code is currently running in (test, development, staging or production).
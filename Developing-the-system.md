The first thing you'll need to do is clone the repository (just like with any other project).
Then you need to contact Ed over at [Online Scout Manager](https://www.onlinescoutmanager.co.uk) to get an API ID and token.

You'll also need to goto [recaptcha](http://recaptcha.net/whyrecaptcha.html) and get a private/public key pair.

Once you have this information run the setup.rb script in the root of the repository and answer the questions and do as it says, you should then be good to go. Some of this information is stored in a configuration file which is excluded from the repository, the rest you need to put into some environment variables. You will be asked for:

1. Mail Server settings - in the development environment emails are actually sent to you (with the 'real' recipient(s) prepended to the subject), you will need:
    * Your SMTP server address
    * Your SMTP server port (probably 25)
    * Your SMTP server domain (probably blank these days but some servers need it)
    * Your SMTP username
    * Your SMTP password


For each of the environment variables their is a hierarchy of:

1. osmx_variable_name_environment
2. osmx_variable_name
3. variable_name

environment should be replaced with the rails environment the code is currently running in (test, development, staging or production).
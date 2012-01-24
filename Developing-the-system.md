The first thing you'll need to do is clone the repository (just like with any other project).
Then you need to contact Ed over at [Online Scout Manager](https://www.onlinescoutmanager.co.uk) to get an API ID and token.

Once you have this information run the setup.rb script in the root of the repository and answer the questions and do as it says, you should then be good to go. This information is stored in a configuration file which is excluded from the repository. You will be asked for:

1. Mail Server settings - in the development environment emails are actually sent to you (with the 'real' recipient(s) prepended to the subject), you will need:
    * Your SMTP server address
    * Your SMTP server port (probably 25)
    * Your SMTP server domain (probably blank these days but some servers need it)
    * Your SMTP username
    * Your SMTP password
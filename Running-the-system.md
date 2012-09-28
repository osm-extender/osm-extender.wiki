In order to run the Online Scout Manager Extender System you need to follow these steps.

1. Clone the git repository
1. Ensure you have the right gems "bundle install"
1. Contact Ed at [Online Scout Manager](https://www.onlinescoutmanager.co.uk) to get an API ID and token
1. Goto [recaptcha](http://recaptcha.net/whyrecaptcha.html) and setup a private/public key pair
1. Copy config/database.yml.example to config/database.yml and edit it to match your environment
1. Creae your database "RAILS_ENV=production bundle exec rake db:create"
1. Load the database schema "RAILS_ENV=production bundle exec rake db:migrate"
1. Seed the database "RAILS_ENV=production bundle exev rake db:seed", when you do this you will be prompted for the following information:
     * The OSM API details you got above.
     * The ReCAPTCHA keys you got above.
     * The sign up code (if any) you want to use to limit signups.
     * The email address submissions of the contact us form should be sent to.
     * The email address notification messages should claim to be from.
     * The email address user account messages should claim to be from.
     * The email address reminder emails should claim to be from.
     * The email address to send debugging information from failed email reminder messages to.
     * Your Mail Server settings (in the development environment emails are actually sent to you (with the 'real' recipient(s) prepended to the subject)):
       * Your SMTP server address
       * Your SMTP server port (probably 25)
       * Your SMTP server domain (probably blank these days but some servers need it)
       * Your SMTP username
       * Your SMTP password

1. Create any config/environments/#{Rails.env}_custom.rb files which you need to (this way any changes you need to make to the environment settings won't be removed by an update)
1. Fetch the submodules - "git submodule init" then "git submodule update"
1. Pre compile the asssets - "RAILS_ENV=production bundle exec rake assets:precompile"
1. Integrate it into your web serving architecture (running OSMX in the production environment uses unicorn).
1. Start the delayed_job daemon (you'll probably want to create an init.d etc. files for this)

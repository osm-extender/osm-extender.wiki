The system contains a number of settings which are stored in the database table "setting_values", these each have a key to allow them to be identified, the keys used are:

* "contact us - to" - which email address submissions of the contact us form should be sent to.
* "notifier mailer - from" - which email address notification messages should claim to be from.
* "notification mailer - send exception to" - where emails about exceptions be sent to. If this is blank then this email will not be sent.
* "user mailer - from" - which email address user account messages should claim to be from.
* "signup code" - a code which must be supplied to create an account (useful for temporarily limiting signups). If this is blank then no signup code will be required.
* "reminder mailer - from" - which email address reminder emails should claim to be from.
* "notifier mailer - send failed reminder to" - which email address to send debugging information from failed email reminder messages to. If this is blank then this email will not be sent.
* "OSM API - id" - The ID you got from Ed at OSM
* "OSM API - token" - The token you got from Ed at OSM
* "OSM API - name" - The name your API has on OSM's External Access tab
* "ReCAPTCHA - public key" - The public key you got from ReCAPTCHA
* "ReCAPTCHA - private key" - The private key you got from ReCAPTCHA
* "Mail Server - Address" - The address of the SMTP server to use for outgoing email
* "Mail Server - Port" - The port of the SMTP server to use for outgoing email (this is normally 25)
* "Mail Server - Domain" - The login domain for the SMTP server to use for outgoing email
* "Mail Server - Username" - The login username for the SMTP server to use for outgoing email
* "Mail Server - Password" - The login password for the SMTP server to use for outgoing email
* "maximum settings age" - How long the site's settings should be kept in memory before rereading from the database. This should be a number followed by a unit of time e.g. "10 minutes" or "1 hour"

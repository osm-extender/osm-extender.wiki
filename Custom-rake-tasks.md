Some rake tasks have been provided to make the administration and management of a site easier, these are:

* scheduled:clean_balanced_programme_cache - this will delete the cached data used by the balanced programme checker for any term which has not been accessed in the last year.
* scheduled:send_reminder_emails - this will send the reminder emails which users have setup.
* scheduled:delete_old_sessions - this will delete old sessions from the database, helping increase the security of the system.
* scheduled:statistics - this will gether site statistics for the days they have not been done for. This will speed up the viewing of statistics graphs as well as making the data marginally more accurate.

The SNMP Rake task exports the following OIDs.

```
The following are appended to the base oid supplied to the rake task:

UNICORN
1.1       => Gauge: Number of Unicorn workers

REDIS CACHE
2.1       => Gauge: Configured maximum RAM usage
2.2       => Gauge: Current RAM usage
2.3       => Gauge: Number of keys
2.4       => Gauge: Number of cache hits (deprecated)
2.4.0     => Gauge: Number of cache hits
2.4.1     => Gauge: Percentage of cache attempts which were a hit (multiplied by 100)
2.5       => Gauge: Number of cache misses (deprecated)
2.5.0     => Gauge: Number of cache misses
2.5.1     => Gauge: Percentage of cache attempts which were a miss (multiplied by 100)
2.6       => Gauge: Number of cache attempts (hits + misses)

USERS
3.0       => Gauge: Total users
3.1       => Gauge: Unactivated users
3.2       => Gauge: Activated users (but not connected to OSM)
3.3       => Gauge: Connected users

DATABASE SIZE
5.1.0     => Gauge: Database record count
5.2.0     => Gauge: Database total size (in bytes)

DATABASE TABLES
6.1.index => String: Model name
6.2.index => String: Table name
6.3.index => Gauge: Number of records
6.4.index => Gauge: Size (in bytes) of table
```

No longer used:
```
SESSIONS
4.1.0     => Gauge: Total
4.1.1     => Gauge: User sessions
4.1.2     => Gauge: Guest sessions
4.2.0     => Gauge: Average age of sessions (seconds since creation)
4.2.1     => Gauge: Average age of user sessions
4.2.2     => Gauge: Average age of guest sessions
4.3.0     => Gauge: Average duration of sessions (seconds between creation and last update)
4.3.1     => Gauge: Average duration of user sessions
4.3.2     => Gauge: Average duration of guest sessions
```
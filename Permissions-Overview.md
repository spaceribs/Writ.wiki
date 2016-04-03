# Permission Levels

Permission levels range between -1 and 100.

* `-1 ` - `none`: Shouldn't ever be read/written to database (passwords).
* `0  ` - `system`: Only accessible by the system.
* `10 ` - `admin`: Only accessible by admin users.
* `20 ` - `verified user`: Registered user that verified their email.
* `30 ` - `unverified user`: Registered user that hasn't verified their email.
* `100` - `guest`: Publicly accessible.

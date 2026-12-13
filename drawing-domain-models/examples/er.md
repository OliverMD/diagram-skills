<!-- strict v2 -->

@er
<!-- accounts app -->
Project: id uuid pk, owner_id -> User, name text, api_key text unique
User: id pk, email text unique, date_joined timestamp
<!-- api app -->
Check: id pk, project_id -> Project, name text, timeout interval, last_ping timestamp
Ping: id pk, owner_id -> Check, created timestamp, kind text
Channel: id pk, project_id -> Project, kind text, value text
CheckChannel: check_id -> Check, channel_id -> Channel

<!-- strict notes -->
<!-- accounts app -->
Project: id uuid, owner_id -> User, name text, api_key text unique
User: id, email text unique, date_joined timestamp
<!-- api app -->
Check: id, project_id, name text, timeout interval, last_ping timestamp
Ping: id, owner_id -> Check, created timestamp, kind text
Channel: id, project_id, kind text, value text
CheckChannel: check_id, channel_id

Models
======

users
* nickname
* email
* password
* avatar

events
* title
* content
* image
* created_by
* created_at
* last_modified_time
* start_time
* end_time
* tag
* org (允许Null)
* is_public
* is_deleted

org
* name
* content
* owner

subscribe
* event
* user

org_member
* org
* user

org_follower
* org
* user

comment
* event
* user
* created_at
* reply_to

event_like
* event
* user
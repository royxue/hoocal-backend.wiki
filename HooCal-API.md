API
===

## Auth ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	POST	|	/auth/									|	Login						|

## User register and search ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	POST	|	/user/									|	Create user					|
|	GET		|	/user/?params							|	Fetch user					|
|	GET 	|	/user/:user_id							|	Get user					|

## Self information ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	GET		|	/self/									|	Get self info				|
|	PUT		|	/self/									|	Edit info					|
|	GET 	|	/self/subscribe/?params					|	Fetch self subscribes		|
|	POST	|	/self/subscribe/:event_id				|	Subscribe					|
|	DELETE	|	/self/subscribe/:event_id				|	Unsubscribe					|
|	GET		|	/self/group/?params						|	Fetch self groups			|
|	POST	|	/self/group/							|	Create group invation		|
|	DELETE	|	/self/group/:group_id					|	Quit group					|

## Event ##

|	Method	|	Path									|	Used for					|	Notes			|
|-----------|-------------------------------------------|-------------------------------|-------------------|
|	GET		|	/event/?params							|	Fetch events				|   tiltle=xxx		|
|	GET		|	/event/:event_id						|	Get event					|					|
|	POST	|	/event/									|	Create event				|					|
|	PUT		|	/event/:event_id						|	Edit event					|					|
|	DELETE	|	/event/:event_id						|	Remove event				|					|
|	POST 	|	/event/:event_id/like/					|	Like Event					|					|
|	DELETE 	|	/event/:event_id/like/					|	Unlike Event				|					|
|	GET 	|	/event/:event_id/subscribe/?params		|	Fetch subscribe				|					|
|	GET 	|	/event/:event_id/comment/?params		|	Fetch comments				|					|
|	POST	|	/event/:event_id/comment/				|	Leave comment				|					|
|	DELETE	|	/event/:event_id/comment/:comment_id	|	Remove comment				|					|

## Org ##

|	Method	|	Path									|	Used for					|	Notes			|           
|-----------|-------------------------------------------|-------------------------------|-------------------|
|	GET		|	/org/?params							|	Fetch orgs					| name=xx			|
|	GET		|	/org/:org_id							|	Get org info				| 					|
|	POST	|	/org/									|	Create org					| 					|
|	PUT		|	/org/:org_id							|	Edit org info				| 					|
|	GET		|	/org/member/?params						|	Fetch members				| 					|	
|	POST	|	/org/member/							|	Add member					| 					|
|	DELETE	|	/org/member/:user_id					|	Remove member				| 					|
|	GET		|	/org/event/?params						|	Fetch group events			| 					|

## Tag ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	GET		|	/tag/?params							|	Fetch tags					|

## Utils ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	GET		|	/util/									|	Get util version, list		|
|	POST	|	/util/create_media						|	Upload image, return url	|
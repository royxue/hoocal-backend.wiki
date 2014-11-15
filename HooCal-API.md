API
===

## Auth ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	POST	|	/auth/									|	Login						|

## User register and search ##

|	Method	|	Path											|	Used for					|
|-----------|---------------------------------------------------|-------------------------------|
|	POST	|	/hoocal/user/									|	Create user					|
|	GET		|	/hoocal/user/?params							|	Fetch user					|
|	GET 	|	/hoocal/user/:user_id							|	Get user					|

## Self information ##

|	Method	|	Path											|	Used for					|
|-----------|---------------------------------------------------|-------------------------------|
|	GET		|	/hoocal/self/									|	Get self info				|
|	PUT		|	/hoocal/self/									|	Edit info					|
|	GET 	|	/hoocal/self/subscribe/?params					|	Fetch self subscribes		|
|	POST	|	/hoocal/self/subscribe/:event_id				|	Subscribe					|
|	DELETE	|	/hoocal/self/subscribe/:event_id				|	Unsubscribe					|
|	GET		|	/hoocal/self/group/?params						|	Fetch self groups			|
|	POST	|	/hoocal/self/group/								|	Create group invation		|
|	DELETE	|	/hoocal/self/group/:group_id					|	Quit group					|

## Event ##

|	Method	|	Path										|	Used for					|	Notes			|
|-----------|-----------------------------------------------|-------------------------------|-------------------|
|	GET		|	/hoocal/event/?params						|	Fetch events				|   tiltle=xxx		|
|	GET		|	/hoocal/event/:event_id						|	Get event					|					|
|	POST	|	/hoocal/event/								|	Create event				|					|
|	PUT		|	/hoocal/event/:event_id						|	Edit event					|					|
|	DELETE	|	/hoocal/event/:event_id						|	Remove event				|					|
|	POST 	|	/hoocal/event/:event_id/like/				|	Like Event					|					|
|	DELETE 	|	/hoocal/event/:event_id/like/				|	Unlike Event				|					|
|	GET 	|	/hoocal/event/:event_id/subscribe/?params	|	Fetch subscribe				|					|
|	GET 	|	/hoocal/event/:event_id/comment/?params		|	Fetch comments				|					|
|	POST	|	/hoocal/event/:event_id/comment/			|	Leave comment				|					|
|	DELETE	|	/hoocal/event/:event_id/comment/:comment_id	|	Remove comment				|					|

## Org ##

|	Method	|	Path									|	Used for					|	Notes			|           
|-----------|-------------------------------------------|-------------------------------|-------------------|
|	GET		|	/hoocal/org/?params							|	Fetch orgs					| name=xx			|
|	GET		|	/hoocal/org/:org_id							|	Get org info				| 					|
|	POST	|	/hoocal/org/								|	Create org					| 					|
|	PUT		|	/hoocal/org/:org_id							|	Edit org info				| 					|
|	GET		|	/hoocal/org/:org_id/member/?params					|	Fetch members				| 					|	
|	POST	|	/hoocal/org/:org_id/member/:user_id						|	Add member					| 					|
|	DELETE	|	/hoocal/org/:org_id/member/:user_id					|	Remove member				| 					|
|	GET		|	/hoocal/org/:org_id/event/?params					|	Fetch group events			| 					|

## Tag ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	GET		|	/hoocal/tag/?params						|	Fetch tags					|

## Utils ##

|	Method	|	Path									|	Used for					|
|-----------|-------------------------------------------|-------------------------------|
|	GET		|	/hoocal/util/							|	Get util version, list		|
|	POST	|	/hoocal/util/create_media				|	Upload image, return url	|
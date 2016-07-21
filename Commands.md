#All

**All commands are prefixed with `.`**

Command|Description
---|---
<a href="#">.</a>|
<a href="#basic_ping">.ping</a>|replies to the user with "Pong!"
<a href="#basic_servers">.servers</a>|lists the servers the bot is connected to
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|
<a href="#">.</a>|

#<span name="basic">Basic</span>
###<span name="basic_ping">.ping</span>
#<span name="me">Me</span>

#<span name="permissions">Permissions</span>
###How do they work?
For any command, there are three different types of permission that can apply, user, role, and server-wide, organised as such in JSON
```
{
	"serverid": {
		"commandname": {
			"all": false,
			"role": {
				"roleid1": false,
				"roleid2": false,
				"roleid3": true
			},
			"user": {
				"userid": false
			}
		}
	}
}
```
There is a hierarchy that is applied when determining if a user has permission to use a command:
```
user > role with highest priority on server > ... > role with lowest priority on server > all
```
If any of these objects is not defined for a command, it is ignored in the hierarchy, if there is no permission that allows a user to perform a command that is not out-weighed by a negative value, the user is disallowed.

###Setting up Permissions
`.permissions me`

lists all permissions definitions for a user

`.permissions set <command> <target> <value>`

sets a permission for a given command, where target should be one of the following formats

target|short|long
---|---|---
user|u:@user|user:@user
role|r:rolename|role:rolename
all|a|all

and value is one of the following

value|logic|short logic|symbol|yes/no|y/n
---|---|---|---|---|---
specifically allowed|true|t|+|yes|y
not defined|undefined|u|?|none|
specifically disallowed|false|f|-|no|n
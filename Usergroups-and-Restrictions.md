## Creating More Usergroups
***
Follow these steps to create a new group:

1. Open `config/base.py`
2. Find the following lines:
```text
passwords = {
    'PASSWORDREPLACEME': ['admin']
}
```
_You may optionally change `PASSWORDREPLACEME` with a new password used to login as admin_
3. To create a new usergroup, add a comma to the end of the second line, and copy the formatting style on a new line:
```text
passwords = {
    'admin_password': ['admin'],
    'mod_password': ['mod']
}
```
_Change `admin_password` and `mod_password` to the passwords you wish to use for each group_
4. You may now login to either the admin group or the mod group by typing in `/login {password}` where {password} is 'admin/mod_password' in the example

## Restricting A Command
***
_**NOTE:** By default, the console/terminal that is running the cuwo server will have access to all unrestricted commands, and those restricted to either/both the 'admin' and 'console' usergroup._

To restrict a command to multiple usergroups, follow these two simple steps:

1. Import `restrict` from cuwo.script
2. Add `@restrict('group1', 'group2', 'group3')` between the `@command` decorator and the command definition

#### Example - Changing a command from 'admin' only to 'admin' and 'mod' only

###### (Before) Quick method for restricting a command to users logged in as 'admin'
```python
from cuwo.script import ServerScript, command, admin

@command
@admin
def say(script, *args):
    message = ' '.join(args)
    script.server.send_chat(message)
```
###### (After) Restrict a command to users logged in as 'admin' or 'mod'
```python
from cuwo.script import ServerScript, command, restrict

@command
@restrict('admin', 'mod')
def say(script, *args):
    message = ' '.join(args)
    script.server.send_chat(message)
```
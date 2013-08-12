_This page contains some notes for hacking on cuwo._
***
###Style and Convention
In cuwo, we use PEP8 as our coding style. If you are not familiar with it, you can find it [here](http://www.python.org/dev/peps/pep-0008/).

Editors like Sublime Text 2 support automatic checking/linting for PEP8 through SublimeLinter. Other editors usually have similar packages, so enable linting in your editor if supported.
***
####_Please make sure to test your changes before committing them!_
***
###Important note on commands:  
> @admin  
> @command

is incorrect and will have different results to  
> @command  
> @admin

Use the latter when creating elevated commands.

Click [[here|Usergroups-and-Restrictions]] for more information on creating elevated/restricted commands.
***

######_(This page still needs work!)_
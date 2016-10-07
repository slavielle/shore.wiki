# Core commands
* `shore install` : Install shore for a project.
* `shore profile` : change or list available profiles.
* `shore init` : Init an environment for a project.
* `shore start` : Start a project environment.
* `shore stop` : Stop current shore environment.
* `shore stop-all` : Stop all shore environments currently running.
* `shore bash [OPTIONS]` : Open a console on the current shore environment.
  * OPTIONS: 
    * -d: (detach) Execute command in a new console.
* `shore version` : Show le shore version information.
* `shore profile` : List or change current profile
* `shore project` : List all shore projects on your computer and provide important information about them

# Bundle commands

## MySQL Bundle 
* `shore mysql-console [OPTIONS]` : Display MySQL console (logged as project user).
  * OPTIONS: 
    *-d: (detach) Execute command in a new console.
* `shore mysql-import` : Import a database in the project database.

## Apache2 Bundle commands
* shore apache2-log [OPTIONS] : Display the Apache error log (using tail command with follow option)
  * OPTIONS: 
    * -d: (detach) Execute command in a new console.

# Make your own
Shore is made to create new commands easily, and it could be really useful. 
Lets get a case ... You have a website using gulp to build all your web front stuff. So you've configured your node bundle in order to install node, npm, gulp, performed your npm install ... cool. so now, to call gulp you have to do this : 
* form your host : open a container-size console with `shore bash -d`,
* from that container-side console : go to the suitable directory where your gulpfile stands,
* run the `gulp` command

Not that boring as long as you keep your container-size console open :)
But you can also create your own command to be executed directly from your host

[to be continued]
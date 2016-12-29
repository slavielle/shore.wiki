# Why commit .shore directory into your git repository
When you install Shore in your project, a .shore directory is created. I advise you to commit it in your project source. this is why :

Shore basically performs 2 things : 
- Install himself in the .shore directory into your project (using `shore install` from your project directory)
- Run command installed in your project's .shore directory (when you peform a shore init for instance) the executed command is the one located in project .shore directory.

That means .shore directory standing into your project contains a quasi stand alone version of Shore. Having it commited in your project repository makes you to be sure to run it as it was installed and configured. You can update shore on you host machine and shore versions may not be compatible between each other. But you can have different shore versions installed among your projects and still be able to run all of them because the shore command execute what you have in your project's .shore directory.

# Why a all-in-single-container logic ?

Well, it’s true that it's discouraged to do that in a normal Docker use, but ... it works pretty well though.

Beside my vision of a shore project’s environment is kind of a box you can easily close, reopen, archive, and give. This philosophy seems not quite compatible with multiple containers used for multiple projects simultaneously.

So I opted in for the all-in-the-box option.

# Why shore doen't use Dockerfiles ?
[To write]

# Can I use xDebug, with my host-side IDE, to benefit breakpoints, inspection and so on ?
Yes it works. the all lot of profiles use the xDebug bundle that install and configure xDebug container-size in order to do this.

# Can I use tools from host such as MySQL Workbench to inspect my database from host ? 
Yes. The MySQL bundle configure all accesses for you to do that. You can reach your container-side MySQL database from host nicely.
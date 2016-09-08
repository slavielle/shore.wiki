# Why commit .shore directory into your git repository
When you install Shore in your project, a .shore directory is created. I advise you to commit it in your project source. this is why :

hore basically perform 2 things : 
- Install himself in the .shore directory of your project (using `shore install` from your project directory)
- Run command installed in your project's .shore directory (when you peform a shore init for instance) the executed command is the one located in project .shore directory.

That means .shore directory standing into your project contains a quasi stand alone version of Shore. Having it commited in your project repository makes you to be sure to run it as it was installed and configured. You can update shore on you host machine and shore versions may not be compatible between each other. But you can have different shore versions installed among your projects and still be able to run all of them because the shore command execute what you have in your project's .shore directory.

# Why shore doen't use Dockerfiles ?
[To write]

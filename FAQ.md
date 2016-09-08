# Why commit .shore into my git repository
Shore basically perform 2 things : 
- Install himself in the .shore directory of your project (using shore install inside your project directory)
- Run command installed in your project's .shore directory (when you peform a shore init for instance) the executed command is the one located in project .shore directory.

that means .shore directory standing into your project contains a quasi stand alone version of shore. Having it in your project repository makes you to be sure to run it as it was installed and configured. You can update shore on you host machine and shore versions may not be compatible between each other. But you can have different shore versions installed in your project and still be able to run them all

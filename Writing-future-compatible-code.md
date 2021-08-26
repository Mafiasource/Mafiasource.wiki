This is a quick guide for people interested in extending our game while also keeping up to date with our releases.

Following these 3 simple rules can avoid compatibility / interference issues for future updates from our end:
1) Create your own directories and files in layers you wish to work.
2) Give your classes their own unique namespace. (mdev\Business\ModuleService for example)
3) Write absolutely nothing in existing files. (Except config / css / routes / easily fixable files)

Won't stop anyone from changing existing code (nobody wants an exact copy) but keep in mind that doing so may render our future updates unreliable for your altered project. Git Ignoring your customized existing code is a possibility as well as your custom htaccess, config, etc.. for convenience.

Contributors may always work straight from existing source code files.
They may push work under their own directories and namespaces as explained above but it's not required nor recommended.

Contributors that wish to work from their own directories and namespaces can do so freely for now.
Will update this wiki asap whenever a standard is defined for your own contributor architecture.


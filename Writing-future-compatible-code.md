This is a quick guide for people interested in extending our game while also keeping up to date with our releases.

Following these 3 simple rules can avoid compatibility / interference issues for future updates from our end:
1) Create your own directories and files in layers you wish to work.
2) Give your classes their own unique namespace. (mafiasource\Business\ModuleService for example)
3) Write absolutely nothing in existing files. (Except config / css / routes / easily fixable files)

Won't stop anyone from changing existing code (nobody wants an exact copy) but keep in mind that doing so may render our future updates unreliable for your altered project. Git Ignoring your customized existing code is a possibility as well as your custom htaccess, config, etc.. for convenience.

Contributors may always work straight from existing source code files.

Contributors that wish to work from their own directories and namespaces can work under all base directories app, src, vendor, web../contributor/githubusername/ or under contributor/githubusername/ Keep separate commits of existing code and your own custom code. Doing so gives us the chance to check up to 2 commits to easily find where our code got modified and in your next commit can review your main update, not following our custom flow. PHP Namespaces can be named however you like, not using any of the existing namespaces. src replaced with your githubusername for example. Working under your own namespaces and directories gives you total freedom in terms of design choice. These commits don't have to follow our existing design pattern as best you can. We might however ask, to every contributor that front-end, UI, UX and gameplay is aligned with the project's existing design, not necessarily code for unique namespace contributors. Meaning front-end in general shouldn't become something totally different for 2 or more branches of the game unless everything is in line with that total difference. (Complete house style change)


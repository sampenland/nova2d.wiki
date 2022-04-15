## How to get nova2d working on your PC
Requirements:
  - Dev PC should be Windows (Windows 10+ recommended)
  - Dev PC should have Visual Studio 2019+ (2019 recommended)
  - Visual Studio's C++ installed

Steps:
  1. Clone repo or download repo ZIP file onto your computer
  2. If downloaded ZIP file, unzip to a good projects folder. C:\Projects would be good
  
At this point you have everything you need, and Visual Studio is setup to build correctly BUT your projects WILL NOT RUN until you have placed the required binaries into your \bin\** output folders.

  3. To get all your projects working, BUILD the entire Solution. This will fail, but will create all your bin\ (output) folders. Next you will need to copy the files in ```nova2d\nova2d\Dependencies\PublishRequires\Debug``` into your bin output folders, such as: ```..\nova2d\nova2d\bin\empty-project\Debug```. Same for Release, when you need them. Inside the 'PublishRequires' is many the required DLLs and default 'res' folder (required or nova2d will crash as it needs those fonts). Also, the C++ Runtimes are in there meaning you don't have to worry about your target audience not having the c++ runtime dlls.

  4. It is recommended to use the 'empty-project' project and rename it to be your project, as all the includes and libraries are already setup and the project has nova-zero as a dependency which means if you decide to make a nova2d source change, nova2d will be rebuilt before your project.

  * You might want to take not of the LINKER command line for game projects: ```/NODEFAULTLIB:msvcrt.lib ```

  * Also, mySQL is not compiled by default, to use the pre-built novaSQL you will have to compile nova2d with the define ```NOVA_MYSQL``` set. This decision was made to reduce file size. The novaSQL in convenient but isn't worth the size bloating under most cases. I will address this issue and see about reducing the size of the mySQL library.

These steps may change in the future, if you experience problems please post them [here on the Forums](https://n2d.dev/forums/index.php/community-forums/).
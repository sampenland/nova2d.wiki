## How to get nova2d working on your PC
Requirements:
  - Dev PC should be Windows (Windows 10+ recommended)
  - Dev PC should have Visual Studio 2019+ (2019 recommended)
  - Visual Studio's C++ installed

Steps:
  1. Clone repo or download repo ZIP file onto your computer
  2. If downloaded ZIP file, unzip to a good projects folder. C:\Projects would be good
  
At this point you have everything you need, and Visual Studio is setup to build correctly BUT your projects WILL NOT RUN until you have placed the required binaries into your \bin\** output folders.

  3. To get all your projects working, BUILD the entire Solution. This will fail, but will create all your bin\ (output) folders. Next you will need to copy the files in ```nova2d\nova2d\Dependencies\PublishRequires\Debug``` into your bin output folders, such as: ```..\nova2d\nova2d\bin\empty-project\Debug```. Same for Release, when you need them.



These steps may change in the future, if you experience problems please post them [here on the Forums](https://n2d.dev/forums/index.php/community-forums/).
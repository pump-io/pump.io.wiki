This is a howto for installing pump.io on AppFog.

0. Get the pump.io source. Either download a pump.io tarball from https://github.com/e14n/pump.io/tags and unpack it to a directory of your choice, **OR** use `git clone git://github.com/e14n/pump.io.git` to clone from Github.
1. In your source directory, run `npm install` to install all the node.js prerequisites. On OS X you might need to run `sudo npm install`
2. In your source directory, run `npm shrinkwrap` to create a new npm-shrinkwrap.json file.
3. If you don't already have one, sign up for a new AppFog account at https://www.appfog.com/.
4. Install the `af` command line tool. https://docs.appfog.com/getting-started/af-cli
5. Login to AppFog, `af login`.
6. In your pump.io source directory, run `af push`. It will ask you a lot of questions.
   * Would you like to deploy from the current directory? [Yn]: **_y_**
   * Application Name: **_yourchoice_**
   * Detected a Standalone Application, is this correct? [Yn]: _**y**_
   * Select Runtime: **_4_**, for node08
   * Start Command: **./bin/pump**
   * Select Infrastructure: **_your choice_**
   * Application Deployed URL [applicationname.hp.af.cm]: **_your choice_**
   * Memory reservation (128M, 256M, 512M, 1G, 2G) [64M]: **_64M_**
   * How many instances? [1]: **_1_**
   * Bind existing services to 'applicationname'? [yN]: **_n_**
   * Create services to bind to 'applicationname'? [yN]: **_y_**
   * What kind of service?: **_1_**
   * Specify the name of the service [mongodb-_something_]: **_your choice_**
   * Create another? [yN]: **_n_**
   * Would you like to save this configuration? [yN]: **_y_**
   
The process asks you for a "Start Command:" I just entered 'start', this seems to work, at least `af push` doesn't complain about anything...




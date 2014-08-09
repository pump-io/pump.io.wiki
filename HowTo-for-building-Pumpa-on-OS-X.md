If you'd like to build [Pumpa](http://saz.im/software/pumpa.html) for yourself on OS X, just follow these steps

* Install [Homebrew](http://mxcl.github.io/homebrew/), it's basically one command you have to paste into Terminal.app.
  This will take a while, so go and grab a coffee.
* To build Pumpa, you need [QT](http://qt-project.org), [QJson](http://qjson.sourceforge.net), [GNU Aspell](http://aspell.net) and [Tidy](http://tidy.sourceforge.net).
  Those are installed via home-brew if you enter `brew install qt qjson aspell homebrew/dupes/tidy` in Terminal.app.
  Finish your coffee, this will take a (shorter) while.
* According to [Stephen Sekula](https://hub.polari.us/steve/note/nZwTcxqRQH6tJmA2p70NDA), one needs to set an environment variable for a successful build.
  Add `export LIBRARY_PATH=/usr/local/lib/` to your `.bashrc`-file. Then restart Terminal.app.
* After you re-open Terminal.app, `cd` to the directory where you want to save the pumpa source code.
* Clone the Pumpa repository with `git clone git://gitorious.org/pumpa/pumpa.git`
* Enter `cd pumpa;qmake;make;open .` to build Pumpa from source and to open the directory in Finder.app.
* Should pumpa fail to build with [an error about something gone amiss with TidyBuffer](http://cl.ly/WwyM), you can disable tidy (you'll loose the ability to post raw HTML) with `qmake CONFIG+=notidy` and build again with `make`.
* You should now have a pumpa.app in the directory of your choice.
  Move this app to ~/Applications and have fun as specified below.

Start pumpa.app, then you'll be asked to input your pump.io-Handle.
![Pumpa account entry](http://f.cl.ly/items/3J3r1P3o3W0i1c0B2A0Q/pumpa_account.jpg)

The app should then forward you to your instance.
![Pumpa authorization 1](http://f.cl.ly/items/3y0Z1w0x1E1p1p0B2h1v/pumpa_auth.jpg)
![Pumpa authorization 2](http://f.cl.ly/items/0v1a1J0j360J3a0x330a/pumpa_tokens.jpg)

Copy both the Token and the Verifier (two long random looking strings) on the next page to your pumps-window and pump away.
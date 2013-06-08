If you'd like to build [Pumpa](http://saz.im/software/pumpa.html) for yourself on OS X, just follow these steps

* Install [Homebrew](http://mxcl.github.io/homebrew/), it's basically one command you have to paste into Terminal.app. This will take a while, so go and grab a coffee.
* To build Pumpa, you need [QT](http://qt-project.org) and [QJson](http://qjson.sourceforge.net). Those are installed via home-brew if you enter `brew install qt qjson` in Terminal.app. Finish your coffee, this will take a (shorter) while.
* Still in Terminal.app, `cd` to the directory where you save your code and dev-files.
* Clone the Pumpa repository with `git clone git://gitorious.org/pumpa/pumpa.git`
* Enter `cd pumpa;qmake;make;open .` to build Pumpa from source and to open the directory in Finder.app.
* You should now have a pumpa.app in the directory of your choice.

Start pumpa.app, then you'll be asked to input your pump.io-Handle. The app should then forward you to your instance, where you get a Token	and Verifier. Copy these two long strings to your pumps-window and pump away.

This page documents how to run pump.io from Git master, as opposed to the stable/beta versions published to the npm registry.

# Prerequisites

Unlike the versions published to the registry, npm 5 or better is **required** to install pump.io from git master. The installation will detect if you have an outdated npm and abort until you upgrade.

See commit [90e0d3][] for the gory details.

# Installation

Installation is super easy if you have an npm-based install (recommended). Run:

    $ [sudo] npm install -g pump-io/pump.io

This will work even if you already have the npm version installed.

If you have a source-based install (i.e. you cloned via git and ran `npm install`), you can do:

    $ git checkout master # Only needed the first time
    $ git pull
    $ npm install

# Considerations

pump.io's git master is, generally-speaking, suitable for daily use. A fair amount of effort is put into making sure that this remains the case, and that things aren't merged to `master` unless they're stable and ready. 

That being said, running from git master is not for the faint of heart. At the very least, you should have a basic understanding of how npm works (e.g. how npm resolves dependencies and how those dependencies are organized on the filesystem), how to read Node.js stack traces, and be willing and able to file good bug reports, because things _will_ break from time to time.

# Recommendations

* Follow one of the [community accounts][1] (in particular, large new features or refactorings will be announced on these to help you be better prepared for bugs)
* Run `npm@latest`
* Make sure to regularly rerun `[sudo] npm install -g pump-io/pump.io` to ensure you have the latest code (git master is stable enough that you can probably put this in a cronjob - just make sure to watch community accounts for upcoming semver-major breaking changes)
* Don't forget to restart your pump.io daemon after upgrading via npm
* Glance through the logs once and a while for errors (or even better, practice [artificial ignorance][2])
* File any and all bugs you encounter (but search for duplicates first!)

 [90e0d3]: https://github.com/pump-io/pump.io/commit/90e0d36df5ca268131b8bea1ac83d7c54d8989eb
 [1]: https://github.com/e14n/pump.io/wiki/Community#community-accounts-communication
 [2]: http://www.ranum.com/security/computer_security/papers/ai/index.html

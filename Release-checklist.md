This is being done for 1.0.0, but it can be reused for later releases.

Put your ideas in the "Brainstorming" section if you don't know when they should be done.
If you know when, put it directly in the corresponding section.
Feel free to reorder items in each section (things to be done first go upper).
Eventually, Brainstorming will become empty and the list will be time-ordered :)

## Brainstorming

* Instructions how to install from scratch

## Things that need to happen *before* the release can be made

* Set estimated release date
* Testing
 * Put out a call for testing on pumpio@pumpit.info
 * Possibly upgrade one or two E14N nodes?
* Write instructions for upgrading

## Things to do when the code is ready for release

* Update the README.md file (version, prerequisites, colophon) (_must_ be done before publishing)
* Update manpage version and date
* Make sure the change log is up-to-date (including latest version number)
* Run `npm version` (bumps `package.json` `version`, commits, and tags)
* `npm publish`
* Update http://pump.io 
* Update relevant parts of the wiki (install instructions) or move them to readthedocs
* Update installation instructions in readthedocs (or version it?)

* Pumpit.info/pumpio note about the release
* Upgrade E14N nodes
* Contact maintainers of prominent nodes?


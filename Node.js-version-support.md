The pump.io project follows the upstream [Node.js support schedule][], and will support any Node.js release considered to be either "current", an "active LTS", or in "maintenance" by upstream. Support for any other Node.js version will be supported on a best-effort basis.

Some more notes:

* We will try to announce the deprecation of particular Node.js versions at least a release in advance.
* Releases that completely drop support for any Node.js version will _always_ be marked as semver-major.
* We reserve the right to make exceptions to this policy for technical reasons, but any such decision will be communicated far enough in advance for folks to plan for it.

If the version of Node.js shipped by your distribution of choice is too old, you could consider using [NodeSource's binary packages][nodesource] or [Node Version Manager][nvm]. You could also use a [Docker image][docker] if your host is Docker-capable.

Running pump.io on any JavaScript engine other than V8 is unsupported.

Questions can be directed to the [[community]].

 [Node.js support schedule]: https://github.com/nodejs/Release#release-schedule
 [nodesource]: https://github.com/nodesource/distributions
 [nvm]: https://github.com/nvm-sh/nvm
 [docker]: https://pumpio.readthedocs.io/en/latest/installation/about-docker-images.html

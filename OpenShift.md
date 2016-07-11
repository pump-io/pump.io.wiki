Once you've got an account on OpenShift Online, and are logged in with the `rhc` CLI tool locally, then deploying pump.io is a one-liner.

* Sign up for an account with [OpenShift](https://www.openshift.com)
* Install the [OpenShift Client Tools](https://www.openshift.com/developers/rhc-client-tools-install) and run `rhc setup`to configure them.
* Create a new Openshift app from the CLI tool by running:

`rhc app create <mypump> nodejs-0.10 mongodb-2.4 https://cartreflect-claytondev.rhcloud.com/reflect?github=grdryn/openshift-graphicsmagick-cart --from-code=https://github.com/grdryn/pump.io.git#openshift-master`

* Replace *<mypump>* with whatever you would like your app to be called. The URL to your app will be `http://<mypump>-<myOpenshiftDomain>.rhcloud.com` (of course you may also point a custom domain name at that).

## Known issues

* Websockets don't work over 80/443. They apparently do work over 8000/8443, but it might be an easier quick fix in pump.io to make sockjs configurable to set websockets on or off, rather than trying to work with different port configurations.
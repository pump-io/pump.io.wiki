The following instructions make deploying pump.io 0.3.x to Openshift quite easy. Currently there is a slight problem though, since pump.io has a hard dependency on GraphicsMagick, which doesn't appear to be available on the canonical instance of Openshift hosted by the Red Hat Openshift folks. This means that uploading images will currently not work, and maybe other image related activities also (viewing images?).

One idea might be to just deploy a version of pump.io based on a commit older than when the GraphicsMagick dependency was introduced.

* Sign up for an account with [OpenShift](https://www.openshift.com)
* Install the [OpenShift Client Tools](https://www.openshift.com/developers/rhc-client-tools-install) and run `rhc setup`to configure them.
* Create a new Openshift app from the CLI tool by running:

`rhc app create <mypump> nodejs-0.10 mongodb-2.4 --from-code=https://github.com/grdryn/pump.io.git#openshift`

* Replace *<mypump>* with whatever you would like your app to be called. The URL to your app will be `http://<mypump>-<myOpenshiftDomain>.rhcloud.com` (of course you may also point a custom domain name at that).

Note that grdryn's pump.io git repo referenced in the above `rhc` one-liner is based on the `0.3.x` branch of pump.io.
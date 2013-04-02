* Sign up for an account with [OpenShift](https://www.openshift.com)
* Install the [OpenShift Client Tools](https://www.openshift.com/developers/rhc-client-tools-install) and run `rhc setup`to configure them.
* Add an application on OpenShift by going into the console and [adding it there](https://openshift.redhat.com/app/console/application_types). This should give you a `git` command line call to do an initial pull/clone from OpenShift.
* `cd` into the directory you just generated, and delete everything inside that directory.
* `git commit -a` to record these changes.
* Copy the [pump.io repo](https://github.com/e14n/pump.io) as a remote git-repo into the folder you just created by issuing `git remote add pump https://github.com/e14n/pump.io` and `git pull pump master`
* Push the repo to Openshift by issuing `git push`

This does not work yet. Probably we also need to configure some stuff like database et al.
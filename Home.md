Welcome to the Cliqz User Agent iOS wiki!

## Features

* [Content Blocking](./features#content-blocking)
* [Anti Phishing](./features#anti-phishing)

## Continuous deployment

Nightly builds are created automatically on Cliqz office infrastructure for security reasons. [Jenkinsfile](https://github.com/cliqz/user-agent-ios/blob/develop/Jenkinsfile) is used to configure Jenkins pipeline. All builds are created in Parallels VMs. VM images are created by hand by following those [instructions](https://aidanharr.is/creating-an-os-x-base-box-for-vagrant-with-parallels.html). 

Problems with VMs:
* Installing `watchaman` from pipeline scripts fails - so it has to be installed manually on every new VM

## Last sync with Firefox

Version 3.1.0 synced on 2019-11-21 https://github.com/mozilla-mobile/firefox-ios/commit/89e05c56109f0c04511ca7876cb1179a10dce5f9
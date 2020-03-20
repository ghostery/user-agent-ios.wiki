Welcome to the Cliqz User Agent iOS wiki!

## Features

* [Content Blocking](./features#content-blocking)
* [Anti Phishing](./features#anti-phishing)

## Continuous deployment

Nightly builds are created automatically on Cliqz office infrastructure for security reasons. [Jenkinsfile](https://github.com/cliqz/user-agent-ios/blob/develop/Jenkinsfile) is used to configure Jenkins pipeline. All builds are created in Parallels VMs. VM images are created by hand by following those [instructions](https://aidanharr.is/creating-an-os-x-base-box-for-vagrant-with-parallels.html). 

Problems with VMs:
* Installing `watchaman` from pipeline scripts fails - so it has to be installed manually on every new VM

## Last sync with Firefox

Version 3.5.0 synced on 2020-03-19 https://github.com/mozilla-mobile/firefox-ios/commit/1104a4fa58e43eb73eb8e02d3ec9b0505d830356
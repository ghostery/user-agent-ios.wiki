Welcome to the Cliqz User Agent iOS wiki!

## Continuous deployment

Nightly builds are created automatically on Cliqz office infrastructure for security reasons. [Jenkinsfile](https://github.com/cliqz/user-agent-ios/blob/develop/Jenkinsfile) is used to configure Jenkins pipeline. All builds are created in Parallels VMs. VM images are created by hand by following those [instructions](https://aidanharr.is/creating-an-os-x-base-box-for-vagrant-with-parallels.html). 

Additional steps:
* install Homebrew
* `brew install watchman`

## Last sync with Firefox

Version 3.7.0 synced on 2020-09-15 https://github.com/mozilla-mobile/firefox-ios/commit/95c6dc8f9aabdb3963dacc0905982418981764a3
Rough estimate of when tasks in the the documentation review project are likely to be done, in the form of a pull request:

## May 2 (Thursday)
- Central documentation of keys from `local/environment.json` [issue #607]

## May 7 (Tuesday)
- make bootstrapping an environment.json file a little easier, for (e.g.) users working on a server without great copy-paste support in their SSH client. [issue #590]
- Windows deploy instructions [issue #309] for deploying with Docker. We will only support Windows via Docker. 


## June
- Pre-install checker script [issue #580]
- Early version of a post-install checker script. [issue #579]
- Confirm whether inbound mail handling is supported for non-Mailgun SMTP servers, in order to resolve an inconsistency in the documentation. [issue #609]
- issue #584, better documentation of setting host config files
- Docs are likely to have been converted from mixed Markdown/reStructuredText, to just reStructuredText, at this point. Can be done sooner, but it seems prudent to do a bulk-conversion after the rate of updates settles down a little. [issue #606]

## July
- Review and documentation of libraries needed, per-OS (Centos and Ubuntu currently). [issue #583]
- (maybe) Patch up rough edges from recent documentation reorg into by-OS, by-task, and such. [to close out issue #581)]
- (if not done already) Patch up rough edges from recent documentation reorg into by-OS, by-task, and such. [to close out issue #581)]
- Better version of a post-install checker script. [issue #579]



## Should be broken down further
These look feasible to start by May 13, but they have a broad enough scope that it's difficult at present to estimate when they'll be finished.
- Automated testing for installation process [issue #582]

## Absent from this estimate
These would be best handled by someone with access to the OS in question.
- Mac instructions on Bash 4.0 [issue #423]
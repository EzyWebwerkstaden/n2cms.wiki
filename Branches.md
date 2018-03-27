# Before March 2017
There used to be ongoing development work on master branch with fixes being merged directly to master. Last such commit was done in October 2016. 

# Since March 2017
* The master branch follows n2cms/n2cms (upstream's) master and does **NOT** contain any changes
* Our previous master is now tagged under **rccl-master** name

# Guide
* master branch should now be in one-way sync: n2cms/n2cms -> EzyWebwerkstaden/n2cms
* if you want to fix something in N2:
  * create branch originating from master and push it
  * send PR to n2cms/n2cms hoping that someday they'll accept it
  * if you don't want to wait for your PR being accepted, then merge your branch to **build** branch and build your binaries locally, as we don't have any build process setup for N2. Please remember to build binaries in Release configuration. Unfortunately, you'll need to include these binaries manually in your project bypassing nuget. If you build your binaries, please push them to /ezy-build folder back on build branch. We don't expect many commits here, so pushing couple of dlls won't cause us big problems.
  * once your PR is accepted:
    * update master from n2cms/n2cms
    * Reference N2 from nuget in your projects instead of manually referencing your dlls 
* to upgrade master branch, add "upstream" remote (*git remote add upstream git@github.com:n2cms/n2cms.git*) pointing to an original repository (https://github.com/n2cms/n2cms), pull changes to master from there and push them to origin/master (EzyWebwerkstaden/n2cms). 







The main repo is hosted in [https://github.com/o3de/o3de-azslc.git](https://github.com/o3de/o3de-azslc.git). This will be the `upstream` remote.  
Your pull requests should be submitted to  [https://github.com/aws-lumberyard-dev/o3de-azslc.git](https://github.com/aws-lumberyard-dev/o3de-azslc.git). This will be the `origin` remote.

# Cloning the code.
The following instructions assume the code will be cloned into a local directory called `~/GIT/`.  
```
$ cd ~/GIT
$ git clone https://github.com/aws-lumberyard-dev/o3de-azslc.git
$ cd o3de-azslc
```  

Checking the current remote:
```
$ git remote -vv
origin  https://github.com/aws-lumberyard-dev/o3de-azslc.git (fetch)
origin  https://github.com/aws-lumberyard-dev/o3de-azslc.git (push)
```
The `origin` remote is good to go.  

Let's add the `upstream` remote:  
```
$ git remote add upstream https://github.com/o3de/o3de-azslc.git
$ git remote -vv
origin  https://github.com/aws-lumberyard-dev/o3de-azslc.git (fetch)
origin  https://github.com/aws-lumberyard-dev/o3de-azslc.git (push)
upstream        https://github.com/o3de/o3de-azslc.git (fetch)
upstream        https://github.com/o3de/o3de-azslc.git (push)
```  

It's always a good idea to prevent from pushing code to the `upstream` remote:
```
$ git remote set-url --push upstream push_not_allowed
$ git remote -vv
origin  https://github.com/aws-lumberyard-dev/o3de-azslc.git (fetch)
origin  https://github.com/aws-lumberyard-dev/o3de-azslc.git (push)
upstream        https://github.com/o3de/o3de-azslc.git (fetch)
upstream        push_not_allowed (push)
```
  
# Working With The development Branch
Finally, let's checkout the `development` branch directly from the `upstream` remote, make changes and submit a pull request.  
  
Initially, the `development` branch is pointing to `origin/development`, but We need it to point to `upstream/development`
```
$ git branch -vv
* development bafacbe [origin/development] Minor fixes before open source publication
$ git branch -m development removeme
$ git branch -vv
* removeme bafacbe [origin/development] Minor fixes before open source publication
$ git checkout -b development upstream/development
Switched to a new branch 'development'
Branch 'development' set up to track remote branch 'development' from 'upstream'.
$ git branch -vv
* development ec7e239 [upstream/development] Improved project generation and compilation for Linux. (#23)
  removeme    bafacbe [origin/development] Minor fixes before open source publication
$ git branch -D removeme    
$ git branch -vv
* development ec7e239 [upstream/development] Improved project generation and compilation for Linux. (#23)
```
  
Code is properly checked out.  

Before making changes, let's create a topic branch that we'll use later to submit our first pull request.  
```
$ git checkout -b MyTopic
$ git branch -vv
* MyTopic     ec7e239 Improved project generation and compilation for Linux. (#23)
  development ec7e239 [upstream/development] Improved project generation and compilation for Linux. (#23)
```

Make some changes to the code.
```
... Making changes ...
```
  
Always commit with a signature and push the MyTopic branch to the `origin` remote.
```
$ git commit --signoff
$ git push -u origin MyTopic
```
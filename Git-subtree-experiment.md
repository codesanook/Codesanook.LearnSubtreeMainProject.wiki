## Preparing projects
- Make a module project (shared library/ reusable library) `Codesanook.LearnSubtreeModuleProjectgit@github.com:codesanook/Codesanook.LearnSubtreeModuleProject.git`
- Make a main project `Codesanook.LearnSubtreeMainProject git@github.com:codesanook/Codesanook.LearnSubtreeMainProject.git`
- Create some commits to each project by making some changes in readme 
- Push each project to github

### The current commit for each project:
##### Codesanook.LearnSubtreeMainProject 
`42df6ed Add README.md for the main project`
##### Codesanook.LearnSubtreeModuleProject 
`57e8372 Add README.md for the module project`


FYI, you can start experiment by cloning these two projects

Start experiment

In main project (Codesanook.LearnSubtreeMainProject)
Add a git remote branch to the module project
```
git remote add Codesanook.LearnSubtreeModuleProject git@github.com:codesanook/Codesanook.LearnSubtreeModuleProject.git
```

Add subtree (the module project)
```
git subtree add --prefix=Modules/Codesanook.LearnSubtreeModuleProject Codesanook.LearnSubtreeModuleProject master
```
Explain subtree add

We specify prefix as Modules/Codesanook.LearnSubtreeModuleProject which means content of Codesanook.LearnSubtreeModuleProject will be added inside Modules/Codesanook.LearnSubtreeModuleProject folder and contents are from the master branch of Codesanook.LearnSubtreeModuleProject remote. 

Structure

```
Codesanook.LearnSubtreeMainProject
│   README.md
│
└───Modules
    └───Codesanook.LearnSubtreeModuleProject
            README.md
```
#### Check the current commits after adding subtree module

git log --oneline
- 9e34009 Add 'Modules/Codesanook.LearnSubtreeModuleProject/' from commit '57e83724e7193241465e967d6fbb2ce79efbe6fd'
- 42df6ed Add README.md for the main project
- 57e8372 Add README.md for the module project

Let's see commit 9e34009 in more details
```
commit 9e340090fd4d50fa42ae58695b2893cae77e18ac
Merge: 42df6ed 57e8372: 
Author: aaronamm <theeranitp@gmail.com>
Date:   Sun Dec 8 21:21:45 2019 +0700
    Add 'Modules/Codesanook.LearnSubtreeModuleProject/' from commit '57e83724e7193241465e967d6fbb2ce79efbe6fd'
    git-subtree-dir: Modules/Codesanook.LearnSubtreeModuleProject
    git-subtree-mainline: 42df6edd82c4dd8fafc78e89d6423afe27fe8cf0
    git-subtree-split: 57e83724e7193241465e967d6fbb2ce79efbe6fd
```
Push new two commits after adding subtree modules to origin of the main project 

### Make some changes in the module project
- Make two commits to README.md of module project
- Make a normal push to update the main project (git push origin master)
  
### Check the remote branchs of two repositories
#### Codesanook.LearnSubtreeMainProject 
- da748bb Add to do item 2
- d4b6812 Add to do item 1 
- 9e34009 Add 'Modules/Codesanook.LearnSubtreeModuleProject/' from commit '57e83724e7193241465e967d6fbb2ce79efbe6fd'
- 42df6ed Add README.md for the main project 
- 57e8372 Add README.md for the module project 

#### Codesanook.LearnSubtreeModuleProjec 
- 57e8372 Add README.md for the module project 
As you can see, no any new commit to the module project. 
To have new commit update to the module project, we need to push with special command. 

Push a changes to the module project or contribute back to the community with our new changes. 
- In the main projct, use the following command to update change to the module project.
```
git subtree push --prefix=Modules/Codesanook.LearnSubtreeModuleProject Codesanook.LearnSubtreeModuleProject master
```
If you notice, git will scan only **two commits** after 9e34009. 

### Continue working
- We can continue working in the main project as usual.
- Make new two commit change in README.md of the module project by adding to do item 3 and 4
- Push change to the module project with subtree push
```
git subtree push --prefix=Modules/Codesanook.LearnSubtreeModuleProject Codesanook.LearnSubtreeModuleProject master
```
If you notice, git now scan **four commits!!!** after 9e34009.
This means the more we add new commit, the more commit to scan for subtree push.

## Making a new check point
- We can make a check points, with subtree split 
- In the main project, use the following command

```
git subtree split --prefix=Modules/Codesanook.LearnSubtreeModuleProject --rejoin
```
- Try to subtree push to the module project again and you will find that only 0 scan.

However, we found some duplicated commits !!!

I have tries many options in this document but cannot fix this issue.
--annotate=<annotation> Create a prefix of commit but still create duplicated commits 
--branch=<branch-name> After generating the synthetic history, create a new branc 
--ignore-joins
--onto=<onto>

Key is the main line main line
https://github.com/git/git/blob/master/contrib/subtree/git-subtree.txt

For pull the latest version of the module project use squash 
Let’s reset the changes we made
git subtree pull --prefix=Modules/Codesanook.LearnSubtreeModuleProject Codesanook.LearnSubtreeModuleProject master --squash

# Using Git Branches

---

## Git Branching Model

In the git branching model, we will use branches to control the flow of the project, allowing us to safely and dynamically build a project in collaboration with each other.  

The way this is done is by having essentially 3 primary branches:
* master
* develop
* feature

The develop branch and the master branch have the same root commit, and then most of the progress occurs in the develop branch.  

When a new feature is desired, a feature branch is created, based off the most recent develop commit. When the feature is tested and ready for merging, the feature is merged into the develop branch.  

Once the project is ready for an initial release, release branches can be created. If alpha, beta, and full-release branches are desired, this is fine.

<img src="https://nvie.com/img/git-model@2x.png"
height=500px/>
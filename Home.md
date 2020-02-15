# swe-project-name-tba
Software Engineering Project (Name TBA)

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

## Git Kraken, Glo Boards, and Timeline

Axosoft's Git Kraken, Glo Boards, and Timeline are useful tools for managing a developer team. 

### [GitKraken Client][1]

Git Kraken itself is a git GUI tool which allows the user to see branches, tags, and commits in a layed-out fashion, making workflow simpler to understand and visualize. On top of this, the Git Kraken client comes with a diff tool for handeling merge conflicts.

### [Glo Boards][2]

Glo Boards is a great tool for managing and tracking issues, as well as setting up a system for managing a SCRUM team.

### [Timelines][3]

GitKraken Timelines are a way to track milestones which (I believe) can be used to create a burndown chart

### [Repo Badges][4]

It seems like there are many different options for automating testing scripts and code coverage reports, which can be linked to in the README.md file in order to display the build status and code coverage of our project from an immediately noticeable location.

### [Burndown Chart][5]

This is a repo I found which containes a web client to generate a burndown chart from milestones in GitHub

### [Travis CI][6]

Travis Continuous Integration is an online web server which will automate build and test processes for free for open-source software. Travis is user friendly and quick to set up, making it perfect for a startup or private use.



[1]: https://www.gitkraken.com/git-client
[2]: https://www.gitkraken.com/glo
[3]: https://www.gitkraken.com/timelines
[4]: https://github.com/dwyl/repo-badges
[5]: https://github.com/radekstepan/burnchart
[6]: https://travis-ci.com/




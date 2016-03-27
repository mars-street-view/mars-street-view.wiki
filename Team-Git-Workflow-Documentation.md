##### Workflow Overview
Our git workflow will be centered around a master branch from which we will deploy our project, and a development branch where we will merge stable, working code.

We will have many “feature” branches from the development branch, each of which represents an isolated, independent aspect of our project.

Finally, each individual member will have their own branch off a feature branch, in which they will actually write code and make commits.

  
##### Illustration  
```
master--------------------------------------------------------------------------------merge---------
       \                                                                              /
        --development--------------------------------------------------------------merge------------
	                  \                                                            /   \
    	               --feature1---------------------merge---------------------merge   --feature2--
		                          \                   /     \                   /
		                           --person1feature1--       --person2feature1--
```

  
##### Starting Out  
To begin the project, each team member should clone the repository from github into their project directory:  
`$ git clone https://github.com/mars-street-view/mars-street-view.git .`

  
##### Creating a New Feature
To start a new feature branch, any team-member should first communicate this to the team. Then they will check out the development branch and make sure they have the latest commits:  
`$ git checkout development`
`$ git pull origin development`
Then they will check out a new branch with the feature name:  
`$ git checkout -b feature1`

  
##### Working on a New Feature
To begin work on a new feature, a team member will immediately create a branch off of that feature branch with their own name.  
`$ git checkout -b person1-feature1`

  
##### Working on an Existing Feature
When another team-member begins work on an existing feature, they should first check out that feature, and make sure they have the latest commits from the feature branch and the development branch:  
`$ git checkout feature1`  
`$ git pull origin feature1`  
`$ git pull origin development`  
The team member will immediately create their own branch off of that feature branch with their own name.  
`$ git checkout -b person2feature1`  
This will allow collaborative commits to the same feature, organized by team member for reference later.

  
##### Merging Work
Once a team member has the code on their own branch tested, stable and operating, they will push to their branch in github:  
`$ git push origin person2feature1`  
Then create a pull request on github to the feature branch.

We will make pull requests from feature branches to the development branch only when the code on that feature branch is complete, thoroughly tested, and confirmed to be working smoothly with the existing code on the development branch.

We will make pull requests from the development branch to the master branch only when the development branch contains minimum viable product features or a major, thoroughly tested, stable update.

  
##### Standard rules:
- Work should be commited frequently in small, discrete chunks.
- Team members should write descriptive and helpful commit messages explaining what was changed.
- Everyone should stay always stay up to date with the development branch.
    - Pull from development immediately when a feature branch is merged into the development branch.
    - `$ git pull origin development`
- Everyone working on individual branches off of a feature branch should stay up to date with that feature branch.
    - Pull from that feature branch immediately when an individual branch is merged into that development branch.
    - `$ git pull origin branch2`
- Tasks should be divided into isolated parts, so that no two team members are working on the same file at the same time.
- If team members are correctly all working on different files at the same time, pulls from development to the current branch should never cause cause merge conflicts.
- If merge conflicts do happen, team members who wrote the conflicting code should work closely together to manually resolve the conflict.
- No team member may merge their own commits. Other team members review and merge the commits of their teammates, for code review and assessment.
- Team members should always communicate to the whole team whenever they make a pull request so that someone can review and merge that pull request.
- Team members should always communicate to the whole team whenever they merge a pull request, so everyone can pull the update from development or a branch they are working off.
- Team members should rarely if ever make commits directly to feature branches.
- Team members should never make commits directly to the development branch.

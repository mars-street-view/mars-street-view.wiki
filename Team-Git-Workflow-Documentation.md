As a team, decide on a git workflow you will use. Once you have chosen the workflow you will use, document this workflow using the GitHub wiki feature. Your chosen workflow should have at least:


* The ability to implement your work in isolated branches and to merge these after review
* A strategy for documenting the features, stories and tasks you wish to implement using GitHub issues or some other Agile or Kanban tool.
* A branch where a test or staging deployment may be made with merged features that may not yet be ready for production
* A branch from which a production deployment may be made at any time

Our git workflow will involve a master and development branch.  The development branch will be the primary branch committed to from each feature branch and only when the development branch contains the MVP features or a major update thereafter will a PR be made back to the master branch.  

Feature branches will be created per major feature and will be branched from by team-member name <Feature Name> <Team Member>.  This will allow collaborative commits to the same feature, organized by team member for reference later.  Only when a feature is complete and confirmed to be working with dev will they be committed.

Standard rules apply: no team member may merge their own commits, everyone should stay up to date with dev, etc.
# Branch Layout

The repository on ManocLbas is divided into several branches:
* `stable/*`

    The branch from which releases are cut. When making a new major release a new stable/X.YY branch 
    is created at the current position of master. 
* `master`

    The main development branch against all approved new code should be written against.
* `topic/*`

    Small branches that are still in progress and target a specific set of features. They can be freely rebased. 
    Any change or bugfix should be created in a topic branch.


# Workflow

Manoc workflow on GitHub is inspired by the one used by Moose folks so you can read their documentation to learn about the [Development Workflow](https://metacpan.org/pod/Moose::Manual::Contributing#Development-Workflow) 

1. Update your local repository with the latest commits from the official repository
2. Create a new topic branch, based on the master branch
3. Hack away
4. Commit and push the topic branch to your forked repository
5. Submit a pull request through GitHub for that branch
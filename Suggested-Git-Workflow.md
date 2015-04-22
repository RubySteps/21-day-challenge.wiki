# Suggested git workflow

git allows for many different workflows... here's the one that I use, and that should give you the minimum of trouble when creating pull requests and keeping your code up to date. It consists of three main activities:

1. [Fork a repo](https://help.github.com/articles/fork-a-repo/)
2. [Sync a fork](https://help.github.com/articles/syncing-a-fork/)
3. [Use topic branches](http://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows#Topic-Branches)

Reading those links will give you the background you need. GitHub has [excellent documentation](https://help.github.com) for all things git and GitHub. Read it!

My suggested workflow has two key principles:

1. Don't commit to master
2. Create a new topic branch for each day

The following shows a mostly-commands summary of the GitHub documentation + my principles:

## Setup

Fork the [RubySteps/21-day-challenge repository](https://github.com/RubySteps/21-day-challenge/) using GitHub interface.

Next, clone your repository to your machine, add the upstream as an origin, and set the `--ff-only` merge option for the master branch:

```bash
git clone git@github.com:USERNAME/21-day-challenge.git
cd 21-day-challenge
git remote add upstream git@github.com:RubySteps/21-day-challenge.git
git config branch.master.mergeoptions  "--ff-only"
```

The `--ff-only` merge option means that when you pull from upstream master, git will refuse to update your local master you have any unique commits. It allows [fast-forwards](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) only.

## Staying up to date with upstream

Pulling the latest updates in to your master branch is easy, and with the `ff-only` option set you ensure that your local master matches upstream master.

```bash
git checkout master
git pull upstream master
```

## Adding new work

Create a topic branch off of master for each day's work.

```bash
git checkout -b day01 master
# commit, commit, commit
git push -u origin day01
```

The `-u` flag tells git to track this branch after pushing it to your remote. From now on, you can push new commits to your remote branch with a simple `git push`.

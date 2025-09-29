# Getting a Git Repository
We can obtain a Git repository in one of two following ways:
1) We can take a local directory that is currently not under version control and turn it into a Git repository, or
2) We can `clone` an existing Git repository from elsewhere.

### Initializing a Repository in an existing directory
To start controlling a existing project directory with Git, first we need to go to that project's directory and type the following command,
```
git init
```

This creates a new subdirectory named `.git` that contains all of our necessary repository files - a Git repository skeleton. At this point, nothing in our project is tracked yet.

If we want to start version-controlling the existing files, we should begin tracking those files and do an initial commit. We can do that using few commands - `git add` command specify the files that we want to track, followed by `git commit`:
```
git add *.c
git add LICENSE
git commit -m 'Initial project version'
```

### Cloning a existing repository
If we want to get a copy of an existing git repository, we can used the following command:
```
git clone <url>
```

> ***Note:*** *Instead of a getting just a working copy, Git receives a full copy of nearly all data that the server has. Every version of every file for the history of the project is pulled down by default when we run `git clone`. Even if our server gets corrupted, we can often use nearly any of the clones on any client to set the server back to the state it was in when it was cloned (We may lose some server-side hooks and such, but all the versioned data would be there)*

For example, we can clone the Git linkable library called libgit2 like this:
```
git clone https://github.com/libgit2/libgit2
```

If we want to clone the repository into a directory named something other than libgit2, we can specify the new directory name as an additional argument like this:
```
git clone https://github.com/libgit2/libgit2 mylibgit
```
This command does the same thing as the previous one, but the target directory is called `mylibgit`

Git has a number of different transfer protocols that we can use. The previous example uses the `https://` protocol, but we may also see `git://` or `user@server:path/to/repo.git`, which uses the SSH transfer protocol.
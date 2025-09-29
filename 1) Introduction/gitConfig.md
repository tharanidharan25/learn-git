# First-time git setup

Git comes with a tool called `git config` that lets us get and set configuration variables that control all aspects of how git looks and operates.

These variables are stored in three different places:
- `[path]/etc/gitconfig` file: Contains values applied to every user on the system and all their repositories. We can pass the `--system` to `git config`, it reads and writes from this file specifically.
- `~/.gitconfig` or `~./config/git/config` file: Values specifically to you, the user. We can make git read and write to this file specifically by passing the `--global` option and this affects all of the repositories we work with on this system.
- `config` file in the git directory (that is, `.git/config`) of whatever repository we're currently using: Specific to that single repository (Check in portfolio-dev repository). We can force git to read and write from this file using the `--local` option, but it is in fact the default. We need to be located inside the repository for this option to work properly by default.

> Each value overrides the values in the previous level, so values in `.git/config` trump over those in `[path]/etc/gitconfig`

#### Viewing where the config settings are coming from:
```
git config --list --show-origin
```
The above command opens with the pager, to qui the pager, press 'q'

or

use the below command to just print the data instead of going inside a pager.
```
git --no-pager config --list --show-origin
```

#### Your Identity
The first thing we should do when we install git is to set username and email id. Git commit uses this information and it's immutably baked into the commits we start creating:
```
git config --global user.name "Tharanidharan"
git config --global user.email "tharanidharan.ponselvam@gmail.com"
```

We need to do this only once if we pass the `--global` option, because then Git will always use that information for the user on that system. We can run the command without `--global` option to override the values for a particular project when we're in a particular project

#### Changing the default branch name
By default, Git will create a branch called `master` when we create a repository with `git init`.
To set a different name for the initial branch(e.g. main), we can run the following command and change the value of defaultBranch variable in the config file:
```
git config --global init.defaultBranch main
```

#### Checking the settings
We can run the following command to check the config settings:
```
git config --list
```
> We may see the same keys more than once, because Git reads the same from different files (`[path]/etc/gitconfig` and `~.git/config`, for example). In this case, Git uses the last value for each unique key it sees.

We can also check what Git thinks a specific key's value is by using the following command:
```
git config user.name
```

# New to Go?
Heketi is written in Go and if you are new to the language, it is *highly* encouraged you take [A Tour of Go](http://tour.golang.org/welcome/1).

# New to Github?
If you are new to the Github process, please see https://guides.github.com/introduction/flow/index.html.

# Development

## Workspace Setup

1. Fork the heketi Github project
1. Download latest Go to your system
1. Setup your [GOPATH](http://www.g33knotes.org/2014/07/60-second-count-down-to-go.html) environment
1. Type: `mkdir -p $GOPATH/src/github.com/heketi`
1. Type: `cd $GOPATH/src/github.com/heketi`
1. Type: `git clone https://github.com/heketi/heketi.git`
1. Type: `go get github.com/tools/godep`

Now you need to setup your repo where you will be pushing your changes into:

1. `git remote add github <<your forked github repo information>>`
1. `git fetch github`

**Verify your setup:**

1.  `git remote -v`
1.    `github https://github.com/<<yourGithubID>/heketi (fetch)`
1.    `github https://github.com/<<yourGithubID>/heketi (push)`
1.    `origin https://github.com/heketi/heketi.git (fetch)`
1.    `origin https://github.com/heketi/heketi.git (push)`



For more information about working with Github and Go please visit [blog.campoy.cat](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html).

## Editors
Our favorite editor is Sublime Text using the GoSublime package, but there are many others.  Please see [Geekmonkey.org](http://geekmonkey.org/2012/09/comparison-of-ides-for-google-go/) for an introduction to Go editors.

## Builds
From the top of the Heketi source tree, type: `make`

## Workflow
Here is a guide on how to work on a new patch.  In this example, we will work on a patch called *hellopatch*:

1. `git checkout master`
1. `git pull`
1. `git checkout -b hellopatch`

Do your work here and commit.

## Trying out your code

Go to the top of the tree and type: `make`.

This will build the server and the cli.  From one terminal type:

```
$ cp etc/heketi.json heketi.json
$ vi heketi.json  <--- Change "db" to --> "db": "heketi.db",
$ ./heketi -config=heketi.json
Heketi v2.1.0-dev-2-gcb07059
[heketi] INFO 2016/09/02 11:52:09 Loaded mock executor
[heketi] INFO 2016/09/02 11:52:09 Loaded simple allocator
[heketi] INFO 2016/09/02 11:52:09 GlusterFS Application Loaded
Listening on port 8080
```

On another terminal:

```
$ export HEKETI_CLI_SERVER=http://localhost:8080
$ cd client/cli/go
$ ./heketi-cli cluster list
...
```

### Unit Tests
Make sure to add unit tests to test your work or to adapt existing unit tests to cover the changed or extended behavior.  To run the unit tests, you can type `godep go test -v ./...` from the top of the tree.  Note that this will create a lot of noise while running through `vendor/`. In order to avoid this noise, use
```
godep go test -v $(go list ./... | grep -v /vendor/)
```

In order to only run the tests from a subdirectory, e.g. the `apps/gluster` directory, use
```
godep go test -v github.com/heketi/heketi/apps/glusterfs
```
where `github.com/heketi/heketi` is the path of the heketi checkout relative to `GOPATH`.

You can also run an individual unit test by appending `-run <TestName>` to the invocation of `go test`. In order for go to find the test, there are two options: Either call `go test` from the directory that contains the test, or specify the path in the invocation of `go test` as above. For example:
```
cd apps/glusterfs
godep go test -v -run TestVolumeEntryCreateFourBricks
```
alternatively from the top of the tree:
```
godep go test -v -run TestVolumeEntryCreateFourBricks github.com/heketi/heketi/apps/glusterfs
```

### Functional Tests
You should also execute the functional tests on your system. Depending on the mount memory you have, if you have 16G or more, then you can run the entire suite.  If you have 8 G or less, only run the TestSmokeTest.  See [Functional Tests](https://github.com/heketi/heketi/tree/master/tests/functional) for more information.

### Commit
When you commit your change and it fixes or closes an existing issue, please use the [Github Keywords](https://help.github.com/articles/closing-issues-via-commit-messages/) in your commit log so that the issue and the PR are linked.

**DO NOT USE GIT COMMIT --AMEND!** If you do, we will loose the ability to see changes from patch to patch.  That is a Gerrit thing which is not needed in a normal git workflow.

### Submitting the patch
Once you are ready to push, you will type the following:

1. `git push github hellopatch`

If you have enabled [Travis CI](https://travis-ci.org) on your repo, then the patch will be checked automatically.  

## Creating A Pull Request 
When you are satisfied with your changes, you will then need to go to your repo in GitHub.com create a pull request for your branch. 

> NOTE: You will need to provide unit tests for your changes.

### Squashing multiple commits into one 
If your branch has more than 5 commits, you may want to squash your many commits into a single commit to send as your pull request.  To do this, we will create a new branch from the one which has the change, squash the commits into one, then submit this new branch as a pull request.  Here are the steps for a branch called `hellopatch`:

* First, sync branch with master

1. `git checkout master`
1. `git pull`
1. `git checkout hellopatch`
1. `git merge master`

* Now create new squash branch

1. `git checkout -b hellopatch_pr`
1. `git rebase -i master`

* This will bring up an editor with something like:

```
pick e405b76 one
pick ac78522 two
...
pick bf34223 twentythree

# Rebase d03eaf9..bf34223 onto d03eaf9
#
# Commands:
#  p, pick = use commit
#  r, reword = use commit, but edit the commit message
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#  f, fixup = like "squash", but discard this commit's log message
#  x, exec = run command (the rest of the line) using shell
...
```

* Leave the first line with `pick` then change the rest of the lines with `pick` to `f` if you do not care about the commit messages, or `s` if you want to save the commit messages, and save.
* Update and cleanup the commit message of the newly created squashed commit:

1. `git commit -as --amend`

* Push this branch to the private repo and create a pull request.

1. `git push github hellopatch_pr`

## Reviewing a patch request
Let's say you want to verify a pull request in GitHub does what is supposed to.  You will need to get the pull request onto your local machine.  Let's say you want to download the pull request into a branch called pr_{id} where {id} is the pull request id.  Here is an example for downloading a pull request with the id of 5.

```
$ PULL_REQUEST_ID=5
$ git checkout master && git pull
$ git fetch origin pull/${PULL_REQUEST_ID}/head:pr_${PULL_REQUEST_ID}
$ git checkout pr_${PULL_REQUEST_ID}
$ git rebase master
```

## Debugging a patch
If a unit test fails, you need to debug and fix the issue. Some useful hints:

### Locally increase debug level
 Usually, an `Assert` will fail. Locate the place in the test file and insert this line some lines before the `Assert` to increase the logging verbosity just shortly before entering the critical path:
```
logger.SetLevel(utils.LEVEL_DEBUG)
```

### Improve usefulness of Assert printout
Frequently, the `Assert` statements just get a bool expression and can't do more than list the location of failure in their output. In order to debug the problem, Assert can be given (an arbitrary number of) additional arguments that will be printed as info. E.g. if
```
Assert(t, err == nil)
```
fails, then it means that the error was _not_ nil. This modification will additionally print the actual value of err that led to the failure:
```
Assert(t, err == nil, err)
```
That makes the assert much more useful in debugging.

## Running the server.

Use [vagrant-heketi](https://github.com/heketi/vagrant-heketi) to setup a demo cluster.  Build heketi, and copy into `storage0` replacing the version that came with the demo.
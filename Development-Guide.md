Heketi is written in Go and if you are new to go, it is *highly* encouraged you take [A Tour of Go](http://tour.golang.org/welcome/1).

### Setup

1. Fork the heketi Github project
1. Download latest Go to your system
1. Setup your [GOPATH](http://www.g33knotes.org/2014/07/60-second-count-down-to-go.html) environment
1. Type: `go get github.com/heketi/heketi`
1. `cd $GOPATH/src/github.com/heketi/heketi`
1. `go get -v ./...`

Now you need to setup your repo where you will be pushing your changes into:

1. `git remote add github <<your forked github repo information>>`
1. `git fetch github`

For more information about working with Github and Go please visit [blog.campoy.cat](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html).

### Workflow

Here is a guide on how to work on a new patch.  In this example, we will work on a patch called *hellopatch*:

1. `git checkout master`
1. `git pull`
1. `git checkout -b hellopatch`

Do you work here and commit.  Make sure to add unit tests to test your work.  To run the unit tests, you can type `go test -v ./...` from the top of the tree.  Once you are read to push, you will type the following:

1. `git push github hellopatch`

If you have enabled [Travis CI](https://travis-ci.org) on your repo, then the patch will be checked automatically.  When you are satisfied, you may then go to your repo in GitHub.com create a pull request.

> NOTE: You will need to provide unit tests for your changes.  Changes without unit tests will not be accepted.

### Running the server.

#### Plugin: Mock

Simply type `go run main.go`.

#### Plugin: GlusterFS
When using the `glusterfs` plugin, you will need to build the binary by typing `go build` on top of the tree.  This will build a program called `heketi`.  Copy this file and `plugins/glusterfs/scripts/ring.py` to a directory on your cluster.  You will also need to copy to this directory the private ssh key needed to ssh to the nodes.

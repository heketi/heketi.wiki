Heketi is written in Go and if you are new to the language, it is *highly* encouraged you take [A Tour of Go](http://tour.golang.org/welcome/1).

## Getting The Source

### Workspace Setup

1. Fork the heketi Github project
1. Download latest Go to your system
1. Setup your [GOPATH](http://www.g33knotes.org/2014/07/60-second-count-down-to-go.html) environment
1. Type: `go get github.com/heketi/heketi`
1. Type: `go get github.com/robfig/glock`
1.  Type: `glock sync github.com/heketi/heketi`

Now you need to setup your repo where you will be pushing your changes into:

1. `git remote add github <<your forked github repo information>>`
1. `git fetch github`

For more information about working with Github and Go please visit [blog.campoy.cat](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html).

### Workflow

Here is a guide on how to work on a new patch.  In this example, we will work on a patch called *hellopatch*:

1. `git checkout master`
1. `git pull`
1. `glock sync github.com/heketi/heketi`
1. `git checkout -b hellopatch`

Do your work here and commit.  Make sure to add unit tests to test your work.  To run the unit tests, you can type `go test -v ./...` from the top of the tree.  Once you are ready to push, you will type the following:

1. `git push github hellopatch`

If you have enabled [Travis CI](https://travis-ci.org) on your repo, then the patch will be checked automatically.  When you are satisfied, you may then go to your repo in GitHub.com create a pull request.

> NOTE: You will need to provide unit tests for your changes.

### Running the server.

Use [vagrant-heketi](https://github.com/heketi/vagrant-heketi) to setup a demo cluster.  Build heketi, and copy into `storage0` replacing the version that came with the demo.

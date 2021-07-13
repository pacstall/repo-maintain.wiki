# Welcome to the repo-maintain wiki!


### This is where you can find detailed info about `mr` that isn't shown on the README

`mr -I` can be run two different ways
1) without input, so just running `mr -I` will create a repo in whatever your `pwd` is (as long as it's empty)
2) With input, so running `mr -I my_repo` will create a repo called `my_repo` and cd into it

#### Docker information
`mr` comes with a shell script that sets up the docker container, and is located at `~/.local/share/repo-maintain/docker.sh`. This can be edited however you like, but it works out of the box, and unless you have a different setup and need something to be changed, you shouldn't have a reason to mess with it. A lot of it is commented out because `mr` will install a pacstall docker which is a modified [Ubuntu docker](https://hub.docker.com/_/ubuntu) with pacstall installed. If you don't want that, or you wish to install from the [pacstall install script](scripthttps://github.com/pacstall/pacstall#installing) every time, un-comment everything except the first line of `docker.sh`, and edit `mr`'s `-T` flag to use `ubuntu:latest` instead of `pacstall:latest`
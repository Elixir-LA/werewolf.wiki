Here, we create a Heroku application and deploy our Werewolf app to it.

## Create a Heroku application

Log into the Heroku dashboard and create a new application. Here, we'll call it `werewolf-elixir`, which should create a corresponding app at `werewolf-elixir.herokuapp.com`.

## Associate the Heroku Toolbelt CLI to properly use it.

This assumes you have the Heroku CLI library installed.

    # From the repository path...
    $ heroku git:remote -a werewolf-elixir
    # > set git remote heroku to https://git.heroku.com/werewolf-elixir.git

## Add Elixir buildpacks

Heroku Buildpacks are packages that ensure that the environment installs all the necessary system dependencies, like the Elixir language and Erlang VM. We will be using two buildpacks - one of which installs Elixir and Erlang, the other which installs the files necessary to build static assets for Phoenix.

    # First, we install the static buildpack
    $ heroku buildpacks:set https://github.com/gjaldon/phoenix-static-buildpack

    # Second, we install the Elixir buildpack, but insert it at the first position
    $ heroku buildpacks:add --index 1 https://github.com/HashNuke/heroku-buildpack-elixir

Reference:

* https://github.com/HashNuke/heroku-buildpack-elixir
* https://github.com/gjaldon/heroku-buildpack-phoenix-static

## Push the repo

On the next push to Heroku, Heroku will install the buildpacks.
I started trying to use Github actions and docker for continuous integration.

The "pedestrian" way of doing CI would be to have cron jobs in several machines, which continuously check the repositories (or handle a signal from a Github action) to trigger the build of individual packages.

What I am trying to do is to offload as much of that work to Github.

Proof of concept is here: https://github.com/sot/ska_pkg_builder_action
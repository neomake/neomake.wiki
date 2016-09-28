Neovim is tested in a pristine environment using a Docker container. Travis-ci runs tests automatically on any pull requests.

Tests are written in BDD-style using [Vader](https://github.com/junegunn/vader.vim).

To run the tests yourself, use the commands from the repository's `Makefile`.

- `make` runs `make testvim` and `make testnvim` by default, which does not use Docker.
- `make docker_test_all` runs all the tests in Docker containers (but unfortunately does not test against Neovim)
- `make docker_test DOCKER_VIM=vim73` runs the tests in a Docker container with Vim 7.3.x.
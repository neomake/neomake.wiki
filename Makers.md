This is a list of makers for which Neomake comes pre-configured, along with minutiae on their usage.

This list may be out of date, look at
[autoload/neomake/makers](https://github.com/neomake/neomake/tree/master/autoload/neomake/makers)
for all supported makers.

Ansible:
- [ansible-lint](https://github.com/willthames/ansible-lint), `:set ft=ansible` or use a [plugin to detect ansible filetype](https://github.com/pearofducks/ansible-vim)

API Blueprint:

- [drafter](https://github.com/apiaryio/drafter)

Applescript:

- osacompile

Asciidoc:

- [asciidoc](http://www.methods.co.nz/asciidoc/) (not enabled by default)
- [asciidoctor](http://asciidoctor.org/)

Beancount:

- [bean-check](http://furius.ca/beancount/)

Bib:

- [bibtex](https://ctan.org/pkg/bibtex) (not enabled by default)
    - Requires a .aux file of the same name as the .bib file to exist in the same directory.

C:

- clang
- gcc
- clang-tidy
- checkpatch
- [cppcheck](http://cppcheck.sourceforge.net/)

C++:

- clang++
- g++
- clang-tidy
- [cppcheck](http://cppcheck.sourceforge.net/)
- [cpplint](https://github.com/google/styleguide/tree/gh-pages/cpplint)

C#:
- MSC
- [MSBuild](https://github.com/Microsoft/msbuild) (not enabled by default)  
    - This maker require the msbuild(executable) to be added in PATH environment variable.

CFEngine 3:

- cf-promises

Chef (superset of Ruby):

- [foodcritic](http://www.foodcritic.io/)
- [cookstyle](https://docs.chef.io/cookstyle.html)
- plus all Ruby makers

Clojure:

- [clj-kondo](https://github.com/borkdude/clj-kondo)

Coffeescript:

- [coffeelint](http://www.coffeelint.org/)

Crystal:

- crystal
- [ameba](https://veelenga.github.io/ameba/)

CSS:

- [csslint](https://github.com/CSSLint/csslint)
- [stylelint](http://stylelint.io/)

CUDA:

- nvcc

D:

- [dmd](https://dlang.org/dmd-linux.html)

DocBook XML (docbk):

- [xmllint](http://xmlsoft.org/)

Elixir:

- credo (not enabled by default)
- dogma (not enabled by default)
- elixirc

Elm:

- [elm-make](https://github.com/elm-lang/elm-make)

Erlang:

- [erlc](http://erlang.org/doc/man/erlc.html) - the maker accepts some options:

    *   `b:neomake_erlang_erlc_rebar3_profile`

        In a Rebar3 project the maker uses the `default` profile for `include`/`ebin` paths by default. If the edited file's name ends in `_SUITE.erl` (for Common Test suites) or the file resides under a `test/` subdirectory of the project's directory, the maker uses the `test` profile. Setting buffer local `neomake_erlang_erlc_rebar3_profile` overrides this default profile selection mechanism.

    *   `b:neomake_erlang_erlc_target_dir` or `g:neomake_erlang_erlc_target_dir`

        If `_build` subdirectory exists in the project's directory, the maker puts build artifacts under `_build/neomake`. Otherwise, it puts the artifacts under a temporary directory which will be removed on exit. Setting a buffer local or global `neomake_erlang_erlc_target_dir` overrides the artifact output directory location.

    *   `b:neomake_erlang_erlc_extra_deps` or `g:neomake_erlang_erlc_extra_deps`

        By default, the maker finds `include` and `ebin` subdirectories of applications and libraries under `_build/{default,test}/lib` and `deps` in the project's directory. Using buffer local or global `neomake_erlang_erlc_extra_deps` it's possible to specify another directory where dependencies might be placed (for example `let g:neomake_erlang_erlc_extra_deps = ['_checkouts']` for [Rebar3's `_checkouts`](https://www.rebar3.org/docs/dependencies#section-checkout-dependencies)). For each dependency the maker figures out the `include` and `ebin` locations and appends them to the set of paths passed to the compiler.

fish:

- fish

Fortran

- gfortran
- ifort

Go:

- [golangci-lint](https://github.com/golangci/golangci-lint)
- [gometalinter](https://github.com/alecthomas/gometalinter)

    * Should `gometalinter --install` before use, or `--vendor` flag won't work properly, see https://github.com/alecthomas/gometalinter/issues/467

- go
- golint
- go vet

Haskell:

- hlint
- ghc-mod
- hdevtools
- cabal
- liquid (LiquidHaskell)

Stack projects are supported.

Help (Vim help files):

- proselint (not enabled by default)
- vimhelplint (needs manual installation, see contrib/vimhelplint)
- writegood

Idris:

- idris

Java:

- javac
- gradle
- mvn
- sbt
  - Consider adding `au BufWritePost *.java Neomake! sbt` to your (global or project-specific) `.vimrc`.

JavaScript / ECMAScript:

- [eslint](http://eslint.org/)
- [eslint_d](https://github.com/mantoni/eslint_d.js)
- [flow](https://github.com/facebook/flow)
- [jscs](http://jscs.info/)
- [jshint](https://github.com/jshint/jshint)
- [jsxhint](https://github.com/STRML/JSXHint)
- [semistandard](https://github.com/Flet/semistandard)
- [standard](http://standardjs.com/)
- tsc
- [xo](https://github.com/sindresorhus/xo)
- [rjsx](https://github.com/felipeochoa/rjsx-mode)

JSON:

- [jsonlint](https://github.com/zaach/jsonlint)

JSX:

- [jsxhint](https://github.com/STRML/JSXHint)
- [rjsx](https://github.com/felipeochoa/rjsx-mode)

  requires emacs >= 24 with [rjsx-mode](https://github.com/felipeochoa/rjsx-mode) installed from melpa
  - easiest way to install: <pre>emacs --quick --batch --eval="(progn(require 'package) (package-initialize) (add-to-list 'package-archives '(\"melpa\" . \"http://melpa.milkbox.net/packages/\") t) (setq url-http-attempt-keepalives nil) (package-refresh-contents) (package-install 'rjsx-mode))"</pre>


Julia:

- [Lint.jl](https://github.com/tonyhffong/Lint.jl)

Lex:

- flex

Lua:

- luac
- [luacheck](https://github.com/mpeterv/luacheck)

Mail:
- [proselint](https://github.com/amperser/proselint)

Markdown:

- [markdownlint](https://github.com/igorshubovych/markdownlint-cli)
- [mdl](https://github.com/mivok/markdownlint)
- [proselint](http://proselint.com)
- [vale](https://github.com/errata-ai/vale)
- [write-good](https://github.com/btford/write-good)

Matlab:

- mlint

Nim:

- nim

nix:

- nix-instantiate

Objective-C:

- clang
- gcc
- clang-tidy

Perl:

- perlcritic

PHP:

- [PHP interpreter linting](https://secure.php.net/manual/en/features.commandline.options.php)
- [PHP CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer)
- [PHP Mess Detector](http://phpmd.org/)
- [PHP Static Analysis Tool](https://github.com/phpstan/phpstan)
- [Psalm](https://github.com/vimeo/psalm)

Protocol Buffers:

- [prototool](https://github.com/uber/prototool)

Pug:

- [pug-lint](https://github.com/pugjs/pug-lint)

Puppet:

- puppet
- [puppet-lint](http://puppet-lint.com/)

PureScript:

- [pulp](https://github.com/bodil/pulp/)

Python:

- pep8
- flake8
- pyflakes
- pylama
- pylint
- python
- [vulture](https://github.com/jendrikseipp/vulture) [not enabled by default]
- [mypy](http://mypy-lang.org/) [not enabled by default]
- [py3kwarn](https://github.com/liamcurry/py3kwarn) [not enabled by default]

reStructuredText (RST, ReST, reST):

Superset of `Text`.

- Sphinx (sphinx-build) (enabled by default if `conf.py` is found).

  Uses `sphinx.source_dir` config variable to cache the source dir location,
  which defaults to the parent directory of where `conf.py` is found (it is
  looked for in `docs` and `doc` in the buffer's project root).
- rstlint
- rstcheck

Ruby:

- mri
- jruby
- [rubocop](http://batsov.com/rubocop/)
  - To turn on [Rails rules](https://rubocop.readthedocs.io/en/latest/cops/#rails), enable it in your `.rubocop.yml`:
    ```yaml
    Rails:
      Enabled: true
    ```
- reek
- rubylint

Rust:

- rustc
- [cargo](https://github.com/rust-lang/cargo)
    - This maker will by default invoke `cargo-check` command. You can configure the exact command, along with its args via the `g:neomake_rust_cargo_command` and `b:neomake_rust_cargo_command` lists (e.g. to check everything, including test modules, put `let g:neomake_rust_cargo_command = ['test', '--no-run']` in your .vimrc file).
- [clippy](https://github.com/Manishearth/rust-clippy)
    - This maker should be
      run explicitly using the command `:Neomake! clippy`. It needs a nightly
      build of Rust, and supports
      [rustup](https://github.com/rust-lang-nursery/rustup.rs).

Scala:

- scalac
- scalastyle
- sbt
  - Consider adding `au BufWritePost *.scala Neomake! sbt` to your (global or project-specific) `.vimrc`.

scss:

- [sass-lint](https://github.com/sasstools/sass-lint) node.js-based linter
- [scss-lint](https://github.com/brigade/scss-lint) ruby gem-based linter

Serpent:

- [serplint](https://github.com/beaugunderson/serplint)

sh / Bash (Shell):

- dash (not enabled by default)
- sh
- [shellcheck](https://www.shellcheck.net/)

Slim:

- [slim-lint](https://github.com/sds/slim-lint)

Spec:

- [rpmlint](https://github.com/rpm-software-management/rpmlint)

Solidity:

- [Solhint](https://github.com/protofire/solhint)
- [solium](https://github.com/duaraghav8/Solium)

Standard ML:

- smlnj

Stylus:

- [stylint](https://rosspatton.github.io/stylint/)

SQL:

- [sqlint](https://github.com/purcell/sqlint)

Swift:

- [swiftc](https://github.com/apple/swift)
- [swiftpm](https://github.com/apple/swift-package-manager)
- [swiftpmtest](https://github.com/apple/swift-package-manager) (Run tests with SwiftPM, off by default, run manually with `:Neomake swiftpmtest`)

TCL:

- Nagelfar

Tex/Latex:

- chktex
- lacheck
- [rubber](https://launchpad.net/rubber)
- [proselint](http://proselint.com)
- [pdflatex](https://www.tug.org/applications/pdftex/) (not enabled by default)

  You probably want to configure `-output-directory` when using it
  ([discussion](https://github.com/neomake/neomake/pull/1236#issuecomment-297984204)).

Text:

- proselint (not enabled by default)
- writegood (not enabled by default)

TOML:

- [tomlcheck](https://github.com/vmchale/tomlcheck)

TypeScript:

- tsc
- tslint
- eslint (not enabled by default, needs [typescript-eslint](https://github.com/typescript-eslint/typescript-eslint))

Verilog:

- iverilog

VHDL:

- [GHDL](https://github.com/tgingold/ghdl)

Vimscript:

- [vint](https://github.com/Kuniwak/vint)
- [vimlint](https://github.com/syngan/vim-vimlint)

  It can be installed using npm:
  [node-vimlint](https://www.npmjs.com/package/vimlint).

  Or you could create a wrapper script `vimlint` and add it to your PATH:

    ```sh
    #!/bin/sh
    /vimlint/bin/vimlint.sh -l /vimlint -p ~/Vcs/vim-vimlparser "$@"
    ```

  Where `/vimlint` is where you cloned/extracted
  [vimlint](https://github.com/syngan/vim-vimlint).

Vue:

- [eslint](http://eslint.org/)
- [eslint_d](https://github.com/mantoni/eslint_d.js)
- [semistandard](https://github.com/Flet/semistandard)
- [standard](http://standardjs.com/)

XML:

- [xmllint](http://xmlsoft.org/)

XSLT:

- [xmllint](http://xmlsoft.org/)

Yacc:

- bison

YAML:

- [yamllint](http://yamllint.readthedocs.org/)

Zsh:

- [shellcheck](https://www.shellcheck.net/) (not enabled by default, current
  versions do not support Zsh)
- zsh

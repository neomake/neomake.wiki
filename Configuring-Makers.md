Makers do not just have to be linters. For example, you could have a maker that opens the current file as a webpage in your web browser, or starts an HTTP server in the background, or send a notification.

## Filetype Makers

Filetype makers are run using `:Neomake`. The `maker.exe` (e.g. the value of `g:neomake_javascript_eslint_maker.exe` or its override `g:neomake_javascript_eslint_exe`) is passed the filename of the current buffer as its last argument. To execute a particular filetype maker, use `:Neomake makername`.

E.g. if the current file "myfile.js" is a `javascript` filetype, and `g:neomake_javascript_enabled_makers = ['eslint']` and `g:neomake_javascript_eslint_maker` is configured (it is by default, see https://github.com/neomake/neomake/blob/master/autoload/neomake/makers/ft/javascript.vim#L24-L30!) then `:Neomake` will run `eslint -f compact myfile.js`.

## Directory Makers

Directory makers are run using `:Neomake!`. They are run from the current buffer's CWD and are not passed any arguments besides what they are configured with in their config object.

E.g. if the current file is a `javascript` filetype, and `g:neomake_javascript_maker` is `grunt build`, then `:Neomake!` will simply run `grunt build`.
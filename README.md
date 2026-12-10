# Vim configuration

My simple vim configuration based on vim's native package support and git (Vim 8+ required).

## Install

    git clone --recursive https://code.f2n.me/finn/vim.git ~/.vim
    ln -s ~/.vim/.vimrc ~/
    pack/plugins/start/fzf/install --bin

Optionally you can use YouCompleteMe or set other custom configurations:

    cp ~/.vim/.vimrc.local .
    cd ~/.vim/pack/syntax/opt/YouCompleteMe/
    python3 install.py --all

### Optional dependencies for ALE linters/fixers


ALE supports a huge list of languages with associated fixers and linters: https://github.com/dense-analysis/ale/blob/master/supported-tools.md
Execute the following commands to help you to find available fixers or linters:

    :ALEFixSuggest
    :ALEInfo

Linters are enabled by default and available if their program is installed.

For ALE's python support you need to install for example flake8, eslint for Javascript or for html/htmldjango files use js-beautify:

    # Debian/Ubuntu
    apt-get install flake8 eslint node-js-beautify python3-autopep8 yamllint php-codesniffer yamllint

    # Arch Linux
    yay -S flake8 eslint js-beautify autopep8 yamllint php-codesniffer yamllint yamllint

    # others (e.g. yamlfix is not available via apt)
    pip install yamlfix

ALE's fixers need to be enabled, some are already enabled in .vimrc but you can modify it to suit your needs and put it in the .vimrc.local file.

## Update

    git pull --recurse-submodules origin master

## Included plugins

* Everforest color scheme: https://github.com/sainnhe/everforest (enabled by default)
* Happy Hacking color scheme: https://gitlab.com/yorickpeterse/happy_hacking.vim
* vim-devicons: https://github.com/ryanoasis/vim-devicons
* fzf.vim: https://github.com/junegunn/fzf.vim
* lightline.vim: https://github.com/itchyny/lightline.vim
* NERDTree: https://github.com/preservim/nerdtree
* NERD Commenter: https://github.com/preservim/nerdcommenter
* nerdtree-git-plugin: https://github.com/Xuyuanp/nerdtree-git-plugin
* fugitive.vim: https://github.com/tpope/vim-fugitive
* YouCompleteMe: https://github.com/ycm-core/YouCompleteMe
* ALE (Asynchronous Lint Engine: https://github.com/dense-analysis/ale

Please have a look at each plugin for detailed information.

## Some shortcuts and commands to remember

### General

Save and quit :-)

    :wq

Search

    /foobar

Jump to next seach result

    n

Search and replace

     :%s/search/replace/g

Change split's width and height


    Ctrl+W +/-: increase/decrease height (ex. 20<C-w>+)
    Ctrl+W >/<: increase/decrease width (ex. 30<C-w><)
    Ctrl+W _: set height (ex. 50<C-w>_)
    Ctrl+W |: set width (ex. 50<C-w>|)
    Ctrl+W =: equalize width and height of all windows


### fzf.vim

    <C-p>      :Files<CR>
    <leader>b  :Buffers<CR>
    <leader>g  :GFiles<CR>
    <leader>/  :Rg<Space>
    <leader>*  :Rg <C-r><C-w><CR>
    <leader>l  :BLines<CR>
    <leader>h  :History<CR>
    <leader>:  :Commands<CR>

### NERDTree

Toggle NERDTree

    <c-t>

### NERD Commenter

Toggle comment state of line or selected lines
(I've mapped leader to , with `let mapleader=","`)

    <leader>c<space>

### fugitive.vim

Commit

    :Git commit

### vim-gitmoji

While in insert mode (wrting commit message):

    <c-x><c-u>

### ALE

Fix file

    :ALEFix

Go to previous or next error

    <C-k> (previous)
    <C-j> (next)

### YouCompleteMe

Force auto completion suggestion

    <C-Space>

Close preview windows

    <c-w>z

GoToDefinition

    <C-g>

Jump back/forward after going to definition using vim's jumplist

    <C-O>
    <C-I>

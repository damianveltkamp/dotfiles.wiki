## Filetree configuration

In my setup I make use of [Fern](https://github.com/lambdalisue/fern.vim) file tree.
If you want to use the example below make sure you have these plugins installed:

- [Fern vim](https://github.com/lambdalisue/fern.vim)
- [Nerdfont vim](https://github.com/lambdalisue/nerdfont.vim)
- [Fern render nerdfont vim](https://github.com/lambdalisue/fern-renderer-nerdfont.vim)
- [Glyph palette vim](https://github.com/lambdalisue/glyph-palette.vim)

### Install a nerdfont

Also make sure you have installed a font from [nerdfont](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts),
in my setup I have installed the [hack](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/Hack) font.
After installing make sure to set the font as a default font in your terminal.

### Configuration

Below an example of how I have set up fern, make sure to put the code below in the folder
after/ftplugin/fern.vim inside your configuration directory otherwise this will not work.
The after/ftplugin folder is where you want to put configuration that you want to load after all other
settings have been loaded for a specific filetype. Ftplugin stands for filetype plugin so the
fern.vim configuration will be loaded for bufferd with filetype fern.

Below is vimscript:

```vim
" Enables nice colors for filetype icons
call glyph_palette#apply()

" Lets you open/close and enter files with enter key
nmap <buffer><expr> <CR> fern#smart#leaf("<Plug>(fern-action-open)", "<Plug>(fern-action-expand)", "<Plug>(fern-action-collapse)")

"Lets you open/close and enter files with left mouse button
nmap <buffer><expr> <2-LeftMouse> fern#smart#leaf('<Plug>(fern-action-open)', '<Plug>(fern-action-expand)', '<Plug>(fern-action-collapse)')

" Lets you create a new document / directory when pressing n key
nmap <buffer> n <Plug>(fern-action-new-path)

" Lets you remove a file or directory when pressing d
nmap <buffer> d <Plug>(fern-action-remove)

" Lets you move a file or directory when pressing m
nmap <buffer> m <Plug>(fern-action-move)

" Lets you rename a file or directory when pressing r
nmap <buffer> r <Plug>(fern-action-rename)

" Lets you reload the filetree when pressing Shift r
nmap <buffer> R <Plug>(fern-action-reload)

" Lets you open a file in a horizontal split when pressing b
nmap <buffer> b <Plug>(fern-action-open:split)

" Lets you open a file in vertical split when presing v
nmap <buffer> v <Plug>(fern-action-open:vsplit)

" Lets you mark multiple files to execute a action on when pressing Shift m
nmap <buffer> M <Plug>(fern-action-mark)

" Lets you show hidden files in filetree when pressing the keys sh
nmap <buffer> sh <Plug>(fern-action-hidden:set)

" Lets you hide hidden files in filetree when pressing the keys nsh
nmap <buffer> nsh <Plug>(fern-action-hidden:unset)
```

Put the following inside your init.lua file:

```lua
function setGlobalVariable( key, value)
  vim.api.nvim_set_var(key, value)
end

-- Unset default keymappings for fern
setGlobalVariable('fern#disable_default_mappings', 1)

-- Enables use of nerdfont
setGlobalVariable('fern#renderer', 'nerdfont')

-- Disable default filetree netrw from loading
setGlobalVariable('loaded_netrw', 1)
setGlobalVariable('loaded_netrwPlugin', 1)
setGlobalVariable('loaded_netrwFileHandlers', 1)
```

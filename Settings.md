## Sane default's

In my Nvim setup I have some sane default settings which will make your editing experience a lot more enjoyable.

<details>
<summary>Code to set all the sane defaults</summary>

#### Vimscript

```
syntax on
set mouse=a
set encoding=utf-8
set number=true
set relativenumber = true
set signcolumn=yes
set clipboard=unnamedplu
set expandtab=true
set tabstop=2
set shiftwidth=2
set softtabstop=2
set autoindent=true
set smartindent=true
set cindent=true
set hidden=true
set showmode=false
set backup=false
set undofile=true
set undodir=~./config/nvim/undodir
set scrolloff=16
```

</details>

### Syntax on

This setting enables syntax highlighting.

### Mouse = a

Enables the use of your mouse in all possible mode's.
This is a useful setting for people who are not yet comfortable with movement in Nvim.

### Encoding = utf-8

Sets the filetype encoding to utf-8.

### Number = true

Shows a column with line numbers on the left so you know on what line you are with your cursor.

### Relativenumber = true

Shows relative numbers in the same column as your line number, this makes it easy to see how many lines you need to move up or down.

### Signcolumn = yes

Makes sure the sign column is always open.

### Clipboard = unnamedplus

Makes copying between your system clipboard and Nvim clipboard possible.
This will make copying text from your Nvim possible.

### Expandtab = true

Makes sure you use the appropriate amount of space when pressing <tab> when in insert mode

### Tabstop = 2, Shiftwidth = 2, Softtabstop = 2

Makes sure that pressing <tab> only ads 2 spaces.

### Autoindent = true

Copies the indentation of the current line and applies it on the new line when pressing enter in insert mode.

### Smartindent = true

This setting will make indenting a lot more easy.

### Cindent = true

This setting does even a better job in some places then smartindent.

### Hidden = true

Makes it possible to open multiple buffers without having to save the previous buffer.

### Showmode = false

Makes sure there is no message displayed when entering for example insert mode, this is not necessary since its already displayed on the bottom left.

### Backup = false

This makes sure that there are no backup files being created while editing files.

### Undofile = true

This makes sure that there is a undofile being created so you can make use of the undo plugin.

### Undodir = ~./config/nvim/undodir

Sets a location for the undofile's to be saved to.

### Scrolloff = 16

Makes it possible so that when scrolling in the document the document will start scrolling when there are 16 lines between your cursor and the bottom of the file.

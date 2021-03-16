## Theme documentation

In my setup I make use of the [Onedark vim](https://github.com/joshdick/onedark.vim) theme and
[lualine](https://github.com/hoob3rt/lualine.nvim) status line.
If you want to look up all themes for the status line check [here](https://github.com/hoob3rt/lualine.nvim/blob/master/THEMES.md).
In order to set this up you can add the following to your setup.

```lua
-- Options for onedark colorscheme
vim.api.nvim_command([[
-- Sets colorscheme to onedark
colorscheme onedark

-- Makes comments italic
highlight Comment cterm=italic gui=italic

-- Hides end of buffer filler lines
let g:onedark_hide_endofbuffer=1

--- Enables italics if your terminal supports it
let g:onedark_terminal_italics=1

-- Enables the 256 colors in your terminal for nicer colors
let g:onedark_termcolors=256

-- Makes your CursorLineNR a nice blue color
hi CursorLineNR guibg=#8ac6f2 |

-- Makes the number insude your CursorLineNR black
hi CursorLineNR guifg=#000000

" checks if your terminal has 24-bit color support
if (has("termguicolors"))
    set termguicolors
    hi LineNr ctermbg=NONE guibg=NONE
endif
]])

-- Import the lualine status line
local lualine = require('lualine')

-- Set the lualine
lualine.status()

-- Set theme to wombat
lualine.options.theme = 'wombat'

-- Set empty separators
lualine.options.section_separators = {'', ''}
```

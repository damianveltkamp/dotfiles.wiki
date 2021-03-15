## Plugins

In this setup I make use of the folowing plugins:

- Plugin package manager: [Packer nvim](https://github.com/wbthomason/packer.nvim)
- Git integration inside nvim: [Vim fugitive](https://github.com/tpope/vim-fugitive)
- Html emmet: [Emmet vim](https://github.com/mattn/emmet-vim)
- Fuzzy finding files and grepping words and much more: [Telescope nvim](https://github.com/nvim-telescope/telescope.nvim)
- Highly extensible file tree: [Fern vim](https://github.com/lambdalisue/fern.vim)
- Plugin that handles the use of nerdfonts: [Nerdfont vim](https://github.com/lambdalisue/nerdfont.vim)
- Plugin that adds file type icons with nerdfont: [Fern render nerdfont vim](https://github.com/lambdalisue/fern-renderer-nerdfont.vim)
- Plugin that adds colors to file type icons: [Glyph palette vim](https://github.com/lambdalisue/glyph-palette.vim)
- Plugin that makes commenting out code easy: [Vim commentary](https://github.com/tpope/vim-commentary)
- Plugin that makes surrounding words easy: [Vim surround](https://github.com/tpope/vim-surround)
- Shows git file changes in sign column: [Vim gitgutter](https://github.com/airblade/vim-gitgutter)
- Shows a nice status line on the bottom of the file: [Lualine nvim](https://github.com/hoob3rt/lualine.nvim)
- Makes searching for letters in a sentence easy by highlighting: [Quick scope](https://github.com/unblevable/quick-scope)
- Makes using twig inside html a bit more easy: [Vim twig](https://github.com/nelsyeung/twig.vim)
- Provides a undo tree so you can undo changes quickly: [Undotree](https://github.com/mbbill/undotree)
- Provides language server protocol capability's for a lot of languages: [Nvim lspconfig](https://github.com/neovim/nvim-lspconfig)
- Provides completion behaviour for LSP and more: [Nvim compe](https://github.com/hrsh7th/nvim-compe)
- Displays a light bulb in the sign column for lines with code actions: [Nvim light bulb](https://github.com/kosayoda/nvim-lightbulb)
- Inserts closing tags when opening tags: [Auto pairs](https://github.com/jiangmiao/auto-pairs)
- Makes snippets possible for LSP: [Snippets nvim](https://github.com/norcalli/snippets.nvim)
- A nice dark color theme: [Onedark vim](https://github.com/joshdick/onedark.vim)
- Adds icons inside completion window: [Lspkind nvim](https://github.com/onsails/lspkind-nvim)

### Installing plugins with packer in Lua

```lua
vim.cmd [[packadd packer.nvim]]
return require('packer').startup(function()
  use {'wbthomason/packer.nvim', opt = true}
  use 'tpope/vim-fugitive'
  use 'mattn/emmet-vim'
  use {
    'nvim-telescope/telescope.nvim',
    requires = {{'nvim-lua/popup.nvim'}, {'nvim-lua/plenary.nvim'}, {'nvim-telescope/telescope-fzy-native.nvim'}}
  }
  use 'gruvbox-community/gruvbox'
  use 'lambdalisue/fern.vim'
  use 'lambdalisue/nerdfont.vim'
  use 'lambdalisue/fern-renderer-nerdfont.vim'
  use 'lambdalisue/glyph-palette.vim'
  use 'tpope/vim-commentary'
  use 'tpope/vim-surround'
  use 'airblade/vim-gitgutter'
  use {
    'hoob3rt/lualine.nvim',
    requires = {'kyazdani42/nvim-web-devicons', opt = true},
    config = function()
      require('lualine').status{
        sections = {
          lualine_a = { 'mode' },
          lualine_b = {
            {'branch', icon = 'ÓúÇ', upper = true, color = {fg = '#000000', bg = '#FFA1AA'}}
          },
          lualine_c = { 'filename' },
          lualine_x = { 'encoding', 'filetype' },
          lualine_y = { 'progress' },
          lualine_z = { 'location'  },
        }
      }
    end
  }
  use 'unblevable/quick-scope'
  use 'lumiliet/vim-twig'
  use 'mbbill/undotree'
  use 'neovim/nvim-lspconfig'
  use 'hrsh7th/nvim-compe'
  use 'kosayoda/nvim-lightbulb'
  use 'jiangmiao/auto-pairs'
  use 'norcalli/snippets.nvim'
  use 'joshdick/onedark.vim'
  use 'onsails/lspkind-nvim'
end)
```

## Plugins

In this setup I make use of the folowing plugins:

- [Packer nvim](https://github.com/wbthomason/packer.nvim)
- [Vim fugitive](https://github.com/tpope/vim-fugitive)
- [Emmet vim](https://github.com/mattn/emmet-vim)
- [Telescope nvim](https://github.com/nvim-telescope/telescope.nvim)
- [Fern vim](https://github.com/lambdalisue/fern.vim)
- [Nerdfont vim](https://github.com/lambdalisue/nerdfont.vim)
- [Fern render nerdfont vim](https://github.com/lambdalisue/fern-renderer-nerdfont.vim)
- [Glyph palette vim](https://github.com/lambdalisue/glyph-palette.vim)
- [Vim commentary](https://github.com/tpope/vim-commentary)
- [Vim surround](https://github.com/tpope/vim-surround)
- [Vim gitgutter](https://github.com/airblade/vim-gitgutter)
- [Lualine nvim](https://github.com/hoob3rt/lualine.nvim)
- [Quick scope](https://github.com/unblevable/quick-scope)
- [Vim twig](https://github.com/nelsyeung/twig.vim)
- [Undotree](https://github.com/mbbill/undotree)
- [Nvim lspconfig](https://github.com/neovim/nvim-lspconfig)
- [Nvim compe](https://github.com/hrsh7th/nvim-compe)
- [Nvim lightbulb](https://github.com/kosayoda/nvim-lightbulb)
- [Auto pairs](https://github.com/jiangmiao/auto-pairs)
- [Snippets nvim](https://github.com/norcalli/snippets.nvim)
- [Onedark vim](https://github.com/joshdick/onedark.vim)
- [Lspkind nvim](https://github.com/onsails/lspkind-nvim)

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

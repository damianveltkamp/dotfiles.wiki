## LSP configuration

If you want to look if your language is supported by nvim-lspconfig check the [language list](https://github.com/neovim/nvim-lspconfig/blob/master/CONFIG.md).
Here you will also find instructions on how to set up a language server for your language.
Below I will be explaining how to set up language support for javascript/typrescipt and how to enable linting and formatting.

### Setting up tsserver

In order to set up tsserver you first have to download the [typescript-language-server](https://github.com/theia-ide/typescript-language-server).
You can do this by globally installing this package with npm by doing the following:

```
npm install -g typescript-language-server
```

Now we need to set up the server in Nvim by doing the following:

```lua
require'lspconfig'.tsserver.setup{}
```

Above is the most basic setup there is, you don't get autocompletion out of the box but we can set up some more fancy stuff.

### On attach

If you want to set extra functionality for your language server you can do this by adding a on_attach function inside the setup{} brackets.

```lua
local on_attach = function(client, bufnr)
  -- Fancy stuff goes here for example custom keybindings
end

require'lspconfig'.tsserver.setup{
  on_attach = on_attach
}
```

Setting up keymappings:

```lua
local on_attach = function(client, bufnr)
  local function buf_set_keymap(...) vim.api.nvim_buf_set_keymap(bufnr, ...) end
  local options = { noremap=true }

  -- The first argument in the set_keymap function is the mode
  -- Second argument in set_keymap are the keys that are bound
  -- Third argument is the function to call when the keys are pressed
  buf_set_keymap('n', 'gd', '<Cmd>lua vim.lsp.buf.definition()<CR>', opts)
  buf_set_keymap('n', 'ghi', '<Cmd>lua vim.lsp.buf.hover()<CR>', opts)
  buf_set_keymap('n', 'gsi', '<cmd>lua vim.lsp.buf.signature_help()<CR>', opts)
  buf_set_keymap('n', 'gi', '<cmd>lua vim.lsp.buf.implementation()<CR>', opts)
  buf_set_keymap('n', '[d', '<Cmd>lua vim.lsp.diagnostic.goto_prev()<CR>', opts)
  buf_set_keymap('n', ']d', '<Cmd>lua vim.lsp.diagnostic.goto_next()<CR>', opts)
end
```

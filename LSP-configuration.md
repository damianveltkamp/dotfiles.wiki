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

#### On attach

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

### Setting up Eslint and prettier

If you want linting and prettier to work you have to install [efm languageserver](https://github.com/mattn/efm-langserver),
[eslint_d](https://www.npmjs.com/package/eslint_d) and [prettier](https://prettier.io/docs/en/install.html).

Installation command efm:

```
brew install efm-langserver
```

Installation command eslint_d:

```
npm install -g eslint_d
```

Installation command prettier:

```
npm install -g prettier
```

#### Configuring efm-langserver

Code below is how you set up efm with linting and prettier

```lua
-- Below is a variable in wich you specify where you have prettier installed
-- make sure you update the formatCommand path to the location where you have installed prettier
local prettier = {
  formatCommand = os.getenv('HOME') .. '/.nvm/versions/node/v14.15.4/bin/prettier ${--config-precedence:configPrecedence} ${--tab-width:tabWidth} ${--single-quote:singleQuote} ${--trailing-comma:trailingComma} --stdin-filepath ${INPUT}',
  formatStdin = true
}

-- Below is a variable in wich you specify where eslint_d is installed, you dont need to change this
-- as it should be the same for you.
local eslint = {
  lintCommand = "eslint_d -f unix --stdin",
  lintIgnoreExitCode = true,
  lintStdin = true
}

-- Below you can set some formatting options for prettier
-- Format options for prettier
local format_options_prettier = {
  tabWidth = 2,
  singleQuote = true,
  trailingComma = 'all',
  configPrecedence = 'prefer-file'
}

-- Below is a list of languages and a list of servers you want per language
-- so for typescript we have prettier and eslint for example
local languages = {
  typescript = {prettier, eslint},
  javascript = {prettier, eslint},
  typescriptreact = {prettier, eslint},
  javascriptreact = {prettier, eslint},
  yaml = {prettier},
  json = {prettier},
  html = {prettier},
  scss = {prettier},
  css = {prettier},
  markdown = {prettier}
}

-- Below is where you setup the efm language server and add the on_attach function
-- and add all the filetypes you want this server to be appended on.
require'lspconfig'.efm.setup{
  on_attach = on_attach,

  -- Tell efm what filetypes to append to
  filetypes = vim.tbl_keys(languages),

  -- Set some extra settings
  init_options = {
    -- Enable document formatting
    documentFormatting = true,

    -- Enable hover information functionality
    hover = true,

    -- Enable the use of symbols
    documentSymbol = true,

    -- Enable the use of code actions
    codeAction = true,

    -- Enable autocompletion popup
    completion = true
  },

  settings = {
    -- This is the location where error messages wil be written to
    -- this is nice for debugging your language server
    log_file = '~/.config/efm.log',

    -- These are the paths efm will look for eslint settings and prettier settings
    -- inside a project you are working on
    rootMarkers = {
      ".lua-format",
      ".eslintrc.cjs",
      ".eslintrc",
      ".eslintrc.json",
      ".eslintrc.js",
      ".prettierrc",
      ".prettierrc.js",
      ".prettierrc.json",
      ".prettierrc.yml",
      ".prettierrc.yaml",
      ".prettier.config.js",
      ".prettier.config.cjs",
    },

    -- Setting the languages
    languages = languages,
  }
}
```

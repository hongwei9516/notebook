# Nvim Lsp 配置

## option

```lua
local function gh(repo)
    return 'https://github.com/' .. repo
end

local plugins = {
    gh 'mason-org/mason.nvim',
    gh 'folke/lazydev.nvim',
}

vim.pack.add(plugins)

require 'mason'.setup()

-- lsp 配置
vim.lsp.config('lua_ls', {
    cmd = { 'lua-language-server' },
    root_markers = { 'init.lua' },
})

-- lsp 启用
vim.lsp.enable({ 'lua_ls' })
```

## keymaps

```lua
vim.api.nvim_create_autocmd('LspAttach', {
    callback = function(ev)
        local buf = ev.buf

        local function map(lhs, rhs, desc, mode)
            mode = mode or 'n'
            vim.keymap.set(mode, lhs, rhs, { buffer = buf, desc = desc, silent = true })
        end
        -- Navigation
        map('gd', vim.lsp.buf.definition, 'LSP: Definition')
        map('gI', vim.lsp.buf.implementation, 'LSP: Implementation')
        map('gR', vim.lsp.buf.references, 'LSP: References')
        map('gD', vim.lsp.buf.declaration, 'LSP: Declaration')

        -- Diagnostics
        map('gl', vim.diagnostic.open_float, 'Diagnostic: Show')
        map('<leader>lj', function() vim.diagnostic.jump({ count = 1 }) end, 'Diagnostic: Next')
        map('<leader>lk', function() vim.diagnostic.jump({ count = -1 }) end, 'Diagnostic: Previous')
        map('<leader>lq', vim.diagnostic.setloclist, 'Diagnostic: Location List')

        -- LSP actions
        map('<leader>la', vim.lsp.buf.code_action, 'LSP: Code Action')
        map('<leader>lr', vim.lsp.buf.rename, 'LSP: Rename')
        map('<leader>ls', vim.lsp.buf.signature_help, 'LSP: Signature Help')

        -- Formatting
        map('<leader>lf', function() vim.lsp.buf.format({ async = true, bufnr = buf }) end, 'LSP: Format')
    end
})

-- LSP status
vim.keymap.set("n", "<leader>li", "<cmd>checkhealth vim.lsp<CR>", { desc = "LSP: Check Health" })
code
```

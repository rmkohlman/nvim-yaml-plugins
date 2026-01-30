# nvim-yaml-plugins

Pre-configured Neovim plugin definitions in YAML format for use with [nvp (NvimOps)](https://github.com/rmkohlman/devopsmaestro).

## Usage

Install plugins directly from URLs:

```bash
# Install a single plugin from this repo
nvp plugin add --url https://raw.githubusercontent.com/rmkohlman/nvim-yaml-plugins/main/plugins/telescope.yaml

# Or use the short GitHub raw URL format
nvp plugin add --url github:rmkohlman/nvim-yaml-plugins/plugins/telescope.yaml
```

## Available Plugins

| Plugin | Description | Category |
|--------|-------------|----------|
| [telescope](plugins/telescope.yaml) | Fuzzy finder for files, grep, buffers | navigation |
| [treesitter](plugins/treesitter.yaml) | Syntax highlighting and code parsing | syntax |
| [treesitter-textobjects](plugins/treesitter-textobjects.yaml) | Text objects based on treesitter | editing |
| [nvim-cmp](plugins/nvim-cmp.yaml) | Completion engine with multiple sources | completion |
| [lspconfig](plugins/lspconfig.yaml) | LSP configuration with common servers | lsp |
| [mason](plugins/mason.yaml) | LSP/DAP/linter/formatter installer | lsp |
| [gitsigns](plugins/gitsigns.yaml) | Git signs in the gutter and git hunks | git |
| [lazygit](plugins/lazygit.yaml) | LazyGit integration | git |
| [lualine](plugins/lualine.yaml) | Statusline plugin | ui |
| [which-key](plugins/which-key.yaml) | Keybinding hints popup | ui |
| [alpha](plugins/alpha.yaml) | Dashboard/start screen | ui |
| [colorscheme](plugins/colorscheme.yaml) | Tokyo Night colorscheme | colorscheme |
| [autopairs](plugins/autopairs.yaml) | Auto-close brackets and quotes | editing |
| [comment](plugins/comment.yaml) | Comment toggling with motions | editing |
| [surround](plugins/surround.yaml) | Surround text objects | editing |
| [copilot](plugins/copilot.yaml) | GitHub Copilot integration | ai |

## Plugin YAML Format

Each plugin is defined in YAML with the following structure:

```yaml
apiVersion: nvp/v1
kind: Plugin
metadata:
  name: plugin-name
  description: What this plugin does
  category: category
  tags:
    - tag1
    - tag2
spec:
  repo: "author/plugin-repo"
  branch: "main"  # optional
  version: "*"    # optional
  lazy: true      # optional, default true
  event:          # optional lazy-load events
    - BufReadPre
    - BufNewFile
  cmd:            # optional lazy-load commands
    - SomeCommand
  ft:             # optional lazy-load filetypes
    - lua
    - python
  dependencies:   # optional plugin dependencies
    - "nvim-lua/plenary.nvim"
  opts:           # optional plugin options (passed to setup())
    option1: value1
  config: |       # optional Lua config code
    -- Lua code here
  keys:           # optional keymaps
    - key: "<leader>ff"
      cmd: "<cmd>SomeCommand<cr>"
      desc: "Description"
```

## Contributing

Feel free to submit PRs with new plugin configurations or improvements to existing ones!

## License

MIT License - Use these configurations freely in your own setups.

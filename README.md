# nvim-yaml-plugins

Pre-configured Neovim plugin and theme definitions in YAML format for use with [nvp (NvimOps)](https://github.com/rmkohlman/devopsmaestro).

## Usage

### Plugins

Install plugins directly from URLs:

```bash
# Install a single plugin
nvp apply --url github:rmkohlman/nvim-yaml-plugins/plugins/telescope.yaml

# Install multiple plugins
nvp apply --url github:rmkohlman/nvim-yaml-plugins/plugins/telescope.yaml \
          --url github:rmkohlman/nvim-yaml-plugins/plugins/treesitter.yaml
```

### Themes

Install themes and set as active:

```bash
# Install a theme from this repo
nvp theme apply --url github:rmkohlman/nvim-yaml-plugins/themes/catppuccin-mocha.yaml

# Set as active theme
nvp theme use catppuccin-mocha

# Generate Lua files (includes palette for other plugins)
nvp theme generate
```

## Available Themes

| Theme | Category | Plugin | Description |
|-------|----------|--------|-------------|
| [tokyonight-custom](themes/tokyonight-custom.yaml) | dark | folke/tokyonight.nvim | Custom Tokyo Night with deeper blues |
| [tokyonight-night](themes/tokyonight-night.yaml) | dark | folke/tokyonight.nvim | Tokyo Night - A clean, dark theme |
| [catppuccin-mocha](themes/catppuccin-mocha.yaml) | dark | catppuccin/nvim | Catppuccin Mocha - Soothing pastel theme |
| [catppuccin-latte](themes/catppuccin-latte.yaml) | light | catppuccin/nvim | Catppuccin Latte - Soothing light theme |
| [gruvbox-dark](themes/gruvbox-dark.yaml) | dark | ellisonleao/gruvbox.nvim | Gruvbox Dark - Retro groove colors |
| [nord](themes/nord.yaml) | dark | shaunsingh/nord.nvim | Nord - Arctic, north-bluish theme |
| [rose-pine](themes/rose-pine.yaml) | dark | rose-pine/neovim | Rose Pine - Natural pine with soho vibes |
| [kanagawa](themes/kanagawa.yaml) | dark | rebelot/kanagawa.nvim | Kanagawa - Inspired by the famous painting |

### Theme Features

Themes generate a color palette that other plugins can use:

```lua
-- In your plugin configs:
local palette = require("theme").palette

-- Access colors
local bg = palette.colors.bg
local fg = palette.colors.fg

-- Use built-in helpers
local lualine_theme = require("theme").lualine_theme()
local bufferline_hl = require("theme").bufferline_highlights()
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

## YAML Formats

### Plugin YAML

```yaml
apiVersion: devopsmaestro.io/v1
kind: NvimPlugin
metadata:
  name: plugin-name
  description: What this plugin does
  category: category
  tags:
    - tag1
spec:
  repo: "author/plugin-repo"
  lazy: true
  event:
    - BufReadPre
  dependencies:
    - "nvim-lua/plenary.nvim"
  opts:
    option1: value1
  keys:
    - key: "<leader>ff"
      cmd: "<cmd>SomeCommand<cr>"
      desc: "Description"
```

### Theme YAML

```yaml
apiVersion: devopsmaestro.io/v1
kind: NvimTheme
metadata:
  name: my-theme
  description: My custom theme
  author: username
  category: dark
spec:
  plugin:
    repo: "folke/tokyonight.nvim"
  style: night
  transparent: false
  colors:
    bg: "#1a1b26"
    bg_dark: "#16161e"
    fg: "#c0caf5"
    blue: "#7aa2f7"
    # ... more colors
  options:
    styles:
      sidebars: dark
      floats: dark
```

## Contributing

Feel free to submit PRs with new plugin or theme configurations!

## License

MIT License - Use these configurations freely in your own setups.

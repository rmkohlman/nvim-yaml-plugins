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
| [tokyonight-ocean](themes/tokyonight-ocean.yaml) | dark | folke/tokyonight.nvim | Tokyo Night Ocean variant |
| [catppuccin-mocha](themes/catppuccin-mocha.yaml) | dark | catppuccin/nvim | Catppuccin Mocha - Soothing pastel theme |
| [catppuccin-latte](themes/catppuccin-latte.yaml) | light | catppuccin/nvim | Catppuccin Latte - Soothing light theme |
| [gruvbox-dark](themes/gruvbox-dark.yaml) | dark | ellisonleao/gruvbox.nvim | Gruvbox Dark - Retro groove colors |
| [nord](themes/nord.yaml) | dark | shaunsingh/nord.nvim | Nord - Arctic, north-bluish theme |
| [rose-pine](themes/rose-pine.yaml) | dark | rose-pine/neovim | Rose Pine - Natural pine with soho vibes |
| [kanagawa](themes/kanagawa.yaml) | dark | rebelot/kanagawa.nvim | Kanagawa - Inspired by the famous painting |
| [dracula](themes/dracula.yaml) | dark | Mofiqul/dracula.nvim | Dracula - Classic dark theme |
| [everforest](themes/everforest.yaml) | dark | sainnhe/everforest | Everforest - Comfortable green-based theme |
| [onedark](themes/onedark.yaml) | dark | navarasu/onedark.nvim | One Dark - Atom-inspired theme |
| [solarized-dark](themes/solarized-dark.yaml) | dark | maxmx03/solarized.nvim | Solarized Dark - Precision colors |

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

### Core

| Plugin | Description | Category |
|--------|-------------|----------|
| [colorscheme](plugins/colorscheme.yaml) | Tokyo Night colorscheme | colorscheme |
| [treesitter](plugins/treesitter.yaml) | Syntax highlighting and code parsing | syntax |
| [treesitter-textobjects](plugins/treesitter-textobjects.yaml) | Text objects based on treesitter | editing |
| [lspconfig](plugins/lspconfig.yaml) | LSP configuration with common servers | lsp |
| [mason](plugins/mason.yaml) | LSP/DAP/linter/formatter installer | lsp |
| [nvim-cmp](plugins/nvim-cmp.yaml) | Completion engine with multiple sources | completion |

### Navigation & Search

| Plugin | Description | Category |
|--------|-------------|----------|
| [telescope](plugins/telescope.yaml) | Fuzzy finder for files, grep, buffers | navigation |
| [harpoon](plugins/harpoon.yaml) | Quick file navigation | navigation |
| [nvim-tree](plugins/nvim-tree.yaml) | File explorer tree | navigation |

### UI & Appearance

| Plugin | Description | Category |
|--------|-------------|----------|
| [lualine](plugins/lualine.yaml) | Statusline plugin | ui |
| [bufferline](plugins/bufferline.yaml) | Buffer tabs | ui |
| [alpha](plugins/alpha.yaml) | Dashboard/start screen | ui |
| [which-key](plugins/which-key.yaml) | Keybinding hints popup | ui |
| [dressing](plugins/dressing.yaml) | Improved UI for vim.ui.select/input | ui |
| [indent-blankline](plugins/indent-blankline.yaml) | Indent guides | ui |
| [todo-comments](plugins/todo-comments.yaml) | Highlight and search TODO comments | ui |
| [trouble](plugins/trouble.yaml) | Pretty diagnostics list | ui |

### Git

| Plugin | Description | Category |
|--------|-------------|----------|
| [gitsigns](plugins/gitsigns.yaml) | Git signs in the gutter | git |
| [lazygit](plugins/lazygit.yaml) | LazyGit integration | git |

### Editing

| Plugin | Description | Category |
|--------|-------------|----------|
| [autopairs](plugins/autopairs.yaml) | Auto-close brackets and quotes | editing |
| [comment](plugins/comment.yaml) | Comment toggling with motions | editing |
| [surround](plugins/surround.yaml) | Surround text objects | editing |
| [substitute](plugins/substitute.yaml) | Enhanced substitution | editing |
| [vim-maximizer](plugins/vim-maximizer.yaml) | Toggle maximize current window | editing |

### Formatting & Linting

| Plugin | Description | Category |
|--------|-------------|----------|
| [formatting](plugins/formatting.yaml) | Code formatting with conform.nvim | formatting |
| [linting](plugins/linting.yaml) | Linting with nvim-lint | linting |

### AI & Copilot

| Plugin | Description | Category |
|--------|-------------|----------|
| [copilot](plugins/copilot.yaml) | GitHub Copilot integration | ai |
| [copilot-cmp](plugins/copilot-cmp.yaml) | Copilot completion source for nvim-cmp | ai |
| [copilot-chat](plugins/copilot-chat.yaml) | Copilot Chat integration | ai |

### Terminal & Session

| Plugin | Description | Category |
|--------|-------------|----------|
| [toggleterm](plugins/toggleterm.yaml) | Terminal toggle management | terminal |
| [auto-session](plugins/auto-session.yaml) | Session management | session |

### Database

| Plugin | Description | Category |
|--------|-------------|----------|
| [dadbod](plugins/dadbod.yaml) | Database interface | database |
| [dadbod-ui](plugins/dadbod-ui.yaml) | UI for dadbod | database |
| [dadbod-completion](plugins/dadbod-completion.yaml) | SQL completion for dadbod | database |
| [dbee](plugins/dbee.yaml) | Alternative database explorer | database |

### Markdown & Notes

| Plugin | Description | Category |
|--------|-------------|----------|
| [render-markdown](plugins/render-markdown.yaml) | Render markdown in buffer | markdown |
| [markdown-preview](plugins/markdown-preview.yaml) | Preview markdown in browser | markdown |
| [obsidian](plugins/obsidian.yaml) | Obsidian.nvim integration | notes |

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

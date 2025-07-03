This page documents how VectorCode may be used with some other Neovim plugins.
The integrations are implemented under 
[`lua/vectorcode/integrations`](https://github.com/Davidyz/VectorCode/tree/main/lua/vectorcode/integrations).
If you want to customise how vectorcode works with other plugin or try to use it
with a plugin that is not yet supported, feel free to take a look at the code.


> This page is updated alongside the `main` branch of VectorCode. Some features
> may not be in the release yet, but if it's documented here, you can expect it 
> to be in the release in in a few days.

<!-- mtoc-start -->

* [General Tips](#general-tips)
  * [Lazy Loading](#lazy-loading)
* [milanglacier/minuet-ai.nvim](#milanglacierminuet-ainvim)
* [olimorris/codecompanion.nvim](#olimorriscodecompanionnvim)
* [nvim-lualine/lualine.nvim](#nvim-lualinelualinenvim)
* [CopilotC-Nvim/CopilotChat.nvim](#copilotc-nvimcopilotchatnvim)
  * [Setup](#setup)
    * [Configuration Options](#configuration-options)
      * [Usage Tips](#usage-tips)
      * [Performance Optimization](#performance-optimization)
      * [Using with Sticky Prompts](#using-with-sticky-prompts)
* [fidget.nvim](#fidgetnvim)
* [Model Context Protocol (MCP)](#model-context-protocol-mcp)
* [heirline.nvim](#heirlinenvim)

<!-- mtoc-end -->

# General Tips

## Lazy Loading
When you call VectorCode APIs or integration functions as a part of another 
plugin's configuration, it's important to make sure that VectorCode is loaded
BEFORE the plugin you're trying to use. 

For example, in [lazy.nvim](https://github.com/folke/lazy.nvim), it's not
sufficient to simply add VectorCode as a dependency. You'd also wrap the `opts`
table in a function:
```lua
{
  "olimorris/codecompanion.nvim",
  opts = function()
    return your_opts_here
  end
}
```
If you pass a table, instead of a function, as the value for the `opts` key,
neovim will try to load the VectorCode components immediately on startup 
(potentially even before the plugin is added to the 
[`rtp`](https://neovim.io/doc/user/options.html#'runtimepath')).

# [milanglacier/minuet-ai.nvim](https://github.com/milanglacier/minuet-ai.nvim)

It's recommended to use the 
[aysnc caching API](https://github.com/Davidyz/VectorCode/blob/main/docs/neovim.md#cached-asynchronous-api) 
with minuet-ai because this helps reduce unnecessary query calls. 
The buffer usually doesn't change very significantly, between edits/keystrokes,
so there's no point to retrieving for every completion requests.

See 
[minuet-ai documentation](https://github.com/milanglacier/minuet-ai.nvim/blob/main/recipes.md#integration-with-vectorcode) 
and 
[Prompt Gallery](https://github.com/Davidyz/VectorCode/wiki/Prompt-Gallery) for
instructions to modify the prompts to use VectorCode context for completion.

# [olimorris/codecompanion.nvim](https://github.com/olimorris/codecompanion.nvim)

[![asciicast](https://asciinema.org/a/8WP8QJHNAR9lEllZSSx3poLPD.svg)](https://asciinema.org/a/8WP8QJHNAR9lEllZSSx3poLPD?t=3)

The following requires VectorCode 0.7+ and a recent version of CodeCompanion.nvim.

The CodeCompanion extension will register the following 5 tools:
- `@vectorcode_ls`: an equivalent of `vectorcode ls` command;
- `@vectorcode_query`: an equivalent of `vectorcode query` command;
- `@vectorcode_vectorise`: an equivalent of `vectorcode vectorise` command;
- `@vectorcode_files_ls`: an equivalent of `vectorcode files ls` command;
- `@vectorcode_files_rm`: an equivalent of `vectorcode files rm` command.

By default, it'll also create a tool group called `@vectorcode_toolbox`, which
contains the `vectorcode_ls`, `vectorcode_query` and `vectorcode_vectorise`
tools. You can customise the members of this toolbox by the `include_in_toolbox`
option explained below.

```lua
---@module "vectorcode"
opts = {
  extensions = {
    vectorcode = {
      ---@type VectorCode.CodeCompanion.ExtensionOpts
      opts = { 
        tool_group = {
          -- this will register a tool group called `@vectorcode_toolbox` that contains all 3 tools
          enabled = true,
          -- a list of extra tools that you want to include in `@vectorcode_toolbox`.
          -- if you use @vectorcode_vectorise, it'll be very handy to include
          -- `file_search` here.
          extras = {}, 
          collapse = false, -- whether the individual tools should be shown in the chat
        },
        tool_opts = {
          ---@type VectorCode.CodeCompanion.ToolOpts
          ["*"] = {},
          ---@type VectorCode.CodeCompanion.LsToolOpts
          ls = {},
          ---@type VectorCode.CodeCompanion.VectoriseToolOpts
          vectorise = {},
          ---@type VectorCode.CodeCompanion.QueryToolOpts
          query = {
            max_num = { chunk = -1, document = -1 },
            default_num = { chunk = 50, document = 10 },
            include_stderr = false,
            use_lsp = false,
            no_duplicate = true,
            chunk_mode = false,
            ---@type VectorCode.CodeCompanion.SummariseOpts
            summarise = {
              ---@type boolean|(fun(chat: CodeCompanion.Chat, results: VectorCode.QueryResult[]):boolean)|nil
              enabled = false,
              adapter = nil,
              query_augmented = true,
            }
          },
          files_ls = {},
          files_rm = {}
        } 
      },
    },
  }
}
```

The following are the common options that all tools supports:

- `use_lsp`: whether to use the LSP backend to run the queries. Using LSP
  provides some insignificant performance boost and a nice notification pop-up
  if you're using [fidget.nvim](https://github.com/j-hui/fidget.nvim). Default:
  `true` if `async_backend` is set to `"lsp"` in `setup()`. Otherwise, it'll be 
  `false`;
- `requires_approval`: whether CodeCompanion.nvim asks for your approval before
  executing the tool call. Default: `false` for `ls` and `query`; `true` for
  `vectorise`;
- `include_in_toolbox`: whether this tool should be included in
  `vectorcode_toolbox`. Default: `true` for `query`, `vectorise` and `ls`,
  `false` for `files_*`.

In the `tool_opts` table, you may either configure these common options
individually, or use the `["*"]` key to specify the default settings for all
tools. If you've set both the default settings (via `["*"]`) and the individual
settings for a tool, the individual settings take precedence.

The `query` tool contains the following extra config options:
- `chunk_mode`: boolean, whether the VectorCode backend should return chunks or
  full documents. Default: `false`;
- `max_num` and `default_num`: If they're set to integers, they represent the
  default and maximum allowed number of results returned by VectorCode
  (regardless of  document or chunk mode). They can also be set to tables with 2
  keys: `document` and `chunk`. In this case, their values would be used for the
  corresponding mode. You may ask the LLM to request a different number of
  chunks or documents, but they'll be capped by the values in `max_num`.
  Default: See the sample snippet above. Negative values for `max_num` means 
  unlimited.
- `no_duplicate`: boolean, whether the query calls should attempt to exclude files 
  that has been retrieved and provided in the previous turns of the current chat. 
  This helps saving tokens and increase the chance of retrieving the correct files 
  when the previous retrievals fail to do so. Default: `true`.
- `summarise`: optional summarisation for the retrieval results. This is a table
  with the following keys:
  - `enabled`: This can either be a boolean that toggles summarisation on/off
    completely, or a function that accepts the `CodeCompanion.Chat` object and
    the raw query results as the 2 paramters and returns a boolean. When it's
    the later, it'll be evaluated for every tool call. This allows you to write
    some custom logic to dynamically turn summarisation on and off. _When the
    summarisation is enabled, but you find the summaries not informative enough, 
    you can tell the LLM to disable the summarisation during the chat so that it
    sees the raw information_;
  - `adapter`: See [CodeCompanion documentation](https://codecompanion.olimorris.dev/configuration/adapters.html#configuring-adapters).
    When not provided, it'll use the chat adapter;
  - `system_prompt`: When set to a string, this will be used as the system
    prompt for the summarisation model. When set to a function, it'll be called
    with the default system prompt as the only parameter, and it should return
    a string that will be used as a system prompt. This allows you to
    append/prepend things to the default system prompt;
  - `query_augmented`: boolean, whether the system prompt should contain the
    query so that when the LLM decide what information to include, it _may_ be
    able to avoid omitting stuff related to query.

# [nvim-lualine/lualine.nvim](https://github.com/nvim-lualine/lualine.nvim)
A `lualine` component that shows the status of the async job and the number of
cached retrieval results.
```lua 
tabline = {
  lualine_y = {
    require("vectorcode.integrations").lualine(opts)
  }
}
```
`opts` is a table with the following configuration option:
- `show_job_count`: boolean, whether to show the number of running jobs for the
  buffer. Default: `false`.

This will, however, start VectorCode when lualine starts (which usually means
when neovim starts). If this bothers you, you can use the following
snippet:
```lua
tabline = {
  lualine_y = {
    {
      function()
        return require("vectorcode.integrations").lualine(opts)[1]()
      end,
      cond = function()
        if package.loaded["vectorcode"] == nil then
          return false
        else
          return require("vectorcode.integrations").lualine(opts).cond()
        end
      end,
    },
  }
}
```
This will further delay the loading of VectorCode to the moment you (or one of
your plugins that actually retrieves context from VectorCode) load VectorCode.

# [CopilotC-Nvim/CopilotChat.nvim](https://github.com/CopilotC-Nvim/CopilotChat.nvim)

[CopilotC-Nvim/CopilotChat.nvim](https://github.com/CopilotC-Nvim/CopilotChat.nvim) is a Neovim plugin that provides an interface to GitHub Copilot Chat. VectorCode integration enriches the conversations by providing relevant repository context.

#### Setup

VectorCode offers a dedicated integration with CopilotChat.nvim that provides contextual information about your codebase to enhance Copilot's responses. Add this to your CopilotChat configuration:

```lua
local vectorcode_ctx = require('vectorcode.integrations.copilotchat').make_context_provider({
  prompt_header = "Here are relevant files from the repository:", -- Customize header text
  prompt_footer = "\nConsider this context when answering:", -- Customize footer text
  skip_empty = true, -- Skip adding context when no files are retrieved
})

require('CopilotChat').setup({
  -- Your other CopilotChat options...

  contexts = {
    -- Add the VectorCode context provider
    vectorcode = vectorcode_ctx,
  },

  -- Enable VectorCode context in your prompts
  prompts = {
    Explain = {
      prompt = "Explain the following code in detail:\n$input",
      context = {"selection", "vectorcode"}, -- Add vectorcode to the context
    },
    -- Other prompts...
  }
})
```

#### Configuration Options

The `make_context_provider` function accepts these options:

- `prompt_header`: Text that appears before the code context (default: "The following are relevant files from the repository. Use them as extra context for helping with code completion and understanding:")
- `prompt_footer`: Text that appears after the code context (default: "\nExplain and provide a strategy with examples about: \n")
- `skip_empty`: Whether to skip adding context when no files are retrieved (default: true)
- `format_file`: A function that formats each retrieved file (takes a file result object and returns formatted string)

#### Usage Tips

1. Register your buffers with VectorCode (`:VectorCode register`) to enable context fetching
2. Create different prompt templates with or without VectorCode context depending on your needs
3. For large codebases, consider adjusting the number of retrieved documents using `n_query` when registering buffers

#### Performance Optimization

The integration includes caching to avoid sending duplicate context to the LLM, which helps reduce token usage when asking multiple questions about the same codebase.

#### Using with Sticky Prompts

You can configure VectorCode to be part of your sticky prompts, ensuring every conversation includes relevant codebase context automatically:

```lua
require('CopilotChat').setup({
  -- Your other CopilotChat options...

  sticky = {
    "Using the model $claude-3.7-sonnet-thought",
    "#vectorcode", -- Automatically includes repository context in every conversation
  },
})
```

This configuration will include both the model specification and repository context in every conversation with CopilotChat.

---

# [fidget.nvim](https://github.com/j-hui/fidget.nvim)

If you're using 
[LSP
mode](https://github.com/Davidyz/VectorCode/blob/main/docs/cli.md#lsp-mode), 
there will be a notification when there's a pending request for queries. As long
as the LSP backend is working, no special configuration is needed for this.

# Model Context Protocol (MCP)

The Python package contains an optional `mcp` dependency group. After installing
this, you can use the MCP server with any MCP client. For example, to use it
with [mcphub.nvim](https://github.com/ravitemer/mcphub.nvim), simply add this
server in the JSON config:
```json
{
  "mcpServers": {
    "vectorcode-mcp-server": {
      "command": "vectorcode-mcp-server",
      "args": []
    }
  }
}
```

# [heirline.nvim](https://github.com/rebelot/heirline.nvim)

A heirline component is available as:
```lua
local vectorcode_component = require("vectorcode.integrations").heirline({ 
  show_job_count = true,
  component_opts = {
    -- put other field of the components here.
    -- they'll be merged into the final component.
  },
})
```

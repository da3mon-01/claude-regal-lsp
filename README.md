# Regal LSP Claude Plugin

A Claude plugin that integrates [Regal](https://www.openpolicyagent.org/projects/regal) as a Language Server Protocol (LSP) server for enhanced Rego code analysis and development experience.

## Overview

This plugin brings Regal's powerful linting and analysis capabilities directly into Claude's code editing environment. Regal is a static analysis tool for Rego, the policy language of the Open Policy Agent (OPA), providing real-time feedback on code quality, best practices, and potential issues.

## Features

- **Real-time Rego analysis**: Get instant feedback on your Rego code as you type
- **Linting and validation**: Comprehensive rule checking based on Regal's extensive rule set
- **Code quality insights**: Identify potential improvements and best practices
- **Seamless integration**: Works automatically with `.rego` files

## Prerequisites

Before using this plugin, you need to have Regal installed on your system.

### Installing Regal

For detailed installation instructions, visit the official Regal project page: 
https://www.openpolicyagent.org/projects/regal

**Quick installation options:**

**Using Homebrew (macOS):**
```bash
brew install regal
```

Verify the installation:
```bash
regal version
```

## Installation

1. Clone this repository
2. Ensure Regal is installed and accessible in your PATH
3. The plugin will automatically detect and use Regal when working with `.rego` files

## Testing the Plugin Locally

For information on how to test Claude plugins locally during development, refer to the official documentation:
https://code.claude.com/docs/en/plugins#add-lsp-servers-to-your-plugin

`claude --plugin-dir <path-to-this-directory>`


## Usage

Once installed and configured:

1. Open any `.rego` file in Claude
2. The plugin will automatically start the Regal LSP server
3. You'll receive real-time analysis, linting, and suggestions as you code
4. Hover over code elements for detailed information
5. View problems and suggestions in the appropriate panels

## Project Structure

```
claude-regal-lsp/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata and configuration
├── .lsp.json               # LSP server configuration
└── README.md               # This file
```

> Note: I am not fully sure the LSP has other commands im missing for my local testing worked fine

## Contributing

Take it, copy it, i dont care :)

## License

MIT

## Author

Gabor Schaffer

## Related Links

- [Regal Project](https://www.openpolicyagent.org/projects/regal)
- [Open Policy Agent](https://www.openpolicyagent.org/)
- [Rego Language](https://www.openpolicyagent.org/docs/latest/policy-language/)
- [Claude Plugin Documentation](https://code.claude.com/docs/en/plugins)
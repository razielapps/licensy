# Licensy 📄

A powerful command-line tool for generating open-source license files with customizable information. Quickly add proper licensing to your projects with a single command.

## Features

- 🚀 **Instant Generation** - Create license files in seconds
- 📚 **10+ License Types** - All popular open-source licenses
- 🔧 **Fully Customizable** - Add your name, project name, and year
- 🛡️ **Safe Operations** - Prevents accidental overwrites
- 📋 **Smart Defaults** - Uses current directory name as project name
- 🎯 **User-Friendly** - Clear output and helpful summaries

## Supported Licenses

| License | Type | Description |
|---------|------|-------------|
| `MIT` | Permissive | Most permissive, allows commercial use |
| `APACHE-2.0` | Permissive | Includes patent protection |
| `GPL-3.0` | Copyleft | Requires source code disclosure |
| `BSD-3` | Permissive | With attribution requirement |
| `BSD-2` | Permissive | Simplified BSD license |
| `LGPL-3.0` | Weak Copyleft | For libraries |
| `MPL-2.0` | File-level Copyleft | Middle ground option |
| `AGPL-3.0` | Strong Copyleft | For network services |
| `UNLICENSE` | Public Domain | No restrictions |
| `CC0-1.0` | Public Domain | Creative Commons dedication |

## Installation

### Option 1: Direct Download (Recommended)
```bash
# Download the script
curl -L -o licensy https://raw.githubusercontent.com/yourusername/licensy/main/licensy.py

# Make it executable
chmod +x licensy

# Move to your PATH (optional)
sudo mv licensy /usr/local/bin/
```

### Option 2: Clone Repository
```bash
git clone https://github.com/yourusername/licensy.git
cd licensy
chmod +x licensy.py

# Create alias or symlink
ln -s $(pwd)/licensy.py /usr/local/bin/licensy
```

### Option 3: Python Package (Coming Soon)
```bash
pip install licensy
```

## Usage

### Basic Commands
```bash
# Generate an MIT license
licensy -n "John Doe" -t MIT

# Generate Apache 2.0 license
licensy --name "Jane Smith" --type APACHE-2.0

# Generate with project name
licensy -n "Alice Johnson" -t GPL-3.0 -p "MyAwesomeProject"

# List all available licenses
licensy --list
```

### Advanced Usage
```bash
# Custom output filename
licensy -n "Bob Wilson" -t BSD-3 -o LICENSE.txt

# Force overwrite existing file
licensy -n "Carol Davis" -t MIT -f

# Use current directory as project name (default)
cd my-project
licensy -n "Developer Name" -t MIT

# Check version
licensy --version
```

### Command Line Options
```
-n, --name      Full name for copyright (required)
-t, --type      License type (required)
-p, --project   Project name (default: current directory)
-o, --output    Output filename (default: LICENSE)
-f, --force     Overwrite existing file
-l, --list      List available licenses
-v, --version   Show version
-h, --help      Show help message
```

## Examples

### Example 1: Quick MIT License
```bash
cd my-new-project
licensy -n "Alex Taylor" -t MIT
```
Outputs `LICENSE` file with:
- Current year: 2024
- Copyright holder: Alex Taylor
- Project name: my-new-project

### Example 2: Apache License for Team Project
```bash
licensy -n "Open Source Team" -t APACHE-2.0 -p "SuperLibrary"
```

### Example 3: GPL for Commercial Project
```bash
licensy -n "TechCorp Inc." -t GPL-3.0 -p "EnterpriseApp" -o COPYING
```

## Integration

### With Project Setup Scripts
```bash
#!/bin/bash
# setup.sh

echo "Setting up new project..."

read -p "Your name: " name
read -p "Project name: " project
read -p "License type (MIT/APACHE-2.0/GPL-3.0): " license

# Generate license
licensy -n "$name" -t "${license:-MIT}" -p "$project" -f

# Create other files
echo "# $project" > README.md
echo "Project created with $license license!"
```

### In CI/CD Pipelines
```yaml
# .github/workflows/license.yml
name: Generate License

on:
  workflow_dispatch:
    inputs:
      name:
        description: 'Copyright holder name'
        required: true
      license:
        description: 'License type'
        default: 'MIT'

jobs:
  generate-license:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Download licensy
        run: |
          curl -L -o licensy.py https://raw.githubusercontent.com/yourusername/licensy/main/licensy.py
          chmod +x licensy.py
          
      - name: Generate license
        run: python licensy.py -n "${{ github.event.inputs.name }}" -t "${{ github.event.inputs.license }}"
        
      - name: Commit license
        run: |
          git config --local user.email "action@github.com"
          git config --local user.name "GitHub Action"
          git add LICENSE
          git commit -m "Add ${{ github.event.inputs.license }} license"
          git push
```

## Common Use Cases

### 1. Starting a New Open Source Project
```bash
mkdir my-project && cd my-project
git init
licensy -n "Your Name" -t MIT
echo "# My Project" > README.md
git add .
git commit -m "Initial commit with MIT license"
```

### 2. Changing License for Existing Project
```bash
# Backup old license
cp LICENSE LICENSE.backup

# Generate new license
licensy -n "Copyright Holder" -t APACHE-2.0 -f

# Update documentation
echo "License changed from MIT to Apache 2.0" >> CHANGELOG.md
```

### 3. Batch Processing Multiple Projects
```bash
for dir in project1 project2 project3; do
  if [ -d "$dir" ]; then
    echo "Processing $dir..."
    (cd "$dir" && licensy -n "Organization Name" -t MIT -f)
  fi
done
```

## Output Example

When you run:
```bash
licensy -n "Sarah Connor" -t MIT -p "TerminatorDB"
```

You'll see:
```
✓ Successfully generated MIT license
  Saved to: /path/to/project/LICENSE
  Copyright holder: Sarah Connor
  Year: 2024
  Project: TerminatorDB

Quick summary:
  - Permissive: Allows any use with attribution
```

And the generated `LICENSE` file will contain:
```text
MIT License

Copyright (c) 2024 Sarah Connor

Permission is hereby granted, free of charge, to any person obtaining a copy
...
```

## Requirements

- Python 3.6 or higher
- No external dependencies

## Why Use Licensy?

### For Developers
- ⚡ **Save Time** - No more copying license templates manually
- ✅ **Ensure Accuracy** - Correct license texts with proper placeholders
- 🔄 **Stay Consistent** - Uniform licensing across all projects
- 📊 **Make Informed Choices** - Quick summaries help choose the right license

### For Teams
- 👥 **Standardize** - Everyone uses the same tool
- 📝 **Document** - Automatic copyright year and name insertion
- 🔍 **Compliance** - Proper license texts for legal requirements

### For Organizations
- 🏢 **Policy Enforcement** - Ensure proper licensing from day one
- 📈 **Scalable** - Easy to integrate into CI/CD pipelines
- 🔒 **Reliable** - No external dependencies or network calls

## Contributing

Contributions are welcome! Here's how you can help:

1. **Report Bugs** - Open an issue with detailed information
2. **Suggest Features** - Share your ideas for improvements
3. **Submit Pull Requests** - Implement new features or fix bugs

### Development Setup
```bash
git clone https://github.com/yourusername/licensy.git
cd licensy

# Run tests
python -m doctest licensy.py
python -m py_compile licensy.py

# Test with different licenses
./licensy.py -n "Test User" -t MIT -o test.MIT
./licensy.py -n "Test User" -t APACHE-2.0 -o test.APACHE
```

## License

Licensy itself is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

- 📖 **Documentation**: This README
- 🐛 **Issues**: [GitHub Issues](https://github.com/yourusername/licensy/issues)
- 💡 **Questions**: Open a discussion on GitHub

## Acknowledgments

- All open source projects whose licenses inspired this tool
- The OSI for maintaining license standards
- Contributors and users who help improve Licensy

## Roadmap

- [ ] Add more license types (ISC, Artistic 2.0, etc.)
- [ ] Interactive mode with license comparison
- [ ] Package for package managers (pip, brew, apt)
- [ ] GUI interface
- [ ] License compatibility checker
- [ ] SPDX identifier support

---

**Made with ❤️  by Conscience Ekhomwandolor for the open source community**

*Quickly license your projects, focus on building great software!*

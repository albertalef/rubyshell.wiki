# RubyShell

**The Rubyist way to write shell scripts.**

RubyShell is a Ruby gem that allows shell commands to be called as natural Ruby methods. Instead of concatenating strings and escaping arguments, you write readable Ruby code that seamlessly integrates with shell commands.

```ruby
sh do
  cd "/var/log" do
    cat("syslog").lines.first(10).each { |line| puts line }
  end
end
```

## Why RubyShell?

- **Readable syntax** - Shell commands become Ruby methods with proper argument handling
- **Error handling** - Real exceptions instead of silent failures
- **Ruby integration** - Use `.map`, `.select`, `.each` on command output
- **Argument parsing** - Hash options become flags automatically (`all: true` → `--all`)
- **Output parsing** - Automatic JSON, YAML, and CSV parsing with `_parse`
- **Scoped directories** - `cd` with blocks that auto-restore the working directory

## Pages

### Getting Started
- [Installation](Installation.md) - How to install and require RubyShell
- [Basic Usage](Basic-Usage.md) - Core concepts and first steps

### Core Features
- [Arguments and Options](Arguments-and-Options.md) - Flags, options, and argument handling
- [Command Chaining](Command-Chaining.md) - Pipes, redirects, and building pipelines
- [Error Handling](Error-Handling.md) - Working with CommandError exceptions

### Reference
- [Overwritten Methods](Overwritten-Methods.md) - Special behavior for `cd`, `ls`, and `clear`
- [Debugging](Debugging.md) - Debug mode and logging

### Extras
- [Snippets](Snippets.md) - Zsh plugin for terminal integration
- [Examples](Examples.md) - Real-world usage examples

### Roadmap
- [Next Steps](Next-Steps.md) - Planned features and improvements

## Quick Example

```ruby
require 'rubyshell'

sh do
  # Git workflow with error handling
  begin
    git("pull", rebase: true)
    rake("spec")
    git("push")
  rescue RubyShell::CommandError => e
    puts "Failed: #{e.stderr}"
  end
end
```

## Links

- [GitHub Repository](https://github.com/albertalef/rubyshell)
- [RubyGems](https://rubygems.org/gems/rubyshell)

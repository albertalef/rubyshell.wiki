# Installation

## Using Bundler (recommended)

Add RubyShell to your Gemfile:

```ruby
gem 'rubyshell'
```

Then run:

```bash
bundle install
```

Or add it directly with:

```bash
bundle add rubyshell
```

## Direct Installation

```bash
gem install rubyshell
```

## Requiring the Gem

```ruby
require 'rubyshell'
```

This extends `Kernel` with the `sh` method, making it available everywhere in your Ruby code.

## Verifying Installation

```ruby
require 'rubyshell'

sh do
  puts pwd
end
```

If you see your current directory printed, RubyShell is working correctly.

---

**Next:** [Basic Usage](Basic-Usage.md)

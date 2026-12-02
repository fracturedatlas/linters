---
status: active
summary: Pending decision — where custom RuboCop cops live, given this repo is public and the shared tooling gem is private; stricter one-definition-per-file cop waiting on it.
---

# Custom cops home — pending decision

## Context

The stock `Style/OneClassPerFile` cop (enabled in `.rubocop.yml` this session) only
counts **top-level** class/module definitions — its docs explicitly bless nesting:

```ruby
module Foo
  class Bar
  end

  class Baz
  end
end
```

We want that to **error**: agents generate it and it breaks Zeitwerk (nested
constants must live in their own path-matched file). No stock cop flags nested
definitions, so this needs a custom cop: offense when a file defines more than one
class/module anywhere, nested or not. Allowlist param for exceptions; consider
excluding spec/test like the stock cop's default.

## The blocker

Custom cops must reach each app as a bundled gem — `require:` in a URL-inherited
config resolves through RubyGems, and URL inheritance only ships YAML. The shared
tooling gem that currently carries custom cops is private; this repo is public.
Putting the cop in the private gem conflicts with the public-source-of-truth
convention.

## Options

1. **Gemify this repo (recommended)** — add a gemspec + lib entry point; apps add a
   git-ref gem alongside their existing git-ref gems. Cops and config stay in one
   public repo, no new repo to maintain. `.rubocop.yml`'s `require` switches to the
   new gem name.
2. **New tiny public cops gem** — cops-only gem; this repo stays a pure config repo.
   Cleanest separation, but a second repo to version and bump.

## Related note

The stock cop block added this session stays useful regardless (catches flat
multi-top-level files). If the custom cop counts all definitions, remove the stock
block to avoid double offenses; if it only flags nested ones, keep both.

# bundle

## English introduction

> Dependency manager for the Ruby programming language.
> More information: <https://bundler.io/man/bundle.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install all gems defined in the `Gemfile` expected in the working directory:

`bundle install`

- EN (no matching Chinese example): Execute a command in the context of the current bundle:

`bundle exec {{command}} {{arguments}}`

- EN (no matching Chinese example): Update all gems by the rules defined in the `Gemfile` and regenerate `Gemfile.lock`:

`bundle update`

- EN (no matching Chinese example): Update one or more specific gem(s) defined in the `Gemfile`:

`bundle update {{gem_name}} {{gem_name}}`

- EN (no matching Chinese example): Update one or more specific gems(s) defined in the `Gemfile` but only to the next patch version:

`bundle update --patch {{gem_name}} {{gem_name}}`

- EN (no matching Chinese example): Update all gems within the given group in the `Gemfile`:

`bundle update --group {{development}}`

- EN (no matching Chinese example): List installed gems in the `Gemfile` with newer versions available:

`bundle outdated`

- EN (no matching Chinese example): Create a new gem skeleton:

`bundle gem {{gem_name}}`

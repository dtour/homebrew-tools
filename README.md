# Dtour Homebrew Tools

## CLI for YNAB

A Python CLI for YNAB budgets, categorization, targets, and spending reports.
Supports macOS 14 or later on Apple Silicon and Intel.

```sh
brew install dtour/tools/cli-for-ynab
ynab --help
ynab guide
```

To upgrade:

```sh
brew update
brew upgrade dtour/tools/cli-for-ynab
```

For a Brewfile:

```ruby
tap "dtour/tools"
brew "dtour/tools/cli-for-ynab"
```

Source, usage, and issues: [dtour/cli-for-ynab](https://github.com/dtour/cli-for-ynab).
Release procedure: [maintenance guide](https://github.com/dtour/cli-for-ynab/blob/main/docs/maintenance.md).

The formula is generated from the application's release wheel and lockfile.
Update it from a published release's `cli-for-ynab.rb` asset. CI installs and tests
the checked-out formula on Apple Silicon and Intel; releases and tap updates are
maintainer-controlled. This is an independent project without YNAB affiliation.

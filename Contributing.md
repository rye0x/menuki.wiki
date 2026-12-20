# Contributing

Thanks for helping. The full developer guide is [docs/DEVELOPMENT.md](https://github.com/rye0x/menuki/blob/main/docs/DEVELOPMENT.md).

## Build and run

You need macOS 14 or later on Apple silicon and the Xcode Command Line Tools (`xcode-select --install`). There are no third-party dependencies.

```sh
git clone https://github.com/rye0x/menuki.git
cd menuki
./scripts/build.sh                       # builds build/Menuki.app
open -n build/Menuki.app --args --demo   # sample data, no Keychain, no network
```

Demo mode never reads your logins or sends requests, so it can run next to your installed copy.

## Tests

```sh
./scripts/test.sh                    # every test
./scripts/test.sh --filter Pricing   # one suite
```

Expected values come from outside the code under test, edge cases and failure paths are covered, and a test is never weakened to make it pass.

## Adding an AI tool

The steps are in [Adding a provider](https://github.com/rye0x/menuki/blob/main/docs/DEVELOPMENT.md#adding-a-provider). Before starting, check [#17](https://github.com/rye0x/menuki/issues/17) and [#18](https://github.com/rye0x/menuki/issues/18): a tool can only be added if its usage can be read from what's already on the Mac.

## Pull requests

Open a pull request against `main`. CI runs the tests, builds the app and packages the DMG, which you can download from the run's page to try the change.

## Reporting bugs

[Open an issue](https://github.com/rye0x/menuki/issues) with what Menuki shows, your macOS version and the steps to reproduce it.

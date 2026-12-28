# homebrew-local

Homebrew tap for [`mailtrap-local`](https://github.com/mailtrap/mailtrap-local), a single-binary local email sandbox + catcher for individual developers.

## Install

`mailtrap-local` is in [homebrew-core](https://formulae.brew.sh/formula/mailtrap-local), so most people don't need this tap:

```sh
brew install mailtrap-local
```

Use this tap if you want a prebuilt binary on an Intel Mac or an older macOS version, where Homebrew would otherwise build from source. Install it by its full name, because the short name installs the homebrew-core version:

```sh
brew install mailtrap/local/mailtrap-local
```

After install, run as a background service:

```sh
brew services start mailtrap-local
```

If you installed from this tap, use the full name here too: `brew services start mailtrap/local/mailtrap-local`.

Then open <http://127.0.0.1:3550> for the inbox and point your app's SMTP client at `127.0.0.1:3535`.

### Switching between homebrew-core and this tap

Only one of the two can be installed at a time. To switch, first run `brew services stop mailtrap-local` if it runs as a service, then `brew uninstall mailtrap-local`. Your caught mail is kept.

## How this tap is updated

Every tagged release of `mailtrap-local` rewrites `Formula/mailtrap-local.rb` from the `.goreleaser.yaml` `brews:` block in the upstream repo. The `url` (pointing to a GitHub Release tarball) and `sha256` are filled in automatically. Don't edit `Formula/mailtrap-local.rb` by hand — your changes will be clobbered on the next release.

## License

MIT.

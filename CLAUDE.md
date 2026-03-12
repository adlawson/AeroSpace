# adlawson/AeroSpace

A fork of `nikitabobko/AeroSpace` (`upstream`). `origin/main` is upstream
plus a short stack of `patch(adlawson): ...` commits.

Ask before force-pushing, publishing a release or pushing the Homebrew tap.

## Rebasing onto upstream

Rebase onto `upstream/main` by default. Use a release tag only when asked to.

```sh
git fetch upstream --tags
git branch backup-main-pre-<date> main
git rebase upstream/main            # or v<version>-Beta: tags have no `upstream/` prefix
git range-diff <old-base>..origin/main <new-base>..main
```

- The range-diff should show every patch surviving with the same intent.
- `script/publish-release.sh`: the fork does no site publishing. Do not restore
  upstream's `./script/publish-site.sh` call, which pushes to upstream's repo.
- Run the tests before pushing. The push rewrites history, so use
  `git push --force-with-lease=main:<old-origin-sha> origin main`.

## Environment

Ruby comes from the Nix dev shell (`.envrc`). Before building or releasing:

```sh
unset RUBYLIB GEM_PATH    # otherwise Bundler is older than Gemfile.lock wants
export JAVA_HOME=/opt/homebrew/opt/openjdk/libexec/openjdk.jdk/Contents/Home
export PATH="/opt/homebrew/opt/openjdk/bin:$PATH"
```

Swift is pinned exactly by `SWIFT_TOOLCHAIN_VERSION` in `versions.sh`
(`generate.sh` writes `.swift-version` from it). Run `swiftly install` in the repo
to get that version. `swiftly update` may move past the pin, which does not satisfy it.

## Testing

```sh
./test.sh
```

It builds, tests, lints, regenerates files and then fails if tracked files have
uncommitted changes, so commit first. `swift build` alone is not enough.

## Building and installing locally

```sh
./build-release.sh --build-version "0.0.0-adlawson" &&
    ./install-from-sources.sh --dont-rebuild
```

Set up the environment above first. This installs the `aerospace-dev` cask.

It uninstalls the `aerospace` cask. Restart AeroSpace.app afterwards, then check that
the client and server versions from `aerospace --version` match.

## Releasing

Versions are `YYYYMMDD-adlawson`, tagged `v<version>`. The tap is
`adlawson/homebrew-tap`, cloned at `~/projects/adlawson/homebrew-tap`.

1. Push `main`.
2. Run the release script. It tests, builds, pushes the tag, then waits for Enter.

   ```sh
   ./script/publish-release.sh --build-version <version> \
       --cask-git-repo-path ~/projects/adlawson/homebrew-tap
   ```

3. While it waits, create the release. Always pass `-R`, so `gh` cannot target upstream.

   ```sh
   gh release create v<version> .release/AeroSpace-v<version>.zip \
       -R adlawson/AeroSpace --verify-tag --prerelease --title v<version> --notes-file <notes>
   ```

4. Press Enter. The script updates the tap's `Casks/aerospace.rb` and keeps the
   previous version as `Casks/aerospace@<date>.rb`.
5. In the tap, commit both cask files as `Add aerospace 'v<version>'` and push.
   Leave the untracked `pin.sh` alone.

When running without a terminal, hold stdin open until the release exists:

```sh
(while [ ! -e <go-file> ]; do sleep 2; done; echo) | ./script/publish-release.sh ...
```

### Release notes

One line per patch, newest first, then the upstream base:

```markdown
- [`<sha>`](https://github.com/adlawson/AeroSpace/commit/<sha>) `patch(adlawson): <subject>`
- [`<sha>`](https://github.com/adlawson/AeroSpace/commit/<sha>) `base(upstream)`

**Full Changelog**: https://github.com/adlawson/AeroSpace/commits/v<version>
```

When the base is a release tag, use `base(upstream/tags/v<version>-Beta)` instead.

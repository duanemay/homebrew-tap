# Duane's Homebrew Tap

A [Homebrew](https://brew.sh) [tap](https://docs.brew.sh/Taps) for duanemay's command-line tools.
Each one is built and published here by [GoReleaser](https://goreleaser.com) when its project makes a release.

## What you can install

| Tool | What it does | Install |
|---|---|---|
| [chatgpt-cli](https://github.com/duanemay/chatgpt-cli) | Chat with ChatGPT, make images and speech, transcribe audio, from the terminal | `brew install duanemay/tap/chatgpt-cli` |
| [hr](https://github.com/duanemay/humanReadable) | Turn numbers in text into human-readable sizes: `ls -l \| hr -c 5` shows 1.5K instead of 1536 | `brew install duanemay/tap/hr` |
| [logmerge](https://github.com/duanemay/logmerge) | Merge log files into one stream, ordered by the timestamp on each line; finds each file's date format by itself | `brew install duanemay/tap/logmerge` |

All three run on macOS with Apple Silicon and on Linux (amd64 and arm64).

## Usage

Install any tool by its full name, as in the table. Homebrew adds the tap the first time.

Or add the tap once and use the short names:

```sh
brew tap duanemay/tap
brew install chatgpt-cli logmerge duanemay/tap/hr
```

**hr needs the full name** (`duanemay/tap/hr`): Homebrew's own catalog has an unrelated `hr`
that draws a line across the terminal, and the short name installs that one.

Update with `brew upgrade`. Remove with `brew uninstall <tool>`.

## Notes

- The tools are casks with unsigned binaries. On macOS the install clears the quarantine flag,
  so they run without a Gatekeeper prompt.
- Don't edit the files in `Casks/` by hand: each release overwrites them.

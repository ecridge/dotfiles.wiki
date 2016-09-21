**Note: Karabiner, Seil, and GPGMail do not yet work with macOS 10.12 Sierra**

## Resources

- Droid Sans Mono font (for Terminal)
- Dotfiles (<https://github.com/joecridge/dotfiles>)
- Terminal profiles (`~/resources/macOS/*.terminal`)
- Colour palettes (`~/resources/macOS/*.{clr,afpalette}`)

## Applications

### App Store

- Xcode (for Homebrew)
- Dash 3
- Affinity Designer (and Affinity Photo)

### Download

- [Chrome](https://www.google.co.uk/chrome/browser/desktop/index.html)
- [Sophos Home](https://home.sophos.com/)
- [GPG Suite](https://gpgtools.org/)
- [Homebrew](http://brew.sh/)
- [Microsoft Office](https://www.office.com/)
- [MATLAB](https://uk.mathworks.com/products/matlab/),
  [Mathematica](https://www.wolfram.com/mathematica/)

### Homebrew

- GNU toolchain (<https://gist.github.com/xuhdev/8b1b16fb802f6870729038ce3789568f>)
- Karabiner, Seil
- asciinema, cowsay, dos2unix, lesspipe, node, par, rbenv, the\_silver\_searcher,
  tree
- bashate, vint, yamllint

### Ruby

Start with `rbenv install` to install a Ruby version, then use `gem install`
for individual gems.

- lolcat
- pry
- rubocop, scss_lint

### Node

- jsonlint
- tslint, typescript

## Other Configuration

- Synchronise `~/.ssh` and `~/.gnupg`
- Synchronise `~/Documents`, `~/Pictures/Downloaded`
- Synchronise `~/Sites` and `~/Developer`
- Copy across `~/Music/iTunes`
- Customise language and region settings
- Make sure that FileVault is set up
- Disable Caps Lock in System Preferences
- Change DevTools shortcuts for Chrome (in System Preferences)
- Add `/usr/local/bin/bash` to the top of the list of allowed shells in
  `/etc/shells`
- Change login shell to `/usr/local/bin/bash` in Users & Groups Advanced
  Options (right click on user name in list)
- Change the hostname to something shorter (e.g. `devbook`)

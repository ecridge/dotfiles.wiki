## Resources

- Droid Sans Mono for Powerline/Airline (<https://github.com/powerline/fonts>)
- Dotfiles (<https://github.com/joecridge/dotfiles>), including submodules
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
- [Docker](https://www.docker.com/docker-mac)

### Homebrew

`brew install ...`

- GNU toolchain (<https://gist.github.com/xuhdev/8b1b16fb802f6870729038ce3789568f>)
- asciinema, cowsay, cloc, cmake, dos2unix, fasd, fzf, git-lfs, imagemagick, lesspipe,
  lua, jq, node, par, postgresql, rbenv, redis, the\_silver\_searcher, tree

`brew cask install ...`

- hyper
- karabiner-elements, hammerspoon
- qlcolorcode, qlstephen, qlmarkdown

### Ruby

Start with `rbenv install ...` to install a Ruby version, then use `gem install ...`
for individual gems

- lolcat
- pry
- mdl, rubocop, scss_lint
- neovim

### Python

`pip install ...`

- awscli
- bashate
- neovim (with both pip2 and pip3)
- pygments
- vim-vint
- yamllint

### Node

`npm install ... -g`

- babel-cli, brunch, grunt-cli, gulp-cli
- mocha, nodemon, redis-cli, sails, tern
- babel-eslint, eslint, jsonlint, standard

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
- Create `~/bin`, and run `binsync` for the first time
- Fix permissions in `~`, especially within `~/.ssh`

## Reference

<img width="780" alt="Date locale" src="https://cloud.githubusercontent.com/assets/11491479/18710054/0ea0c94c-7ffb-11e6-8a6a-3e63c4384139.png">
<img width="780" alt="Time locale" src="https://cloud.githubusercontent.com/assets/11491479/18710055/0ea2774c-7ffb-11e6-811c-bd53405f6b0d.png">
<img width="780" alt="Calendar settings" src="https://cloud.githubusercontent.com/assets/11491479/18710057/0eb22638-7ffb-11e6-9796-8c945f141cea.png">
<img width="780" alt="Chrome shortcuts" src="https://cloud.githubusercontent.com/assets/11491479/18710056/0ea5beb6-7ffb-11e6-9c97-f381e3c9239e.png">

This is a modified install checklist for Ubuntu 18.04 (minimal install).

## Partition scheme

I tend to go for something like this:

```text
+-------+-----------+--------+-----------+----------------+
| Drive | Partition | Format | Size      | Mount point    |
+-------+-----------+--------+-----------+----------------+
| SSD   |         0 |   ext4 |     1 GiB | /boot          |
|       |         1 |   swap |     4 GiB |                |
|       |         2 |   ext4 | ~  50 GiB | /              | 
|       |         3 |   ext4 |         * | /home          |
+-------+-----------+--------+-----------+----------------+
| HDD   |         0 |   ntfs | ~ 100 GiB | /media/share   |
|       |         1 |   ext4 | ~ 100 GiB | /media/storage |
+-------+-----------+--------+-----------+----------------+
```

## Disk encryption

Full disk encryption in Ubuntu must be enabled _during install_, but (in 18.04, at least)
there's no option to do so if you are creating a custom partition scheme.  A compromise is
to use [eCryptfs][] to encrypt only the `/home` subtree.  Though this doesn't take advantage
of the fact that `/home` has its own partition (see [fscrypt][] for that), it is pretty damn
straightforward (since home folder encryption was a standard install option prior to 18.04)
-- see [this blog post][blog post].

Don't forget to switch on swap encryption too, otherwise anything that gets read into memory
could be leaked to unencrypted storage!

```bash
sudo ecryptfs-setup-swap
```

[eCryptfs]: https://ecryptfs.org/
[fscrypt]: https://github.com/google/fscrypt
[blog post]: https://www.linuxuprising.com/2018/04/how-to-encrypt-home-folder-in-ubuntu.html

## Firewall

The `ufw` defaults are intended to be suitable for desktop users, so you just need to turn it on:

```bash
sudo ufw enable
```

Then just add exceptions as necessary for local development servers, etc.

## Resources

- Dotfiles (<https://github.com/joecridge/dotfiles>), including submodules: see README.
- [Ligaturised mono fonts][fonts]: put them in `~/.local/share/fonts` and then run `fc-cache -rv`
  for Ubuntu to pick them up.
- Default Xsession: add it back to `/usr/share/xsessions/`.
- Jeo keymap: compile keymap from [source](https://github.com/joecridge/jeo) and save it as
  `~/.config/xkb/keymap.xkm`.
- GNOME Terminal profile:
  ```bash
  # Get UUID of default profile.
  UUID="$(gsettings get org.gnome.Terminal.ProfilesList default | sed "s/'//g")"

  # Load default profile from disk.
  dconf load "/org/gnome/terminal/legacy/profiles:/:$UUID/" < ~/resources/linux/gruvbox_dark.profile

  # Save default profile to disk.
  dconf dump "/org/gnome/terminal/legacy/profiles:/:$UUID/" > ~/resources/linux/gruvbox_dark.profile
  ```
  To get rid of the chunky header bar (which will be shown in i3):
  ```bash
  gsettings set org.gnome.Terminal.Legacy.Settings headerbar false
  ```
  This will have the effect of causing the menu bar to be shown by default instead (also in i3);
  that can be disabled in the GUI: Preferences > General > uncheck 'Show menubar by default...'

[fonts]: https://github.com/joecridge/Ligaturizer/tree/source-code-pro/output-fonts

## Applications

### Ubuntu Software

- Slack
- ~~Spotify~~ _Don’t use Snap for this! It doesn’t actually install all of Spotify’s dependencies… Use the Debian package instead (see Spotify’s site)._

### Download

- JetBrains Toolbox.  This is an AppImage (much like a .app package on macOS), so just
  stick it in e.g. `/opt/jetbrains/toolbox` and execute it as necessary.  Use it to
  install IDEA, etc.

### apt

`sudo apt install ...`

> For Ubuntu 16.04, you’ll need to add these PPAs:
> - ppa:neovim-ppa/stable
> - ppa:aacebedo/fasd

Straightforward:

- apt-transport-https, autoconf, ca-certificates, curl, software-properties-common
- awscli, cloc, dos2unix, fasd, fortunes, git, httpie,
i3, neovim, jq, par, silversearcher-ag, tree
- bpython, bpython3, python-pip, python3-pip, ruby

More involved:

```bash
# Docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"
sudo apt update
sudo apt install docker-ce
sudo usermod -aG docker $USER
sudo systemctl enable docker

# Docker compose
# (Get X.Y.Z from https://github.com/docker/compose/releases/latest)
sudo curl \
    -L https://github.com/docker/compose/releases/download/X.Y.Z/docker-compose-$(uname -s)-$(uname -m) \
    -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose


# Git LFS:
curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
sudo apt install git-lfs
git lfs install


# Google Chrome
# First, get the `*.deb` from <https://www.google.com/chrome/>.
# It will probably be saved at `~/Downloads/google-chrome-stable_current_amd64.deb`.
sudo dpkg -i ~/Downloads/google-chrome-stable_current_amd64.deb
sudb apt install -f


# Ruby headers (get X.Y from `ruby --version`)
sudo apt install rubyX.Y-dev

# Node.js
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs

# Yarn
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt-get update && sudo apt-get install yarn

# Dependencies for compiling Python versions
sudo apt install libbz2-dev libreadline-dev libssl-dev libsqlite3-dev zlib1g-dev
```

### Node

`sudo npm i -g ...`

- babel-cli, typescript, neovim
- babel-eslint, eslint, jsonlint, standard, tslint

### Python

`pip3 install ...`

- bashate, yamllint
- neovim (with both pip and pip3: or create dedicated neovim{2,3} venvs)

### Ruby

`sudo gem install ...`

- mdl
- neovim

## From source

```bash
# binsync
mkdir ~/bin
chmod 700 ~/bin ~/src
~/src/binsync.sh

# fzf
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install

# Pathogen
mkdir -p ~/.config/nvim/autoload
curl -LSso ~/.config/nvim/autoload/pathogen.vim https://tpo.pe/pathogen.vim

# pyenv
curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash

# Universal ctags
git clone https://github.com/universal-ctags/ctags.git && cd ctags
./autogen.sh
./configure  # --prefix=/usr/local
make
sudo make install
```

## Other configuration

Cherry-pick from [here](https://github.com/joecridge/dotfiles/wiki/Install-Checklist-%28macOS%29#other-configuration).

Run `:UpdateRemotePlugins` in Neovim to register Deoplete.
Run `:Helptags` in Neovim to pick up plugin documentation.

Set i3 as the default window manager:

```ini
# /usr/share/lightdm/lightdm.conf.d/50-ubuntu.conf
[Seat:*]
user-session=i3
```
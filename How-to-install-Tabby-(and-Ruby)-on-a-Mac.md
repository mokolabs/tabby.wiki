## Zed
1. Download Zed editor:
  `https://zed.dev`
2. Install editor
3. Open editor
4. Install Zed CLI

## Homebrew
1. Install homebrew:
    - `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
2. Open `~/.zshrc` file:
    - `zed ~/.zshrc`
3. Add homebrew to $PATH

## Ruby
1. `brew install rbenv`
2. `rbenv init`
3. `rbenv install 3.3.6`
4. `rbenv global 3.3.6`

## Enable full disk permissions for Terminal app
1. Open System Settings.
2. Select Privacy & Security settings.
3. Select Full Disk Access.
4. Add Terminal app if not listed.
5. Enable Full Disk Access for Terminal app.

## Install Tabby
1. Download tabby from https://github.com/mokolabs/tabby
2. Move to `~/Desktop`
3. Open your terminal app.
4. Run `cd ~/Desktop/tabby` to open tabby directory.
5. Run `bundle install` to install dependencies.
6. Run `ruby tabby.rb` to export tab groups to the desktop.

# Setup d'un nouveau Mac

À lancer dans l'ordre dans le Terminal.

## 1. Outils de base

```bash
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 2. Paquets Homebrew

```bash
brew install git gh rbenv postgresql@15 libpq flyctl heroku jq imagemagick wget pipx uv
brew install --cask visual-studio-code ngrok
brew services start postgresql@15
```

## 3. Oh My Zsh + dotfiles

`install.sh` crée les symlinks (zshrc, gitconfig, aliases…), installe les plugins zsh et les réglages VS Code.

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
mkdir -p ~/code/romgalland-coding && cd ~/code/romgalland-coding
git clone https://github.com/romgalland-coding/dotfiles.git && cd dotfiles && zsh install.sh
exec zsh
```

## 4. Ruby + gems

```bash
rbenv install 3.3.5 && rbenv global 3.3.5
gem install rails rubocop rubocop-rails rubocop-performance rubocop-rails-omakase pry pry-byebug kamal bundler-audit
```

## 5. Node + Bun

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash && exec zsh
nvm install 20.17.0 && nvm alias default 20.17.0
curl -fsSL https://bun.sh/install | bash
```

## 6. Extensions VS Code

```bash
for e in alexcvzz.vscode-sqlite aliariff.vscode-erb-beautify anteprimorac.html-end-tag-labels christian-kohler.path-intellisense dbaeumer.vscode-eslint eamodio.gitlens emmanuelbeziat.vscode-great-icons github.github-vscode-theme kaiwood.endwise ms-python.python ms-python.vscode-pylance ms-python.debugpy ms-python.vscode-python-envs ms-vscode.sublime-keybindings rangav.vscode-thunder-client rayhanw.erb-helpers rubymaniac.vscode-paste-and-indent shopify.ruby-lsp vue.volar; do code --install-extension $e; done
```

## 7. Connexions (une fois)

```bash
ssh-keygen -t ed25519 -C "rom.galland@gmail.com"
gh auth login
fly auth login
heroku login
ngrok config add-authtoken <ton-token>
```

Puis dans chaque projet : `bundle install && rails db:prepare`.

## Optionnel : outils liés à Claude Code

Pas indispensable si Claude est configuré autrement sur cette machine.

- **rtk** (réduit les tokens consommés par Claude Code, branché en hook dans `~/.claude/settings.json`) :
  ```bash
  brew install rtk
  ```
- **Alias Claude / Codex** à mettre dans `~/.zshenv` :
  ```bash
  alias cc="claude --dangerously-skip-permissions"
  alias ccc="claude --dangerously-skip-permissions -c"
  alias cx="codex"
  alias cxc="codex resume --last"
  ```

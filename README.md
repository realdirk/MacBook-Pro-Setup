# MacBook Pro Setup

## Terminal

Settings: Default Clear Dark, Menlo 12

- Install recommended updates
`softwareupdate -ir --verbose`
- Disable the sound effects on boot
`sudo nvram SystemAudioVolume=" "`
- Disable the “Are you sure you want to open this application?” dialog
`defaults write com.apple.LaunchServices LSQuarantine -bool false`
- Always show scrollbars
defaults write NSGlobalDomain AppleShowScrollBars -string "Always"
Possible values: `WhenScrolling`, `Automatic` and `Always`
- Turn Off Login Animations
`sudo defaults write /Library/Preferences/com.apple.loginwindow LoginwindowLaunchesRelaunchApps -bool false`
- Change location of Screenshots
`defaults write com.apple.screencapture location "~/Screenshots"`

### Finder

- List View as the default Finder view
`defaults write com.apple.finder FXPreferredViewStyle -string "Nlsv"`
- Disable window animations in Finder
`defaults write NSGlobalDomain NSAutomaticWindowAnimationsEnabled -bool false`
- Show status bar
`defaults write com.apple.finder ShowStatusBar -bool true`
- Show path bar
`defaults write com.apple.finder ShowPathbar -bool true`
- Keep folders on top when sorting by name
`defaults write com.apple.finder _FXSortFoldersFirst -bool true`
- When performing a search, search the current folder by default
`defaults write com.apple.finder FXDefaultSearchScope -string "SCcf"`
- Automatically open a new Finder window when a volume is mounted
`defaults write com.apple.frameworks.diskimages auto-open-ro-root -bool true`
`defaults write com.apple.frameworks.diskimages auto-open-rw-root -bool true`
`defaults write com.apple.finder OpenWindowForNewRemovableDisk -bool true`
- Restart Finder
`killall Finder`

### Dock

- Automatically hide and show the Dock
`defaults write com.apple.dock autohide -bool true`
- Remove the delay Dock Show/Hide
`defaults write com.apple.dock autohide-delay -float 0`
`defaults write com.apple.dock autohide-time-modifier -float 0`
`killall Dock`
- Don’t animate opening applications from the Dock
`defaults write com.apple.dock launchanim -bool false`
- Don’t show recent applications in Dock
`defaults write com.apple.dock show-recents -bool false`

### Safari

- Privacy: don’t send search queries to Apple
`defaults write com.apple.Safari UniversalSearchEnabled -bool false`
`defaults write com.apple.Safari SuppressSearchSuggestions -bool true`

### Mail

- Disable send and reply animations in Mail.app
`defaults write com.apple.mail DisableReplyAnimations -bool true`
`defaults write com.apple.mail DisableSendAnimations -bool true`

# Disable send and reply animations in Mail.app

defaults write com.apple.mail DisableReplyAnimations -bool true
defaults write com.apple.mail DisableSendAnimations -bool true

# System Settings

- System Settings → Accessibility → Motion: Reduce motion
- System Settings → Accessibility → Display: Reduce Transparency
- System Settings → Desktop & Dock: Turn OFF Magnification
- System Settings → Desktop & Dock → Mission Control: Turn OFF Automatically rearrange Spaces based on most recent use

## Install Homebrew and packages

[Homebrew](https://brew.sh/)
Next, `brew install`:
`brew install tree`
`brew install git`
`brew install --cask visual-studio-code`
`brew install --cask google-chrome`
`brew install --cask quarto`
`brew install --cask rectangle`

## Python

Use pyenv to manage multiple Python versions without affecting the system Python.
`brew install pyenv`

- Run `pyenv install --list` to see which versions are available for install
- Install specific python version:  `pyenv install 3.12.13`
-In Terminal
`echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc`
`echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc`
`echo 'eval "$(pyenv init -)"' >> ~/.zshrc`
`source ~/.zshrc`
- Activate as global version: `pyenv global 3.12.13`
- Update pip: `python -m pip install upgrade pip`
- Install numpy, scipy, matplotlib:
`python -m pip install numpy scipy matplotlib`
Workflow:

- Create venv for each project with dependencies in toml file src dir project.
- Create json settings, launch for VS Code

## LaTeX

- LaTeX distribution, use the MacTex bundle
`brew install --cask mactex`
`echo 'export PATH="/Library/TeX/texbin:$PATH"' >> ~/.zshrc`
- PDF viewer Skim (Set as Default)
`brew install --cask skim`
Open Skim → Preferences → Sync
Set:\
Preset: Custom\
Command: code\
Arguments: -g "%file":%line\
- VS Code, install: LaTeX Workshop
- settings.json, add:

```
    "latex-workshop.latex.autoBuild.run": "onSave",

    "latex-workshop.latex.tools": [
        {
            "name": "latexmk",
            "command": "latexmk",
            "args": [
                "-pdf",
                "-interaction=nonstopmode",
                "-synctex=1",
                "%DOC%"
            ]
        }
    ],

    "latex-workshop.latex.recipes": [
        {
            "name": "latexmk",
            "tools": ["latexmk"]
        }
    ],

    "latex-workshop.view.pdf.viewer": "external",

    "latex-workshop.view.pdf.external.viewer.command": "open",

    "latex-workshop.view.pdf.external.viewer.args": [
        "-a",
        "Skim",
        "%PDF%"
    ],
    "security.workspace.trust.untrustedFiles": "open",
    "latex-workshop.synctex.afterBuild.enabled": true
```

## VS Code extensions

- Python, MS
- Python Environments, MS
- Jupyter, MS
- Ruff
- C/C++ Intellisense, MS
- LaTeX Workshop, James Yu
- GitLens
- Markdown All in One

## SSH keys

[Generate new SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
[Add a new SSH to GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## Useful Resources

- [.macos](https://github.com/mathiasbynens/dotfiles/blob/master/.macos#L549)
- [macOS Setup Guide](http://sourabhbajaj.com/mac-setup/SystemPreferences/)
- [Mac install guide](https://mac.install.guide/mac-setup/)
- [Short Git guide](http://rogerdudler.github.io/git-guide/)

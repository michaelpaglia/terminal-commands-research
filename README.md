# Modern Terminal Configuration

A reference guide for modern zsh terminal shortcuts, aliases, and plugins.

## Installation

Add the configuration below to your `~/.zshrc`, then install the plugins:

```bash
brew install zsh-autosuggestions zsh-syntax-highlighting fzf
source ~/.zshrc
```

---

## Quick Reference

### Navigation Shortcuts

| Command | What it does |
|---------|--------------|
| `..` | Go up one directory |
| `...` | Go up two directories |
| `....` | Go up three directories |
| `-` | Go to previous directory |
| `~` | Go to home directory |
| Just type a folder name | Auto-cd into it (e.g., `Desktop` instead of `cd Desktop`) |

### Git Shortcuts

| Command | Equivalent |
|---------|------------|
| `gs` | `git status` |
| `ga file.txt` | `git add file.txt` |
| `gaa` | `git add --all` |
| `gc "message"` | `git commit -m "message"` |
| `gp` | `git push` |
| `gl` | `git pull` |
| `gco branch` | `git checkout branch` |
| `gcb new-branch` | `git checkout -b new-branch` |
| `gb` | `git branch` |
| `gd` | `git diff` |
| `glog` | Pretty git log (last 10 commits) |

### Listing Files

| Command | What it does |
|---------|--------------|
| `ll` | Detailed list with hidden files (`ls -lah`) |
| `la` | List all including hidden (`ls -A`) |
| `l` | Compact list (`ls -CF`) |

### Utility Shortcuts

| Command | What it does |
|---------|--------------|
| `c` | Clear terminal |
| `h` | Show history |
| `p` | Print working directory |
| `reload` | Reload your .zshrc after changes |
| `zshrc` | Open .zshrc in VS Code |

### Fuzzy Finder (fzf)

| Shortcut | What it does |
|----------|--------------|
| `Ctrl+R` | Fuzzy search through command history |
| `Ctrl+T` | Fuzzy find files in current directory |

### Autosuggestions

- As you type, gray suggestions appear based on your history
- Press `→` (right arrow) to accept the full suggestion
- Press `Ctrl+→` to accept just the next word

### Syntax Highlighting

- Valid commands appear **green**
- Invalid/not-found commands appear **red**
- Catch typos before hitting enter

---

## Full .zshrc Configuration

```zsh
# ============================================
# MODERN ZSH CONFIGURATION
# ============================================

# --- History Settings ---
HISTSIZE=10000
SAVEHIST=10000
HISTFILE=~/.zsh_history
setopt HIST_IGNORE_DUPS       # Don't record duplicate commands
setopt HIST_IGNORE_ALL_DUPS   # Delete old duplicate when new one added
setopt HIST_FIND_NO_DUPS      # Don't show duplicates when searching
setopt HIST_SAVE_NO_DUPS      # Don't write duplicates to file
setopt SHARE_HISTORY          # Share history between terminals
setopt APPEND_HISTORY         # Append instead of overwrite
setopt INC_APPEND_HISTORY     # Add commands immediately

# --- Navigation Shortcuts ---
alias ..="cd .."
alias ...="cd ../.."
alias ....="cd ../../.."
alias ~="cd ~"
alias -- -="cd -"             # Go to previous directory with just "-"

# --- ls Aliases ---
alias ll="ls -lah"
alias la="ls -A"
alias l="ls -CF"

# --- Git Shortcuts ---
alias g="git"
alias gs="git status"
alias ga="git add"
alias gaa="git add --all"
alias gc="git commit -m"
alias gp="git push"
alias gl="git pull"
alias gco="git checkout"
alias gcb="git checkout -b"
alias gb="git branch"
alias gd="git diff"
alias glog="git log --oneline --graph --decorate -10"

# --- Utility Aliases ---
alias c="clear"
alias h="history"
alias p="pwd"
alias mkdir="mkdir -pv"       # Create parent dirs, verbose
alias cp="cp -iv"             # Confirm before overwrite
alias mv="mv -iv"             # Confirm before overwrite
alias rm="rm -iv"             # Confirm before delete

# --- Quick Edit Config ---
alias zshrc="code ~/.zshrc"   # Edit this file (change 'code' to your editor)
alias reload="source ~/.zshrc && echo 'Reloaded!'"

# --- Better Defaults ---
setopt AUTO_CD                # Type directory name to cd into it
setopt CORRECT                # Suggest corrections for typos
setopt CDABLE_VARS            # cd into variable values

# --- Plugins ---
# Install with: brew install zsh-autosuggestions zsh-syntax-highlighting fzf

# Autosuggestions - suggests commands as you type based on history
if [ -f $(brew --prefix)/share/zsh-autosuggestions/zsh-autosuggestions.zsh ]; then
    source $(brew --prefix)/share/zsh-autosuggestions/zsh-autosuggestions.zsh
fi

# Syntax highlighting - colors valid/invalid commands
if [ -f $(brew --prefix)/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ]; then
    source $(brew --prefix)/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
fi

# fzf - fuzzy finder (Ctrl+R for history, Ctrl+T for files)
if [ -f ~/.fzf.zsh ]; then
    source ~/.fzf.zsh
elif command -v fzf &> /dev/null; then
    eval "$(fzf --zsh)"
fi
```

---

## Optional: Modern CLI Tool Replacements

Consider these modern alternatives to classic Unix tools:

| Classic | Modern | Install | Notes |
|---------|--------|---------|-------|
| `ls` | `eza` | `brew install eza` | Colors, icons, git status |
| `cat` | `bat` | `brew install bat` | Syntax highlighting, line numbers |
| `grep` | `ripgrep` | `brew install ripgrep` | Much faster, respects .gitignore |
| `find` | `fd` | `brew install fd` | Simpler syntax, faster |
| `du` | `dust` | `brew install dust` | Visual disk usage |
| `top` | `btop` | `brew install btop` | Beautiful system monitor |

If installed, add these aliases:

```zsh
alias ls="eza"
alias ll="eza -lah --git"
alias cat="bat"
```

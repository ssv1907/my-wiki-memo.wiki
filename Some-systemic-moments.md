## Set history to 10000 items
```bash
sed -i 's/^HISTSIZE=.*/HISTSIZE=10000/' ~/.bashrc
sed -i 's/^HISTFILESIZE=.*/HISTFILESIZE=10000/' ~/.bashrc
grep -q 'HISTTIMEFORMAT' ~/.bashrc || printf 'export HISTTIMEFORMAT="%%F %%T "\nshopt -s histappend\nPROMPT_COMMAND="history -a; ${PROMPT_COMMAND}"\n' >> ~/.bashrc
```

### For immediate use without reconect
```bash
source ~/.bashrc
```

---

## Set system prompt for Ubuntu 26
```bash
echo -e '\nunset PROMPT_COMMAND\nPS0=""\nPS1="\\[\\e[1m\\]\\u@\\h:\\w\\$\\[\\e[0m\\] "' >> ~/.bashrc && source ~/.bashrc
```

---

## Install NodeJS via NVM
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
\. "$HOME/.nvm/nvm.sh"

nvm install 26

node -v && npm -v

ln -sf "$(command -v node)" /usr/local/bin/node
```

---

## Vim clipboard
```bash
apt update && apt install -y vim vim-gtk3 wl-clipboard && echo "set clipboard=unnamedplus" >> ~/.vimrc
```
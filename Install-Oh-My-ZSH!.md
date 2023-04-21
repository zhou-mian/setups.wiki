The following installation process is taken from [this article](https://medium.com/wearetheledger/oh-my-zsh-made-for-cli-lovers-installation-guide-3131ca5491fbhttps://medium.com/wearetheledger/oh-my-zsh-made-for-cli-lovers-installation-guide-3131ca5491fb).

A complete shell script for setting up Oh-My-ZSH! is available in the github repository. [link tbc]

## Installation
Step 1: Install the prerequisite packages
```
sudo apt install git-core zsh
```

Step 2: Install Oh-My-Zsh from the [github repository](https://github.com/ohmyzsh/ohmyzsh):
```
wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh
sh install.sh
```

Step 3: Install Powerline font to enable icons in CLI
```
sudo apt install fonts-powerline
```

Step 4: Change the zsh theme from 'robbyrussell' to 'agnoster'
```
nano ~/.zshrc
```
Then find the `ZSH_THEME` variable and change it to `ZSH_THEME="agnoster"`

Step 5: Get rid of the username and host display in CLI 
```
nano ~/.oh-my-zsh/themes/agnoster.zsh-theme
```
Go to the bottom at 'Main prompt', then replace with the following:
```
## Main prompt
build_prompt() {
 RETVAL=$?
 prompt_status
 prompt_virtualenv
 # prompt_context
 prompt_dir
 prompt_git
 prompt_bzr
 prompt_hg
 prompt_end
}

PROMPT='$(build_prompt)'
```

Step 6: Source the `.zshrc` file to apply the changes
```
source ~/.zshrc
```

Step 7: Set zsh as default shell. Execute this in bash. If you execute it in zsh, it won't change anything.
```
chsh -s $(which zsh)
```
(If you use `sudo`, it will change the shell for _root_, but not for the working users)

## Plugins
The following plugins will be added:
* colored-man-pages
* zsh-syntax-highlighting
* zsh-autosuggestions

Step 1: Add zsh-syntax-highlighting and zsh-autosuggestions to the plugins folder, colored-man-pages is already pre-installed.
```
cd ~/.oh-my-zsh/custom/plugins
git clone https://github.com/zsh-users/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-autosuggestions
```

Step 2: Add plugins to the list in `.zshrc` file:
```
nano ~/.zshrc
```
Change the plugin line to following:
```
plugins=(git zsh-syntax-highlighting colored-man-pages zsh-autosuggestions)
```

Step 3: Source `.zshrc`
```
source ~/.zshrc
```

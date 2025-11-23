## Which Method Should You Use?

| Method                 | Use When                                         |
| ---------------------- | ------------------------------------------------ |
| **Homebrew**           | You want simple installation + automatic updates |
| **Official Installer** | You want “click-to-install”, no terminal         |
| **NVM**                | You need multiple Node versions for projects     |

## Install Node 24 using NVM (Recommended)

### ✅ STEP-1: Install NVM using Homebrew
```
brew install nvm
```

### ✅ STEP-2: Create NVM directory
```
mkdir ~/.nvm
```

### ✅ STEP-3: Add NVM to your shell (ZSH)
Run this to automatically add NVM to .zshrc
```
echo 'export NVM_DIR="$HOME/.nvm"' >> ~/.zshrc
echo 'source "$(brew --prefix nvm)/nvm.sh"' >> ~/.zshrc
```
Reload terminal settings:
```
source ~/.zshrc
```

### ✅ STEP-4: Install Node.js 24
```
nvm install 24
```

### ✅ STEP-5: Use Node.js 24
```
nvm use 24
```
(Optional: set it as default)
```
nvm alias default 24
```

### ✅ STEP-6: Check versions
```
node -v  OR nvm current
npm -v
```
Expected output:
```
v24.11.1
11.6.2
```

## List all installed Node versions
```
nvm ls
```
Output:
```
->     v24.11.1
default -> 24 (-> v24.11.1)
```

## Which Node?
```
% which node
/Users/zhamri/.nvm/versions/node/v24.11.1/bin/node
```


## Uninstall Node
```
nvm uninstall 20
```


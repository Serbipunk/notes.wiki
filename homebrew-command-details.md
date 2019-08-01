```
(base) admindeMacBook-Pro:~ admin$ brew --help
Example usage:
  brew search [TEXT|/REGEX/]
  brew info [FORMULA...]
  brew install FORMULA...
  brew update
  brew upgrade [FORMULA...]
  brew uninstall FORMULA...
  brew list [FORMULA...]

Troubleshooting:
  brew config
  brew doctor
  brew install --verbose --debug FORMULA

Contributing:
  brew create [URL [--no-fetch]]
  brew edit [FORMULA...]

Further help:
  brew commands
  brew help [COMMAND]
  man brew
  https://docs.brew.sh
```

## common usage

[link1](https://apple.stackexchange.com/questions/101090/list-of-all-packages-installed-using-homebrew)

#### show package

`brew list &lt;package_name>`

#### show dependency relation

`brew deps --tree --installed`
# no config file

Right now there is no need for a config file, just set an alias (Learn how to create aliases [here](https://shapeshed.com/unix-alias/)).

For exemple here is my personal alias for bash: 
```
alias rb="RADIOBOAT_EDITOR=nvim radioboat -u ~/.cache/radioboat/urls.csv" --volume 50
```
This alias set the editor used by radioboat to neovim, change the default path to the url file and set the volume to 50%.

# Env Variables

> If you have no idea what are environment variables check [this](https://linuxize.com/post/how-to-set-and-list-environment-variables-in-linux/).

| Name   |      Comment      | default  |
|:----------|:-------------:|:-------------:|
| `RADIOBOAT_EDITOR` |  This takes precedence over the common variable `EDITOR`. It set the editor Radioboat will use. | `vim` |



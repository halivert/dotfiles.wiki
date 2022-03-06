To use some alacritty colorschemes, you should install git submodules

```sh
dof submodule init
dof submodule update
```

Then link the preferred colorschemes

```sh
mkdir $HOME/.config/alacritty/colors
ln -s $HOME/.config/alacritty/themes/themes/gruvbox_light.yaml $HOME/.config/alacritty/colors
```
To set up your `$HOME` directory run the following command.

```
cd ~
wget -qO- https://github.com/Atmospheric-Composition-Analysis-Group/Recommended-HOME/archive/latest.tar.gz | tar --strip-components=1 -xzf -
echo "source $(pwd)/environment-variables.rc" >> .bashrc
```
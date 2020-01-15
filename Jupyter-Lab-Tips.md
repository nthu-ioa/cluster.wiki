## Start jupyter lab in the right directory

When you type `jupyter lab ...` to start a jupyter server, the current directory is used as the root of the graphical directory tree you see in the browser. You can still navigate to other directories, but it's awkward if you want to go above this root directory. 

For this reason it might be better to start the server either in your `$HOME` or the root of your `/data` space, wherever you prefer to work.

## Jupyter kernels for your conda environments

At the top right of a jupyter notebook there is a drop-down menu that lets you choose different *kernels*. You can think of a kernel as being the same thing as a conda environment.

Jupyter doesn't automatically know about your conda environments, so you have to tell it about them if you want them to show up in this menu. If you have a conda environment called 'myenv' you can make it appear in the menu with the following two steps (in a terminal):

1. `source activate myenv`
2. `python -m ipykernel install --user --name myenv --display-name "Python (myenv)"`

You only need to do this once. When you select "Python (myenv)" from the kernels menu in your notebook, the code in the notebook will execute in that conda environment (i.e. using the interpreter associated with that environment, and when you import a package, you will get the package from that environment).
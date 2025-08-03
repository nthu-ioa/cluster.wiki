Work in progress!

Note: The Jupyter server is for everyday, lightweight data analysis. If you want to use JupyterLab but need more computing power, want to run intensive interactive processes by calling out from notebook cells or the terminal, or want to do non-trivial things with your python environment, you can always use the "old way" of a ssh tunnel connection to one of the memory nodes.

- Visit [https://cica.astr.nthu.edu.tw/jupyter](https://cica.astr.nthu.edu.tw/jupyter).
- Enter your CICA username and login password.

<img width="486" height="363" alt="image" src="https://github.com/user-attachments/assets/57f3ac6d-8aca-405b-ab22-666c2ba0880f" />

- Choose "Start my Server"
- Select one of the server options and choose "Start"

For the time being, you must use the "Mem" or "Gpu" server options if you need access to `/lfs`.

To change server:
- Go to "Hub Control Panel"
- Choose "Stop Server"

To add kernels.

Use the old way if:
- Need resources not offered by the server options (eg. more memory, multiple GPUs)
- Anything nontrivial with your python environment



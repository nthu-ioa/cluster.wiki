Work in progress!

Note: The Jupyter server is for everyday, lightweight data analysis. If you want to use JupyterLab but need more computing power, want to run intensive interactive processes by calling out from notebook cells or the terminal, or want to do non-trivial things with your python environment, you can always use the "old way" of a ssh tunnel connection to one of the memory nodes.

- Visit [https://cica.astr.nthu.edu.tw/jupyter](https://cica.astr.nthu.edu.tw/jupyter).
- Enter your CICA username and login password.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/8cad242d-8ea5-4a37-90a6-0b59ebb7bbf3" />

- If you see the "Start my Server" button, click it (the hub may send you directly to the next step)

<img width="300" alt="image" src="https://github.com/user-attachments/assets/a9200d50-bca7-4456-b4a6-f36d24561194" />

- Select one of the server resource options and choose "Start":

<img width="300" alt="image" src="https://github.com/user-attachments/assets/a74ddbaf-314b-4b1d-8258-e1bd1a68bd61" />

For the time being, you must use the "Mem" or "Gpu" server options if you need access to `/lfs`.

To change server:
- Go to "Hub Control Panel"
- Choose "Stop Server"

To add kernels.

Use the old way if:
- Need resources not offered by the server options (eg. more memory, multiple GPUs)
- Anything nontrivial with your python environment



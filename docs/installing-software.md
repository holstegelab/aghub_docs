# Installation of Software Packages

AGHub has no direct internet connection. The usual workflow is:

1. Prepare software on your local machine.
2. Transfer it through Research Drive.
3. Install or run it on AGHub.

If you have not set up transfer yet, first read
[Use of Research Drive](research-drive.md).

## Recommended: install with conda-pack

Use this when you need extra Python/R tools beyond the default AGHub
environment.

!!! warning "Build the environment on Linux"

    A packed Conda environment contains programs for the operating system it
    was built on. AGHub runs Linux on x86-64 (Intel/AMD) processors, so an
    environment built directly on Windows or macOS will **not** work there.
    Build it on Linux, in WSL on Windows, or in a Linux container on macOS,
    as described below.

### On your local machine

First, open a Linux shell with Conda available:

=== "Linux"

    Open a terminal. If Conda is not installed, install
    [Miniforge](https://github.com/conda-forge/miniforge):

    ```bash
    curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
    bash Miniforge3-Linux-x86_64.sh
    ```

    Close and reopen the terminal afterwards.

=== "Windows (WSL)"

    Use WSL (Windows Subsystem for Linux), a Linux system built into
    Windows 10 and 11.

    1. Install WSL once. Click **Start**, type `PowerShell`, right-click
       **Windows PowerShell**, choose **Run as administrator**, and run:

        ```powershell
        wsl --install
        ```

        Restart your computer when asked. After the restart, an **Ubuntu**
        window opens and asks you to choose a Linux username and password.
        If WSL installation is blocked on your managed computer, ask your
        local ICT department.

    2. Open **Ubuntu** from the Start menu. All following commands are typed
       in this Ubuntu window, not in PowerShell.
    3. Install [Miniforge](https://github.com/conda-forge/miniforge) inside
       Ubuntu:

        ```bash
        curl -L -O https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Linux-x86_64.sh
        bash Miniforge3-Linux-x86_64.sh
        ```

        Close and reopen the Ubuntu window afterwards.

    !!! tip "Finding your files from Windows"

        Your Ubuntu home folder appears in Windows File Explorer under
        **Linux → Ubuntu → home → *your Linux username***. You can also copy
        a file to your Windows Downloads folder from Ubuntu with
        `cp myenv.txz /mnt/c/Users/<windows-username>/Downloads/`.

=== "macOS"

    macOS cannot build Linux environments directly. Use a Linux container
    with [Docker Desktop](https://www.docker.com/products/docker-desktop/)
    (or a compatible tool such as Podman or OrbStack). Start a Linux shell
    with Conda already installed, sharing your current folder as `/work`:

    ```bash
    cd ~/Downloads
    docker run --rm -it --platform linux/amd64 -v "$PWD":/work -w /work condaforge/miniforge3 bash
    ```

    The `--platform linux/amd64` option is required on Apple Silicon (M1
    and newer) Macs so that the environment matches AGHub's processors.
    Files written to `/work` end up in your `Downloads` folder.

Then, in that Linux shell:

1. Create and activate a Conda environment:

    ```bash
    conda create -n myenv
    conda activate myenv
    ```

2. Install the packages you need:

    ```bash
    conda install numpy
    ```

3. Install `conda-pack` and create an archive:

    ```bash
    conda install conda-pack
    conda-pack -n myenv -o myenv.txz
    ```

4. Copy `myenv.txz` into your Research Drive folder, for example with
   `rclone copy myenv.txz RD:your_folder_name/` or through the Research
   Drive web portal.

### On AGHub

1. Create the target directory and unpack:

    ```bash
    mkdir -p ~/envs/myenv
    tar -xvf ~/rd/myenv.txz -C ~/envs/myenv
    ```

2. Activate and finalize:

    ```bash
    conda activate ~/envs/myenv
    conda-unpack
    ```

## Alternative: run software with Singularity/Apptainer

AGHub provides a prebuilt image at `/project/aghub/Share/images/conda.sif`.

Open a shell in the container:

```bash
singularity shell /project/aghub/Share/images/conda.sif
```

Run a command directly:

```bash
singularity run /project/aghub/Share/images/conda.sif ipython
```

!!! warning "No SLURM submission inside the container"

    You cannot run SLURM submission commands (for example `sbatch`) from
    inside the container.

## Continue with SLURM

After software setup, submit jobs with the Spider guide:
[Spider SLURM Getting Started](https://spiderdocs.readthedocs.io/en/latest/Pages/getting_started.html).

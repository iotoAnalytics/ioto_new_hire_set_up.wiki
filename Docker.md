We all use different devices and different operating systems. To avoid dependency hell and the "Well, it works on my machine!" problem, we use Docker to create a consistent development environment that mirrors our production environment.

# Installing Docker

Instructions can be found at [Get Docker](https://docs.docker.com/get-docker/).

# Installing Make

We use makefiles to manage our docker commands. To install make, check out one of the following subsections depending on your operating system:

## Installing Make on Windows
1. Install the 'Individual' version of [chocolatey](https://chocolatey.org/install). Carefully follow the instructions on the website.
2. Open Windows Powershell with Admin privileges.
3. Run `choco install make`
4. To verify the installation, run `make --version`


## Installing Make on macOS

1. Open Terminal.
2. Navigate to the desired directory.
3. Run `brew install make`
4. To verify the installation, run `make --version`


If your Operating System is not included above, please reach out to your team lead.

# Cheat Sheet

Here's a quick cheat sheet on how to use `docker` in our workflow:

- **First-Time Setup:** `make pbuc_dev`
- **Save your Development Environment:** `make save_dev`
- **Load a Saved Development Environment:** `make load_dev`
- **Connect to a Loaded Development Environment:** `make load_dev`
- **Exit a Development Environment:** `exit`

You will want to save your development environment when not using it, otherwise it will consume resources and slow down your computer. On Windows, if you notice a process in your Task Manager called `vmmem` that consumes a large portion of your CPU, run `wsl --shutdown` in your powershell to kill it.

Some projects like web-app use a different format:

- **Launching your Development Environment:** `make env`
- **Exit a Development Environment:** `exit`

# Configuring Docker permissions on an EC2 Instance

1. `sudo usermod -a -G docker <your_ec2_user>`
2. Log out and back in.
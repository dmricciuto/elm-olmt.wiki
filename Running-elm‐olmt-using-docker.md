This guide explains how to install, build, and run the **Offline Land Model Testbed (OLMT)** for E3SM using Docker.
You will build a self-contained Docker image that runs the E3SM Land Model (ELM) in an isolated environment—no manual compilation or library setup required.

---

## 🧪 1. Install Docker Desktop

If you don’t already have Docker Desktop:

* **On Windows / macOS**
  Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop/).
  Ensure Docker Desktop is running before continuing.

* **On Linux**
  Install Docker Engine via your package manager, e.g.:

  ```bash
  sudo apt install docker.io
  ```

  Then enable non-root Docker access:

  ```bash
  sudo usermod -aG docker $USER
  ```

  Log out and back in.

Verify that Docker works:

```bash
docker run hello-world
```

If it prints a welcome message, you’re ready to go.

---

## 🧱 2. Prepare model directories on host

Open a terminal window.
Create a base directory for your model code, input data, and outputs:

```bash
mkdir -p ~/models/inputdata
```

This tutorial assumes your working directory is `~/models`,
but you can use any path—just adjust the `-v` mounts in later steps.

---

## 📦 3. Download the source code and input data

### Clone the E3SM model on host

```bash
cd ~/models
git clone git@github.com:E3SM-Project/E3SM.git
cd E3SM
git submodule update --init --recursive
```

### Clone the ELM-OLMT repository on host

```bash
cd ~/models
git clone git@github.com:dmricciuto/elm-olmt.git
cd elm-olmt
```

### Prepare E3SM input data on host

```bash
cd ~/models/inputdata
```

Copy or mount the E3SM input data tree here. The Docker examples mount this host directory at `/inputdata` inside the container, and Docker-oriented OLMT configs should use paths under `/inputdata`.

---

## 🐋 4. Build the Docker image

Inside the OLMT repository:

```bash
cd docker
./docker_build.sh
```

This script:

* Starts from a **Debian/Ubuntu base image**
* Installs compilers, libraries, and ELM dependencies
* Builds the ELM executable inside the image
* Creates a tagged Docker image named **`elmv3`**

> ⏱️ **Build time:** 20 – 60 minutes depending on your system and network speed.

Check the image:

```bash
docker images | grep elmv3
```

---

## 💾 5. Create a Docker volume for model output

All ELM output (NetCDF files, logs, etc.) will be written to a Docker volume named `elmoutput`.

Create it either via Docker Desktop’s GUI or the command line:

```bash
docker volume create elmoutput
```

This keeps output data persistent across container restarts.  One could also create a host directory (e.g. ~/models/output). However, this seems to significantly impact the performance of the model.

---

## 🚀 6. Run the ELM container

From inside `~/models/elm-olmt/docker`:

```bash
./docker_run.sh
```

### What this script does

It executes:

```bash
docker run -t -i \
  --hostname=docker \
  --user modeluser \
  -v ~/models:/code \
  -v ~/models/inputdata:/inputdata \
  -v elmoutput:/output \
  elmv3 /bin/bash
```

| Flag                               | Description                                        |
| ---------------------------------- | -------------------------------------------------- |
| `-t -i`                            | Run interactively with a terminal                  |
| `--hostname=docker`                | Sets the container hostname (helps E3SM scripts)   |
| `--user modeluser`                 | Runs as a non-root user inside the container       |
| `-v ~/models:/code`                | Mounts your host’s `~/models` directory to `/code` |
| `-v ~/models/inputdata:/inputdata` | Mounts your input data folder                      |
| `-v elmoutput:/output`             | Attaches the persistent output volume              |
| `elmv3`                            | The Docker image you built                         |
| `/bin/bash`                        | Starts an interactive bash shell                   |

> 🛏 **If your paths differ**, edit `docker_run.sh` accordingly:
>
> ```bash
> -v /path/to/models:/code
> -v /path/to/inputdata:/inputdata
> ```
>
> Make sure the paths on the left (host) exist before running the container.

---

## 🧍 7. Work inside the container

After `docker_run.sh` runs, you’ll see a prompt like:

```
modeluser@docker:/code$
```

Navigate to the OLMT directory:

```bash
cd /code/elm-olmt
```

Now follow the examples on the [ELM-OLMT GitHub Wiki](https://github.com/dmricciuto/elm-olmt/wiki).

Example:

```bash
./elm_olmt.py -c config_files/BGC_site.cfg
```

All model files will appear in:

```
/output/e3sm_run   (run directories)  
/output/e3sm_cases (case directories)  
```

Model output files will be located in 
```
/output/e3sm_run/[casedir]/run
```
where `[casedir]` is the directory created by OLMT, with names of the form:
```
[date]_[site-or-region]_[compset]_[suffix]
```

which corresponds to the Docker volume `elmoutput`.

To inspect output files from the host:

```bash
docker run --rm -v elmoutput:/output alpine ls /output/e3sm_run
```
This will show a list of all of the cases that have been run.
```
docker run --rm -v elmoutput:/output alpine ls /output/e3sm_run/[casedir]/run
```
will list all of the model output files for that case.
To copy files to the host, you can do the following:
```
mkdir -p ~/models/elm_results

docker run --rm \
-v elmoutput:/output \
-v ~/models/elm_results:/hostdata \
alpine cp -r /output/e3sm_run/[casedir] /hostdata/
```

or use **Docker Desktop → Volumes → elmoutput**.

---

## 🧹 8. Stop and clean up

When finished:

```bash
exit
```

This exits the container but leaves all data intact.

To remove resources later:

```bash
docker rm $(docker ps -aq)      # remove stopped containers

```

---

## ✅ Summary

| Step | Action                                                     |
| ---- | ---------------------------------------------------------- |
| 1    | Install Docker Desktop                                     |
| 2    | Create `~/models` and `inputdata` folders                  |
| 3    | Clone E3SM and ELM-OLMT                                    |
| 4    | Build Docker image (`docker_build.sh`)                     |
| 5    | Create output volume (`elmoutput`)                         |
| 6    | Run the container (`docker_run.sh`)                        |
| 7    | Inside container → `/code/elm-olmt` → follow wiki examples |
| 8    | Exit and manage volumes/images as needed                   |

---

### 💡 Tips

* You can re-enter the container anytime with `./docker_run.sh`.
* To map additional host directories, add more `-v` flags to `docker_run.sh`.
* To update ELM-OLMT or E3SM, simply `git pull` on the host and rebuild the image if dependencies changed.

---

*Document version 1.0 — last updated October 2025*

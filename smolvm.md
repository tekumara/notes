# SmolVM

## Create, start and use a persistent machine

```sh
# Create a persistent bare Alpine VM with outbound networking.
smolvm machine create --net --name myvm

# With specific image
smolvm machine create --net --name myvm --image docker.io/library/archlinux:latest

# Boot it.
smolvm machine start --name myvm
apk
# Run a command inside it.
smolvm machine exec --name myvm -- cat /etc/alpine-release

# Or open an interactive shell.
smolvm machine shell --name myvm
```

## Connect to an interactive shell

To open a shell in the persistent machine, run:

```sh
smolvm machine shell --name myvm
```

This starts `myvm` automatically if it is stopped. Exit the shell with `exit`; this disconnects the shell but does not delete the machine.

`machine shell` is a fixed shortcut for `machine exec -it -- /bin/sh`. It uses the portable POSIX shell rather than detecting `$SHELL` or selecting Bash, because Bash is optional in many images. To use Bash in an image that provides it, run:

```sh
smolvm machine exec -it --name myvm -- /bin/bash
```

Filesystem changes outside `/tmp`, `/run` and `/dev/shm` persist across `exec` sessions and VM restarts. Use `/workspace` for project files and durable data.

## Memory

Set memory at creation time with `--mem`, in MiB. The default is `8192` (8 GiB):

```sh
smolvm machine create --name arch --net \
  --image docker.io/library/archlinux:latest \
  --mem 4096
```

To change memory for an existing machine, stop it, update it, then start it:

```sh
smolvm machine stop --name arch
smolvm machine update --name arch --mem 4096
smolvm machine start --name arch
```

Common values: `2048` = 2 GiB, `4096` = 4 GiB, `8192` = 8 GiB, and `16384` = 16 GiB. SmolVM uses elastic memory, so the host normally commits it as the guest needs it rather than reserving the full limit immediately.

## Storage and overlay disks

For an image-based VM, the default sizes are **20 GiB** for storage and **2 GiB** for the overlay. The disks have different roles:

| Disk | Contains | Increase it when |
| --- | --- | --- |
| Storage (`--storage`) | OCI image layers, container data and durable `/workspace` files | the image, project data or build outputs need more space |
| Overlay (`--overlay`) | Writable changes over the image's normally read-only root filesystem | installing packages or changing files under paths such as `/usr`, `/opt`, `/var` or `/etc` |

For example:

```sh
smolvm machine create --name dev --net --image alpine:3.24.1 \
  --storage 100 --overlay 20
```

Files saved in `/workspace` consume storage. Installing a package with `apk add` changes the image root filesystem and consumes overlay space. Both sizes are in GiB and can be expanded, but not reduced, while the VM is stopped:

```sh
smolvm machine stop --name dev
smolvm machine update --name dev --storage 150 --overlay 30
smolvm machine start --name dev
```

## Host files on macOS

SmolVM stores its host-side data in these locations:

```text
~/Library/Caches/smolvm/vms/<machine-id>/
    storage.raw          virtual storage disk
    overlay.raw          virtual writable-overlay disk
    agent.config.json    machine configuration
    agent-console.log    guest/agent log

~/Library/Application Support/smolvm/
    agent-rootfs/        built-in root filesystem used by bare VMs and agent support
    server/smolvm.db     SmolVM metadata database
```

The `.raw` disk files are sparse: their apparent size can be much larger than the physical host disk space currently consumed. Manage them through `smolvm machine` commands rather than deleting files directly.

## Published ports

Publish a TCP port to make a service in a VM reachable from the host. The format is `-p HOST_PORT:GUEST_PORT`:

```sh
smolvm machine create --name web --net --image nginx -p 18080:80
```

This maps `localhost:18080` on the host to port `80` in the VM.

Start the machine, then access the service from the host:

```sh
smolvm machine start --name web
curl http://localhost:18080
```

Add or change a SmolVM port mapping only while the machine is stopped:

```sh
smolvm machine stop --name web
smolvm machine update --name web -p 18080:80
smolvm machine start --name web
```

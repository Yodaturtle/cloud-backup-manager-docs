# Restore

Start a restore from a restore point (**Restore**) or from the job page.

![Restore wizard](images/restore-wizard.png)

The wizard has four steps:

1. **Point in time** – the restore point; optionally verify it first.
2. **Scope** – everything, selected sources, selected files and folders, or
   whole **compose stacks** (see below).
3. **Target** – a server or **Provide as download**. For a server: the
   original server or another one, original paths or an
   alternate directory; behaviour for existing files (overwrite, rename,
   keep), optional mirror mode, safety backup of overwritten files, and
   stopping and starting containers.
4. **Preview** – what will be created, overwritten or skipped, unknown
   owners and the free space on the target. Nothing is changed before you
   confirm.

Owners, permissions, ACLs, extended attributes, times and hard links are
restored. A restored compose file can start its project again.

## Compose stacks

The scope **Compose stacks** lists every compose project in the restore
point with its parts: compose files, env files, secrets, configs,
Dockerfiles, named volumes and bind mounts – for followed stacks including
the parts found at run time. Restoring a stack to its original paths stops
only that project, recreates missing named volumes, restores all parts and
starts the project again with its compose files.

## Test restore

**Test restore** on the job page restores the newest point into a temporary
directory on the server, verifies it and removes it again. The date of the
last test restore is shown on the job page.

## Download

With **Provide as download** the wizard builds an archive (`zip`, `tar.gz`
or `tar.zst`) of the chosen scope instead of writing to a server – the whole
point, sources, single files or whole stacks. Files keep the structure of
the server below `rootfs/` (for example `rootfs/srv/app/compose.yml`). The
archive appears under *Backup → Restores → Exports* and is kept for the
export retention period. A whole restore point can also be exported from
its page.

## Recovery guide

Each job has a **Recovery guide** (Markdown) with the concrete steps to
restore the job on a new backup host.

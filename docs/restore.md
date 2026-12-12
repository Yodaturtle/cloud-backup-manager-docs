# Restore

Start a restore from a restore point (**Restore**) or from the job page.

![Restore wizard](images/restore-wizard.png)

The wizard has four steps:

1. **Point in time** – the restore point; optionally verify it first.
2. **Scope** – everything, selected sources or selected files and folders.
3. **Target** – the original server or another one, original paths or an
   alternate directory; behaviour for existing files (overwrite, rename,
   keep), optional mirror mode, safety backup of overwritten files, and
   stopping and starting containers.
4. **Preview** – what will be created, overwritten or skipped, unknown
   owners and the free space on the target. Nothing is changed before you
   confirm.

Owners, permissions, ACLs, extended attributes, times and hard links are
restored. A restored compose file can start its project again.

## Test restore

**Test restore** on the job page restores the newest point into a temporary
directory on the server, verifies it and removes it again. The date of the
last test restore is shown on the job page.

## Export

A restore point or a selection can be downloaded as `tar.zst`, `tar.gz` or
`zip`, for example to restore without this application.

## Recovery guide

Each job has a **Recovery guide** (Markdown) with the concrete steps to
restore the job on a new backup host.

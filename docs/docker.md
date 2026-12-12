# Docker and databases

Docker support is optional. It needs Docker on the server and the helper.

## Discovery

The **Docker** tab of a server lists compose projects, containers, volumes
and bind mounts. Environment values and secret contents are not read.

![Docker discovery](images/server-docker.png)

In the job wizard the **Docker** tab offers the same structure. Select a
whole stack or single containers and volumes.

## Following a stack

When a whole compose stack is selected, the job **follows its changes**:
volumes, bind mounts, compose files, env files and Dockerfiles added later
are backed up automatically. Caches and images are not. New parts are shown
on the job page until a successful run has backed them up.

## Consistency

Under *Stop services during the backup* choose per job:

| Method | Effect |
|---|---|
| Live | no interruption; database files may be inconsistent |
| Command before/after | e.g. a dump before, cleanup after; the second command also runs after errors |
| Stop selected containers | stopped while data is read, started again afterwards – also after errors or cancellation |
| Stop compose project | all running containers of the project are stopped and started again |

## Generated files (databases)

For data that should not simply be copied as files, the job can run a
command that writes a file which is then backed up – for example a database
dump. Templates exist for MariaDB/MySQL and PostgreSQL (in a container or
on the host), SQLite and Docker image export. Passwords are read on the
server at run time and never stored centrally.

The commands run as root on the server. They are part of the root-owned job
plan and can only be changed by an administrator.

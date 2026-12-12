# Restore points

![All restore points](images/restore-points.png)

*Backup → All restore points* lists the points of all jobs with filters for
server, job, status, verification and pinning.

## Details

Each restore point shows its size, the newly stored data, the run that
created it and its verification state. The tabs **Files**, **Newly stored**
and **Compare** let you browse the content, see what changed and compare two
points.

![Restore point](images/restore-point-detail.png)

![Files of a restore point](images/restore-point-files.png)

## Keeping and deleting

- **Keep permanently** (pin) excludes a point from retention.
- Retention removes the oldest points beyond the configured number after
  each run; unused data is released afterwards.
- Points can be deleted manually.

## Verification

Points are checked when they are stored. **Verify** reads all data of a
point again; periodic verification can be configured. Damaged points are
marked and excluded from retention so that older, intact points are kept.

## Repository

![Repository](images/repository.png)

The repository page shows disk usage, the share of each job and the
storage saving from deduplication.

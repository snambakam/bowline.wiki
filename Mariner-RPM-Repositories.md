# Branches

| Branch | RPM Repository                                      |
|:-------|:----------------------------------------------------|
| 2.0    | https://packages.microsoft.com/cbl-mariner/2.0/prod |
| 1.0    | https://packages.microsoft.com/cbl-mariner/1.0/prod |

## Notes

* The RPMs built from the main branch are not published at https://packages.microsoft.com
* All PRs must be submitted against the main branch
* Recommendation about maintaining a derivative repository:
    * Build against the latest (2.0) production branch using the corresponding RPMs that are published at https://packages.microsoft.com
    * Upstream changes to the main branch
    * Wait for the changes from the main branch to be merged into the latest production branch (if relevant)
    * Reconcile patches in local repository
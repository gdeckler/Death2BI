Before importing duplicates, check the current account, workspace and owner filter. Inspect Administration → Report storage. On standalone installations confirm that D2BI_STATE_DIR is the same as before.

With Docker, check the Compose project name, installation directory, state volume and mounts. A different project name can pick up a new empty volume. Keep the original state volume intact.

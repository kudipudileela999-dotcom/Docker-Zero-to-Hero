====================================================
DOCKER PERMISSION ISSUE - ROOT CAUSE & RESOLUTION
====================================================

Date:
05-Dec-2026

Environment:
Windows 11
WSL2 Ubuntu
Docker Desktop

Problem:
--------

Running:

    docker compose up

Resulted in:

    permission denied while trying to connect to the docker API at unix:///var/run/docker.sock

Investigation:
-------------

1. Verified Docker socket:

    ls -l /var/run/docker.sock

Output:

    srw-rw---- 1 root docker ... /var/run/docker.sock

Observation:
Docker socket existed and belonged to the 'docker' group.

2. Checked docker group membership:

    getent group docker

Output:

    docker:x:108:root,devopsuser

Observation:
The user 'devopsuser' was already added to the docker group.

3. Checked active user groups:

    id

Output:

    uid=1005(devopsuser)
    groups=1005(devopsuser),27(sudo),100(users)

Observation:
The docker group (108) was NOT present in the active session.

Root Cause:
-----------

The user had been added to the docker group successfully,
but the current WSL session had not refreshed group membership.

Linux group changes are not applied to already-running sessions.

Therefore:

    docker group exists ✔
    user added to docker group ✔
    current shell unaware of new group membership ✘

This caused Docker socket permission denial.

Resolution:
-----------

Option 1:

    newgrp docker

This reloads group membership without logging out.

OR

Option 2:

From Windows PowerShell:

    wsl --shutdown

Reopen Ubuntu terminal.

Verification:
------------

Check:

    id

Expected:

    uid=1005(devopsuser)
    groups=1005(devopsuser),27(sudo),100(users),108(docker)

Then test:

    docker ps

Expected:
Docker commands run successfully without sudo.

Lessons Learned:
----------------

1. Adding a user to a Linux group does not affect existing sessions.
2. WSL terminals must be restarted after group changes.
3. Always verify with:

       id

   instead of only:

       getent group docker

4. Presence in /etc/group does not mean the current shell has loaded the group.

Final Status:
------------

✅ Docker daemon accessible
✅ Docker socket permissions resolved
✅ docker compose up working
✅ WSL environment healthy

====================================================
END OF DOCUMENT
====================================================

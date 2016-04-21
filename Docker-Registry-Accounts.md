# Docker Registry Accounts

## Adding a user account

The Private Docker Registry runs as a Docker service on Hub.

With admin access to the hub.dsra.local, perform the following steps:

1. Change directries to where the username/password file is stored. cd /opt/registry/auth
2. edit create_htpasswd.sh
3. Add a line for the new account, with a new name and password. Save changes.
4. Run, ./create_htpasswd.sh. It will generate a file, htpasswd.new
5. Run, mv htpasswd.new htpasswd to overwrite the encrypted username/password file.
6. Run, sudo docker restart registry. This will reinitialize the registry with the new username/password settings.
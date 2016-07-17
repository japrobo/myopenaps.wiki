1. update RPi1 from master, then validate that auto backups to master are set

1. Also, WIFI settings.

3. Remove tracked files

# List git-ignored files
$ git ls-files . --ignored --exclude-standard --others

# List untracked files
$ git ls-files . --exclude-standard --others

git update-index --assume-unchanged path/to/file
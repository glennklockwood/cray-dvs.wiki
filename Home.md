This repository contains a snapshot of the Cray DVS repository at some arbitrary point in time.  It is updated on a best-effort basis, and the commit history of the upstream repository is squashed before pushed here.  The exact process by which that happens is


    $ git clone git@whatever.com:dvs/dvs ./cray-dvs
    $ git clone git@github.com:glennklockwood/cray-dvs ./cray-dvs-github
    $ rsync -avP --del --exclude=.git ./cray-dvs/ ../cray-dvs-github/
    $ cd cray-dvs-github
    $ git add -A
    $ git commit ...

If you would like access to the official Cray DVS repository with the full commit history, you should contact your Cray representative.
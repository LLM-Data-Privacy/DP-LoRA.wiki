## Connecting to CCI
To connect to the CCI, there are multiple landing pads that you can SSH to.
* blp01.ccni.rpi.edu
* blp02.ccni.rpi.edu
* blp03.ccni.rpi.edu
* blp04.ccni.rpi.edu

Command Example
ssh username@blp01.ccni.rpi.edu

It will then prompt you for a password and then you can press 1 for a mobile push notification on Duo for authentication.


## Enabling Proxy
This allows us to access online repositories and build software.

Commands to use in command line
* export http_proxy=http://proxy:8888
* export https_proxy=$http_proxy

## File System
home
* 10 gB quota across all members
* store files that are used by or during interactive sessions

personal barn and barn-shared (shared among group members)
* 25 GiB storage space quota across all members in group
* never automatically purged of old files
* space to store the working data of the project
* ex. application files, data sets and other working data

scratch and scratch-shared
* no storage quota
* temporary staging area for performing computation
* periodically be purged of files that have not be accessed in more than 56 days

## Connecting to Cluster
ssh nplfen01

## Scheduling Jobs
Interactive session - fast access to gpus for debugging
*salloc -t 100 --gres=gpu:4
*ssh "$SLURM_JOB_NODELIST"
-t is the time you expect your job to complete under
--gres=gpu:4 number of gpus requested

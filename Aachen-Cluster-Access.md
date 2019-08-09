**Deprecation warning: Aachen cluster switched their queue management system from LSF to Slurm. Most likely these instructions below don't apply anymore.**

## Connect
### Connect to RWTH VPN
Install Cisco anyconnect and connect to `vpn.rwth-aachen.de`

Choose group `webvpn-rwth`

Username: `hn217262`
### SSH to cluster
`ssh -l hn217262 cluster.rz.rwth-aachen.de`

More info [here](https://doc.itc.rwth-aachen.de/display/CC/Login+via+ssh)

## Update Repo
`cd RLaSpa` and `git pull`

### First test on the `login-g` node
First let the job run for a few minutes on the login node.
`ssh login-g`

This can be done be directly executing the bash script `./run_job.sh tunnel cvae`.

### Submit to Production Node
`ssh cluster`

Submit a job with: `bsub -P um_dke -M 12288 -W 99:00 -o job_output.tunnel -J tunnel -gpu - "run_job.sh tunnel cvae"`
* `-P` : specifies that this project is affiliated with DKE
* `-M` : requested amount of memory in MB
* `-W` : maximum running time in [hour:]minute, e.g. 90 minutes is 01:30
* `-o` : output file of the running the job, it is created after the job finishes and includes a summary of the job that was run (start time, used resources, etc.), and all console outputs.
* `-J` : job name, better name it with experiment setup
* `-gpu -`: request a GPU machine. When only requesting CPU, remove this argument.
* `"run_job.sh arg"`: the bash script to be run, and the parameter fed to it. Script `src/learning/experiment_arg.py` will be run.

After submitting the job, you will see the following output:
> Info: Usergroup set to "p_um_dke" due to given project name "um_dke".

> Job <ID> is submitted to queue <ih>.

General info about job submission [here](https://doc.itc.rwth-aachen.de/display/CC/Submitting+a+job#Submittingajob-JobSubmission)

## After Submitting Jobs
Monitor jobs with: `bjobs`

Kill a job with: `bkill [job_ID]`

Retrieve files by `scp -p ssh /home/user/data hn217262@cluster-copy.rz.rwth-aachen.de:~/`
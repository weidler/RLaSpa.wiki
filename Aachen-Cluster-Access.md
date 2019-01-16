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

## Submit Jobs
General info [here](https://doc.itc.rwth-aachen.de/display/CC/Submitting+a+job#Submittingajob-JobSubmission)

Submit a job with: `bsub -P um_dke -M 2056 -W 00:03 -o job_output.tunnel -J tunnel -gpu - "run_job.sh tunnel"`
* `-P` : specifies that this project is affiliated with DKE
* `-M` : requested amount of memory in MB
* `-W` : maximum running time, e.g. 90 minutes is 01:30
* `-o` : output file of the running the job, it will include 
* `-J` : job name, better name it with experiment setup
* `-gpu`: request a GPU machine
* `"run_job.sh arg"`: the bash script to be run, and the parameter fed to it. Script `src/learning/experiment_arg.py` will be run.

After submitting, there is the following output:
> Info: Usergroup set to "p_um_dke" due to given project name "um_dke".

> Job <ID> is submitted to queue <ih>.

### Job Script
See `/scripts` folder for the job scripts.

Important is the section `#BSUB -W 00:03` to control the max running time of the job.

### Test on the `login-g` node
First let the job run for 5 minutes on the login node.
`ssh login-g`

### Submit to Production Node
`ssh cluster`

## After Submitting Jobs
Monitor jobs with: `bjobs`

Kill a job with: `bkill [job_ID]`
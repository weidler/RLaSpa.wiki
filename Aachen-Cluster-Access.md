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

Submit a job with: `bsub < PATH_TO_JOB_SCRIPT`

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
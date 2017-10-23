The compute cluster is an SGE grid: a group of nodes meant for executing your code and one central machine called `gridmaster` that distributes jobs to those nodes.  
## Gridmaster commands
Submit jobs with `qsub my_script.sge`  
Delete jobs with `qdel unique_job_name` or `qdel job_id_number`  
Display the status of your jobs with `qstat` (use `qstat -f` for more details)  
Display active jobs from all users with `qhost -j`  
Log on to a node directly with `qlogin -q [queue]`
## SGE script
In its most basic form, an SGE script looks like this:

    #!/bin/sh
    #$ -N unique_job_name
    #$ -cwd
    #$ -S /bin/bash
    #$ -q multi.q
    python my_script.py

Let's walk through it line by line.  
`#!/bin/sh` is the shebang line. This is the absolute path to the interpreter for this script.  
`#$ -N [name]` adds a unique name for our job. All the SGE instructions start with `#$`  
`#$ -cwd` means use the current working directory. Set a different one with `#$ -wd [directory]`  
`#$ -S [path]` points to the shell the node will use for this job. This will generally be bash.  
`#$ -q [queue]` specifies what queue to submit our job to.  
The MPI cluster has 2 queues available to everyone:  
`single.q` for singlethreaded jobs (nodes 003 to 008)  
`multi.q` for multithreaded (parallel) jobs (nodes 009 to 012, and 020)  
You can also submit to a specific node, e.g. `-q single.q@[address of node]`  

`python my_script.py` is the actual command we want to run on the node. This line is not an SGE instruction and does not start with `#$`. In this example we execute a Python script, but it could be any program on the cluster. If you really hate yourself you can even run Matlab using `/usr/local/bin/matlab -nodisplay -nodesktop -nosplash -r "run('my_script.m');"`

### Optional
`#$ -p [priority level]` sets the priority for your job. The default is 0.555, so if you set it lower, other jobs will be run before yours. Setting priority higher than 0.555 is not allowed for most users.  
`#$ -o [filename]` renames the default output file.  
`#$ -e [filename]` renames the default error file.  
`#$ -j yes` joins the output and error files. This sometimes makes it easier to debug code.  
`#$ -M [email address]` sets your an email address. This is rarely useful at the MPI.  
`#$ -m [options]` specifies when to send emails (in case you've set an email address). Options are `b`, `e`, `a`, and `s`, for begin, end, abort, and suspend.  
`#$ -pe smp [number of slots]` lets you specify parallel environments. This lets your job take up multiple slots one a node. If you plan to use all the cores on a node, you can take all its slots to prevent other jobs from using the cores you want to use. Nodes 009-012 have 2 slots each, 020 has 9 (so roughly 1 slot per 10 cores).

If you want to know more about the cluster, [look here for extra information.](http://maxintra.mpi.nl/TG/Computer_infrastructure/calculation/grid-engine/how-to-use-the-cluster-with-son-of-grid-engine) (Only accessible from inside the MPI network.)
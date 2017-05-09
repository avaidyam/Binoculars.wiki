# PatchSurfer Deployment

* the binary files are on `/kihara-web/www/PatchSurfer-beta`
* Perl scripts to run the current server are on `/kihara-web/www/patchsurfer2.0/`
* add functionality of periodically (maybe monthly reference pocket database update), like `http://kiharalab.org/3d-surfer/`

----

# Kihara Lab Info

* Monitor: `http://sbmonitor.bio.purdue.edu/ganglia/`
* Amigo: `http://amigo.geneontology.org/amigo/term/GO:0005524`
* Gene Ontology: `http://geneontology.org/page/ontology-structure#termstru`
* Uniprot DB: `http://www.uniprot.org/downloads`
* Code: `/bio/kihara-web/www/webdklab/website_software`
* PFP/ESG Genomes: `~shared/kegg_0307/ftp....`
* Database: `mysql -u kihara -p <removed> [GO_201401]`

----

# Kihara Lab LZerD

The shell script only runs non-parallel LZerD. I have a python script that runs LZerD_mpi but I will send you the non-parallel version first.
Below is the path to the non-parallel LZerD binaries, run script, and some example files: `/net/kihara/lxpeters/Projects/lzerddistribution`

At the top of "runlzerd.sh", comments indicate the location of the source code. If you look at the log files you can see that lzerd took between 35,000 and 87,000 seconds! To save time for testing you can change the GETPOINTS -cut argument to 1e-03 or 1-e02 (more coarse-grained).

There are 3 pairs of receptors and ligands:
1PPE_r_b.pdb 1PPE_l_b.pdb
4eig_r.pdb 4eig_l.pdb
4lde_r.pdb 4lde_l.pdb

The files ending in _01.inv, _cp.txt, .gts, .pdb.ms, and .out are intermediate fies.

The LZerD mpi code is in the same directory/Makefile as the non-mpi code.
There is actually a weird bug I found. (although maybe it isn't relevant anymore - for a while some of the machines were running 12.04 and others were running 14.04).
On 12.04, the command has to be "mpirun.mpich /net/kihara/jmesquiv/bin/LZerD_mpi ..." (it will not run without an absolute path)
On 14.04, the command has to be "mpirun.mpich LZerD_mpi ..." (it fails given an absolute path)

Another issue handled in my python script is that without a machinefile, there was some sort of ssh/localhost error. So for example "giraffe.machinefile" would contain the text "giraffe"

mpirun.mpich -np 8 -machinefile giraffe.machinefile LZerD_mpi ...

----

# Kihara Lab Info

* servers: `http://monitor.bio.purdue.edu/ganglia/?c=Kihara%20Lab&m=load_one&r=hour&s=descending&hc=4&mc=2`
* server code: `/bio/kihara-web/www/webdklab/website_software`
* jobqueue: `/bio/kihara-web/www/webdklab/website_software/Job_Queue`
* amigo: `http://amigo.geneontology.org/amigo/term/GO:0005524`
* geneontology: `http://geneontology.org/page/ontology-structure#termstru`
* uniprot: `http://www.uniprot.org/downloads`
* PFP/ESG Genomes Location: `shared/kegg_0307/ftp….`
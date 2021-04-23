.. _fmriprep:

===========================
Preprocessing with fMRIprep
===========================

.. raw:: html

    <style> .blue {color:blue} </style>
    <style> .red {color:red} </style>

.. role:: blue
.. role:: red

Once you’ve converted your fMRI data to BIDS, you can begin preprocessing the data using fMRIPrep (`Esteban et al 2019 <https://doi.org/10.1101/306951>`_). FMRIprep is a BIDS App—a tool specifically designed to capitalize on the standardized format and rich metadata of BIDS. 

Each version of fMRIPrep is released as a `Docker <https://www.docker.com/>`_ container (an encapsulated software environment containing all dependencies). 

To run fMRIPrep on **BLADE??**, we use `Singularity <https://www.sylabs.io/docs/>`_ (`Kurtzer et al 2017 <https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0177459>`_) instead of Docker. 

The fMRIPrep Docker image can be converted to a Singularity image for use on the server by running Singularity’s build command on Poldrack Lab’s fMRIPrep Docker image on Docker Hub:

.. code-block:: bash

  $ singularity build fmriprep-v20.2.0.simg docker://poldracklab/fmriprep:20.2.0

NOTE: At IDOR, Singularity images have been made for us! The sample scripts use Singularity images that already exist, so you do NOT need to build your own fMRIPrep Singularity image. 

Running fMRIPrep
================
The ``slurm_fmriprep.sh`` script (which you can find in the :blue:`code/preprocessing/` directory) will run fMRIPrep on the cluster using the Slurm scheduler. It first runs fMRIprep for an individual subject, and then defaces the preprocessed "template" T1w image that is output by fMRIPrep. 

This script will use the following two scripts:

* ``run_fmriprep.sh`` (this runs fMRIPrep)
* ``deface_template.sh`` (this defaces the template T1w) 

*Before running for the first time*
-----------------------------------
* Customize your fMRIprep command line argument by understanding all the different options in the `fMRIPrep documentation <https://fmriprep.readthedocs.io/en/stable/usage.html>`_!

* Open ``slurm_fmriprep.sh`` and update the array number to list the subjects you want to run through fMRIPrep. You can run multiple subjects in parallel by using arrays (e.g., #SBATCH --array=001,002,003,004).
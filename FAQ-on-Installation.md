# Failure to Import Tensorflow
Please refer to the following thread.
https://stackoverflow.com/questions/43558707/tensorflow-importerror-libcusolver-so-8-0-cannot-open-shared-object-file-no

# Concerning xssp, do we need to install its database?
No. As NucleicNet only calls the "mkdssp" function to featurise secondary structure of proteins, there is no need to download the whole xssp database.
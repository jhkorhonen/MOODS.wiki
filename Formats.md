## Sequence formats



## Pattern formats

### PWMs and score matrices

For standard PWMs represented as count or frequency matrices, MOODS uses the JASPAR raw position frequency matrix (`.pfm`) format. A `.pfm` file consist of four rows, specifying the counts or frequencies for nucleotides A, C, G and T, respectively:

    10.00  12.00   4.00   1.00   2.00   2.00   0.00   0.00   0.00   8.00  13.00
     2.00   2.00   7.00   1.00   0.00   8.00   0.00   0.00   1.00   2.00   2.00
     3.00   1.00   1.00   0.00  23.00   0.00  26.00  26.00   0.00   0.00   4.00
    11.00  11.00  14.00  24.00   1.00  16.00   0.00   0.00  25.00  16.00   7.00

In the command line tool, PWM input files are specified with parameter `-m`: `python moods_dna.py -m [filenames]`. MOODS will automatically convert PWMs to log-likehood scoring matrices.

Alternatively, arbitrary additive scoring matrices can be given as input with the parameter `-S`.


### First-order PWMs
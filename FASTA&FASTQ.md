These are ordinary text-files (editable for example with the Linux nano editor).
They contain either nucleic acid or amino acid sequence data.    
***    
**FASTA**    
Example FASTA from NCBO (Accession number SRR4293100)   
    >SRR4293100.1.1 1 length=151    
GCGTTCCGCCGAATTTATATCGCCACATCACGCGACTCCCTGGCTGTATTGCGCCGGTTTTTGCCACATCGGCCATATTCATCATCAGACGCGGCGCCATCTGAAAAGGGTTAACCCCGGAATCCGGTTCCTGTACCACTTCACCGGCAAT   
    >SRR4293100.1.2 1 length=151    
AGTTTATGGCGGGCGATCGGACGCTGCAAAGTTCGCGAGAGGCGCCGAAAGCCTGGATTGAGGAAGCGCGTAAACGCGGCCTTAAGGTGGGCGAACAGTTAACCTTTGCGACAATGACGTTTGCCGGCGATACGCCGCAACTGGCTAGCGT   
     >SRR4293100.2.1 2 length=150   
ATCTGTGGGTGCCTAACTTTGGCGTGCAGGAGTTTATGGGCTACTCCGAACAGATGCTGGAGGTTTTCCCGCATAACTGGACGTTCGAGGACGGCTATATGCATCCGGGCGACAAGCCAGGACTGGGCATTGAGTTCGATGAAAAACTGG   
    >SRR4293100.2.2 2 length=151   
ACAATGCCCGCAACTGATCACCGGATCGACCGCCACCCGTTCTCCTATCCTCGCACTATTAATATCGTCGCCTACGGCGTCAATGAAGCCGAAAAATTCGTGGCCAATCACGCGGGGATATTTTGCGAAAGGATTATGTCCCCGATAAATA    

The first line is a comment line and usually contains a sequence identifier and other useful information e.g. in this example the length in bases. Following the comment line is sequence data either the alphabetic code representing amino acids (for protein data) or bases (for genomic data). This is a simple flat-file format and contains no sequence quality information.       
More about this format [here.](https://en.wikipedia.org/wiki/FASTA_format)   
  
**FASTQ** is very similar except that each record consists of 4 lines (one of which reflects the quality of the sequence)      
Reads from the fastq file have the following format:   
    @HWUSI-EAS300R_0005_FC62TL2AAXX:8:30:18447:12115#0/1   
    CGTAGCTGTGTGTACAAGGCCCGGGAACGTATTCACCGTG   
    +HWUSI-EAS300R_0005_FC62TL2AAXX:8:30:18447:12115#0/1   
    acdd^aa_Z^d^ddc`^_Q_aaa`_ddc\dfdffff\fff   

Each read is composed of 4 lines. The first and third are title information relating sequencer-specific data, and generally can be disregarded._


***


_The second line is the nucleotide read, including ligated barcodes if used. The fourth line is sequencing quality encoded as letters. This quality-encoding is specific to the sequencer version and type._
_The ﬁrst and third lines (beginning with @ and + respectively) are unique identiﬁers. The second and fourth lines of the FASTQ record are the nucleotides and qualities of each cycle in the read. This information is given in 5’ to 3’ orientation as seen by the sequencer. A letter N in the sequence is used to signify bases that the sequencer was not able to call. The fourth line of the FASTQ record encodes the quality (conﬁdence) of the corresponding base call. The quality score is encoded following one of several conventions, with the general notion being that letters later in the visible ASCII alphabet_
_!"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNO PQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~_
_are of lower quality. Both the sequence and quality scores may span multiple lines_

More about this format [here.](https://en.wikipedia.org/wiki/FASTQ_format)    
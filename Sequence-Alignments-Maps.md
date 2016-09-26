The first form of these files that we will consider is the **SAM** file.  
THis is a text-format file that is easily viewable by humans in a text editor.  
It relates sequence data to a reference sequence.   
Ref: _H. Li, B. Handsaker, A. Wysoker, T. Fennell, J. Ruan, N. Homer, G. Marth, G. Abecasis, R. Durbin: The Sequence Alignment/Map format and SAMtools. In: Bioinformatics. 25, 2009, S. 2078, doi:10.1093/bioinformatics/btp352    

SAM files being pure text do not take advantage of computer data compression or indexation techniques. They can be converted to a **BAM** file format which does and given that genomic data can be quite large this can offer considerable advantages in both storage and computational manipulation of the data. BAM is a binary format an so cannot be read using text-editors or the humble 'cat' command. Instead we need to use a program like Samtools to view it's contents.  

CIGAR scores explanation here....    

http://genome.sph.umich.edu/wiki/SAM   
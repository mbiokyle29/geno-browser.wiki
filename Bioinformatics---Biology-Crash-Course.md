# Bioinformatics and Biology crash course
I will try to keep this as brief and effective as possible. My plan is to outline some of the fundamental biology and genetics that are relevant, and then build the bioinformatics on top of that (probably through a tour of different types of data that we will likely encounter along the way). I am aiming for an introductory biology class level here. If I under/over shoot anyone’s level of knowledge understanding please let me know!

## Its all about the code
**DNA** (or *deoxy-ribonucleic* acid for bonus points) is the basis of all life on this planet, baring a few exceptional cases. The **DNA** of an organism is it's source code, to use a really cheesy example. Every cell in our body has a full-**ish** copy of this source code, which it keeps locked away inside it's nucleus (*Private git repo with controlled access*). The DNA itself is double stranded, with links formed between the two strands. There are only four possible (*except edge cases*) DNA characters, or **bases**. They are:
+ A (*adenine*)
+ T (*thyamine*)
+ G (*guanine*)
+ C (*cytosine*)

A's and T's will form a pair (across the two strands) as will G's and C's. For our purposes A's will never pair with anything else in DNA (*more edge cases!!!*). The nice thing about this rule is that even though DNA has two different strands, we only need to know one to determine the other!

so if we have a sequence like:
````
ATCGGGCCC
# We know that the other side is:
TAGCCCGGG

# A really bad diagram of how it would look is:
ATCGGGCCC
|||||||||
TAGCCCGGG
````

The main job of DNA is to store information about the construction of proteins. Proteins are the main functional bodies of a cell, and they are what actually **DO** cellular work. There are proteins that breakdown nutrient molecules into other molecules (think glucose/sugar to **ethanol**), proteins that give the cell structure, there are even proteins that help make or destroy other proteins.

## Amino Acids
Proteins are chains of 10s to 100s to 1000s of amino acids linked together. There are technically 500ish known amino acids, but us humans only use about 21 of them. There is a direct translation from DNA to amino acids. This is how the DNA stores the protein coding information. The rule is that three DNA bases code for one amino acid. 
````
# So if our DNA sequence is:
ATT TTT TTT CGC
# We would get 4 amino acids!
X Y G H # Amino acids have one letter prefixs, dont worry too much we likely wont touch this

````
I am sure you are all familiar with the term gene, but what a gene really is is a sequence of DNA that 'codes' for a protein. Genes have alot of different parts and pieces that can get kind of complicated, but it is best to generalize the parts as: **signalling** and **coding**. Sections of DNA that contain the sequence of DNA triplets (*codons*) of the protein are **coding** sections. The coding section (*CDS*) is flanked on each side by **signalling** sections. These are big flags that say **HEY THERE IS CODE FOR A PROTEIN HERE** and **OKAY THATS THE END OF THIS PROTEIN**.

So basically:
DNA(*A,T,C,G*) can be translated, as triplets or codons, into amino acids which are proteins.

But the DNA is locked up inside the nucleus! How could it possibly be used to make all these proteins?!!!

## RNA
**RNA** (or *ribonucleic acid*) is another molecule that is closely related to DNA in both structure and function. It is single stranded and has the same base concept as DNA. The only difference is that RNA has *Uracil* instead of *Thyamine*. So:
+ A (*adenine*)
+ U (*uracil*)
+ G (*guanine*)
+ C (*cytosine*)

U's and T's are basically the same thing so don't stress it too much!

**RNA** acts as the messenger between DNA and Amino Acids. When a cell wants to make a certain protein, it produces RNA copies of DNA which codes for that protein. It then sends those RNA copies out of the nucleus to the cellular machinery that actually assembles the amino acids. So the RNA acts as the messenger! Unsurprisingly these RNA messages are called **Messenger RNAs**, or **mRNAs** for short. There are other kinds of RNAs that we wont worry about.

So to sum it up:
DNA ---> RNA ---> Amino Acids
````
ACT TTT GTG CGC ---> ACU UUU GUG CGC ---> X G H P
````

## Now it gets interesting
This little chain of events is the basis of biology and a bunch of other *-ologies*. It actually has a name!

**THE CENTRAL DOGMA OF BIOLOGY**

For  along time this was the status quo if you will. No one believed that anything else ever happened. Well as always with biology, more edge cases! 
Thanks to some really smart scientists, who may or may not have been from the UW, and may or may not have been founding members of the McArdle Lab that may or may not be the place that our customer... yeah you get it.
Anyway Howard Temin (*take a look at the name of lakeshore path next time your there*) figured out that some viruses actually keep their genome stored as RNA and can convert it back into DNA. So central dogma out, edge cases in. But why do we care? Well you probably dont! But the point of this section is that just about everything in biology has a counter example, but you will see later that this sort of thing really helps us. Also I wanted to point out that UW has a long list of huge accomplishments in this field that we can and should brag about.

## Sequencing
Sequencing is what ties all of this together in a nice package. It is all fine and good that the cell has this cool code, but if we can't read it we are pretty lost. The point of sequencing is to read the DNA and/or RNA from a cell. We want to get from tiny molecules in the nucleus to a nice big file full of A's T's C's and G's. These days everyone is using Next Generation Sequencing or **NGS**. I suppose it doesn't make sense to call it **Next Generation** with out talking about what the first generation was. The first generation sequencing was usually refereed to as Sanger sequencing. It was a long slow process, but it was able to sequence long stretches of DNA. We usually refer to any piece of sequenced DNA as a **read**. Sanger sequencing has a read length of about 500-800 bases. So when you do sanger sequencing you get 800 bases pairs worth of information. I am not going to go into the biochemical aspects of sanger sequencing (*unless you really want to know*).

Now we have **NGS**. With **NGS** we get much shorter reads, usually 50bp to 100bp in length. That might seem like a downgrade, but the good thing about NGS is that we get tens of thousands of these reads. Sanger only got us one long one! 

## Finally A Computer Is Actually Involved!

We now have in our digital possession 50 thousand some 50bp sequences. All we really know about them is that they came from organism A. We don't know where in the genome these reads came from or anything else about them really. Lucky for us, some other people have already sequenced the entire genome of organism A.

**DIGRESSION**

Organism A's reference genome will be stored in a FASTA file. The FASTA file is one of the simplest kinds of bioinformatics files. It has two parts.
+ 1 An identifier line
+ 2 The actual sequence
````
> Organism A Reference Genome
AACTACACGACGTTGGGGGGGATCGAC...
ATAGCATGGATCGATCGATGCATGCTA...
````
Some times the entire sequence will be stored in a single line (so there are two lines in the whole file) or will be split with 30 some bases per line. I am in the one line camp, but it doesn't really matter! Our genome browser will need to display fasta files, but there are not really things of interest! All of the interesting stuff will stack on top of the fasta *track* (*track* is UCSC terminology). No matter how interesting some data maybe, if you don’t have a reference for it, it's meaningless.

**END OF DIGRESSION**

 We take all of our reads, the reference genome for organism A, and a nifty program called a short read aligner, and **TADA** we now have aligned reads! The short read aligner took each one of the short reads, and figured out where in the genome that read came from:
````
reference: ACATGCATGCATCGAGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGCAGTAGCTAGCATGACTAGCTAGACTACG
read:                     GGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGGG
````
Now the question is: if we already know the sequence of organism As entire genome, why are we sequencing at all! Sequencing for the sake of sequencing happens a lot less these days, but it does still happen. Mostly because when we say an organisms genome has been sequenced, we basically are saying about 90% of it has been sequenced. There tends to be diminishing returns with sequencing, and some stretches of DNA are difficult to sequence for a number of reasons. The best way to sum it up is to say that if you download the Human Genome Chromosome #1 (or any) from UCSC and pop it open in your favourite text editor, you are going to see a whole bunch of:
````
NNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNACGATCGACTAGGACNNNNNNNNNNNNNNNNGGGGGGGGGGGGGGG
````
The N base is not actually a base, but a made up one that says "We don't know it!". So there are still some people trying to find all the N's, or do other not important to this project things (you can look up de novo assembly, contigs, etc).

One very important piece of information that we can get from just plain old DNA sequencing (*still NGS here*) is **SNPs**. SNPs (or *single nucleotide polymorphisms*) are a fairly common form of DNA mutations. Consider base number 1000 of the human chromosome 1. 99% of people sequenced have a T at that position. But upon sequencing Jim's DNA we find that he has an G (When I say has a T or has an A I mean has an A-T or G-C). Jim has a SNP! Short read aligners are smart enough to detect these, and other forms of mutations in the DNA. So we can sequence DNA using NGS techniques, and from that we can detect mutations! Mutations lead to new and exciting things and are the basis of evolution! So yes we want to know!

**DIGRESSION**

 SNPs represent our first example of something we might want to **VISUALIZE**! SNP information can be *pulled out* of aligned reads and formatted into a .vcf file, short for variant call format. I won't throw this one at you cause it is pretty complex. But it will be something we will want to support.

So we have our reference track, we want to overlay the vcf information as another track and show the mutation that is happening in the DNA! Cool!

**END OF DIGRESSION**

I hope I am getting the idea across about fasta tracks and interesting data tracks. It is going to get pretty complicated now so hold on!

## ChIP Seq and RNA Seq
These two guys are the bleeding edge of sequencing methods, and provide us with some really cool stuff to look at. I will start with RNA seq because it is a bit more simple. If you remember way back to the first section, messenger RNA is what actually makes proteins get made. We are always interested in what proteins are being made. But proteins are really hard to measure. The next best thing is to measure the amount of messenger RNA present that codes for a given protein. This is actually the best indicator of what a cell is trying to do at any given time. We know we can sequence DNA (I know I haven't really said how) and we also know that some viruses can convert RNA back into DNA. Some smart person hijacked a virus, and used it to convert all the messenger RNA in a cell back into DNA. Sweet sweet sequence-able DNA! This is the basis for RNA seq!

So the end product is the same (50,000 short reads) the information we can get from the data is much much much more interesting!

**DIGRESSION**

I have talked alot about reads! and they are super duper important. Reads will almost always come to us in the form of .fastq files. These are like fasta files, but contain quality information for each base in the read. The quality information is generated by the sequencing machine, and is a measure of how sure the machine was that the A in position 10 was actually an A. Here is an example of a read in fastq format:

```` 
@INFORMATION ABOUT THIS READ                                     # this is info, like the > line
GATTTGGGGTTCAAAGCAGTATCGATCAAATAGTAAATCCATTTGTTCAACTCACAGTTT     # this is the sequence
+                                                                # this is the dumbest line ever!
!''*((((***+))%%%++)(%%%%).1***-+*''))**55CCF>>>>>>CCCCCCC65     # this is the quality info
```` 

That weird line at the bottom is the quality scores. There is one for each base in the read.
These are all the possible values, with ! being the lowest quality (probably wrong) and ~ being the best

````
!"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~
````

Knowing how and why the quality scores are what they are is not in the scope of this. Last thing about fastq files, they can be HUGE! I am talking 50GB per file. Remember we get 50,000 reads and we need four lines per read

**END OF DIGRESSION**

Back to RNA seq! We just finished aligning all of our reads. Remember we sequenced RNA (sort of) so all we should have gotten was sections of coding DNA. Let's think about one gene, Gene A. We know where gene A is in the genome, we would expect that if the cell was making a lot of protein A (from Gene A), there would be a lot of Gene A Messenger RNA around (because of biology). Following this logic, we would expect to have sequenced a lot of these Gene A Messenger RNAs. Since we aligned all of our reads, we can do a simple count of how many of our reads aligned to the coding section of Gene A. We just got a pretty accurate measure of how much of a specific protein a cell was making! Since we want to look at all of it, we generate a depth score for every position in the genome. We can visualize that and see huge peaks perfectly lined up with coding sections and it's super cool. 

I jumped onto the UCSC Genome browser and simulated some RNA seq data results.

![](http://i.imgur.com/LnRzXE8.png)

There is a lot going on here but I think you guys are ready. We can actually see three different tracks here. On the top can see something like this:

````
KMC67a72:       | 300        | 400     | 500 ......................
````
This track is our fasta track. We are zoomed out pretty far, so instead of being shown the sequence of bases, UCSC just shows us the number or position that we are at. JBrowse and others do similar things, so we probably need to deicide how we want to do it. But anyways that is our fasta track. It is important to have but doesn't really do anything intersting.

The next track is that big black block. That is our simulated RNA seq data, in wig format. Lets talk about the file format first. This one is basically a UCSC defined format, and not necessarily something we need to support or be as strict about. This is one of the real pain in ass points.

````
# example.wig
track type=wiggle_0 name="Example Wig - Ebola" description="Some simualted rna seq data in wig format"
fixedStep  chrom=KM034562v1  start=1000  step=1
1
15
100
.......
````
Starting from the top we have the header. As usual this area defines some information about the file as a whole. I have presented a very simple example, but there are a bunch of other different options you can include here. Please don't even read these. These are the problem.
- autoScale         <on|off>                             # default is on
- alwaysZero        <on|off>                             # default is off
- gridDefault       <on|off>                             # default is off
- maxHeightPixels   <max:default:min>                    # default is 128:128:11
- graphType         <bar|points>                         # default is bar
- viewLimits        <lower:upper>                        # default is range found in data
- viewLimitsMax     <lower:upper>                        # suggested bounds of viewLimits, but not enforced
- yLineMark         <real-value>                         # default is 0.0
- yLineOnOff        <on|off>                             # default is off
- windowingFunction <mean+whiskers|maximum|mean|minimum> # default is maximum, mean+whiskers is recommended
- smoothingWindow   <off|[2-16]>                         # default is off
- transformFunc     <NONE|LOG>                           # default is NONE

The second line defines the format of the actual data. We have two options here, fixed step and variable step. With fixed step you specify a starting position and a step size. What follows this is a list of numbers. As you might guess, those numbers represent the height of the peak at that position! So starting at 1000, with a step size of one, we are specifying the depths of position 1000,1001,1002,1003.... We are not limited to step size of 1. If we chose ten, we would then be saying that the height of the peak from 1000 to 1009 is 1. Variable step is a bit more complex.
````
variableStep chrom=KM034562v1 span=150
1000 10.0
1300 12.5
````
We now have two number per line. The first is the starting position, and the second is the height (*sometimes just refereed to as score*). Combine those two with the span that we set, we can see that we are specifying that position 1000 to 1149 has a height of 10. Each wig file only gets one header line (name description etc) but you can specify multiple different step blocks.

Our final track is that blue block that is labelled NP. This track is an annotation track. There are multiple different formats for these kinds of files, and they can be a pain in the butt as well. The goal of these tracks is to document interesting sections of the genome. In this case the blue block represents a gene. The thinner sections are the signalling parts (*remember up above*) and the thicker part is the coding section. This kinds of files are in a similar category with the fasta files. Important for reference, but not necessarily interesting.

To tie all of this together, we have our reference track, and our gene annotation track (which depends on the reference) all set up. We then overlay our wig track with our RNA seq wig data. We see a huge peak in the coding section of that gene. We now know that our sample that we did RNA seq on was actively producing that protein. This is huge!

## ChIP Seq
This is a bonus section. The point of this is to show another awesome way that DNA sequencing results can be used to tell us really interesting things! I need to briefly talk about immunology first. Your body produces trillions of antibodies. Antibodies are special proteins that bind to things. That might sound simple, but the cool part is that they show specific binding. Your body is able to produce an antibody that specifically binds to any know matter on this earth (*more or less*). Biologists have really taken advantage of this, and have developed many ways to use antibodies as tools. The basic idea is that you have a vial full of millions of different proteins. You want to know if any protein X is in said vial. You also have an antibody that you know specifically binds to protein X. You also know that if this binding happens in a vial, the antibody+protein X **separates** out of the rest of the stuff. Think back to general chemistry and precipitation. This is basically the same thing.

So we have this cool way of separating out specific proteins from a bunch of other junk. The final necessary point is: many really interesting proteins can attach to DNA. Many of them attach at specific and relevant points in the genome. We want to know where these proteins bind, and what about the DNA at those points makes the binding happen. So we break out our antibody, and separate out our protein. But remember, the protein is bound to DNA now, so we get DNA (*we break up the DNA into tiny pieces so this works well*).

![](http://ccg.vital-it.ch/chipseq/doc/ChIP-Seq_Workflow.medium.gif)

This might make a bit more sense. We don't actually see the antibodies here, but step **2** is immunoprecipitation, which is what I was talking about with the antibodies. The point is that we can sequence all these short reads that were bound to the protein, and figure out what kinds of DNA sequences that the protein likes to bind too. We visualize this data in the same way, using wig files to show peaks (sections with a high depth or score) where we have lots of reads aligning too. This is probably the coolest example I have.

## Wrap up

I want to talk about one more file format that is super important in all of this. If you remember our sequencing reads were in FASTQ format (the four lines per read one with goofy quality scores). Fastq files store our UNALIGNED reads. They contain no information about where that read aligned too (*remember we used our short read alignment program to find where the read matched the reference*). Our last important file format is the SAM/BAM format. SAM stands for **S**equence **A**lignment **M**ap and BAM stands for **B**inary SAM (It is just a compressed form of SAM).

Here is what a SAM file looks like:
````
# example.sam
@HD     VN:1.0    SO:unsorted
@SQ     SN:KM034562v1    LN:1002312
@RG	ID:UM0098:1	PL:ILLUMINA	PU:HWUSI-EAS1707-615LHAAXX-L001	LB:80	DT:2010-05-05T20:00:00-0400	SM:SD37743	CN:UMCORE
@RG	ID:UM0098:2	PL:ILLUMINA	PU:HWUSI-EAS1707-615LHAAXX-L002	LB:80	DT:2010-05-05T20:00:00-0400	SM:SD37743	CN:UMCORE
@PG	ID:bwa	VN:0.5.4
1:497:R:-272+13M17D24M	113	1	497	37	37M	15	100338662	0	CGGGTCTGACCTGAGGAGAACTGTGCTCCGCCTTCAG	0;==-==9;>>>>>=>>>>>>>>>>>=>>>>>>>>>>	XT:A:U	NM:i:0	SM:i:37	AM:i:0	X0:i:1	X1:i:0	XM:i:0	XO:i:0	XG:i:0	MD:Z:37
19:20389:F:275+18M2D19M	99	1	17644	0	37M	=	17919	314	TATGACTGCTAATAATACCTACACATGTTAGAACCAT	>>>>>>>>>>>>>>>>>>>><<>>><<>>4::>>:<9	RG:Z:UM0098:1	XT:A:R	NM:i:0	SM:i:0	AM:i:0	X0:i:4	X1:i:0	XM:i:0	XO:i:0	XG:i:0	MD:Z:37
19:20389:F:275+18M2D19M	147	1	17919	0	18M2D19M	=	17644	-314	GTAGTACCAACTGTAAGTCCTTATCTTCATACTTTGT	;44999;499<8<8<<<8<<><<<<><7<;<<<>><<	XT:A:R	NM:i:2	SM:i:0	AM:i:0	X0:i:4	X1:i:0	XM:i:0	XO:i:1	XG:i:2	MD:Z:18^CA19
9:21597+10M2I25M:R:-209	83	1	21678	0	8M2I27M	=	21469	-244	CACCACATCACATATACCAAGCCTGGCTGTGTCTTCT	<;9<<5><<<<><<<>><<><>><9>><>>>9>>><>	XT:A:R	NM:i:2	SM:i:0	AM:i:0	X0:i:5	X1:i:0	XM:i:0	XO:i:1	XG:i:2	MD:Z:35
````
Pretty ugly huh... Well let's just try and get a sense of what is going on. As usual we have our header with all sorts of information about the file. Where it came from, what program was used to align it, what genome it was aligned to. All of these lines start with an @ and there is a whole bunch of junk you can have there.

The last lines are the actual alignments. There is one line per read and lines consist of **TAB** separated fields. A lot of bioinformatics files are **TAB** separated, which is something to consider on the whole tabs and spaces debate. Regardless of your opinions, many formats and programs in bioinformatics view tabs as a thing, and will likely break if they encounter a bunch of spaces instead of an actual *\t* character. We see some stuff here that we should remember like the sequence and the quality scores. The first field will often have a goofy name in it, which is the name of the sequencing machine that was used along with info about the sequencing of this specific read. There is a whole lot of other confusing stuff on here but I would say don't worry too much about it.

That is about all that I have at this point. Please add comments,questions etc! I am happy to add more and make changes.

## Code Examples
````perl
# Convert a sam alignment file into a multi fasta file
foreach my $line (grep(!/^@/, @lines))
{
	my @sam_fields = split("\t", $line);
	my $sam_seq = $sam_fields[9];
	my $outstring = ">fa conversion from $sam_file";
	$outstring .= $sam_seq."\n";
	append_file($output, $outstring);
}

# Example sequence object
use Sequence;
my $seq = Sequence->new(
	seq => "ATCGA"
);
say $seq->seq;
say $seq->length;

# Get an array of bases
my $ref = $seq->seq_arr;
foreach my $nt (@$ref)
{
	print "$nt";
}
say $seq->range(1,2); 
say $seq->base_at($seq->length);

## Parse a cigar string 
# Iterate through each 'Letter' of the cigar stack
foreach my $cigar (@cigar_stack)
{
	given($cigar)
	{
		# To handle S, or soft clipping values that appear only at the start and end of the cigar string
		# We do only one increment for a run of S's, Dont increment pointers b/c seq was clipped off
		when("S")
		{
			$inserting = 0;

			# Handle a starting softclip, increment the insertion for
			# The postion one before the start of the cigar alignment
			if(!$soft_clipping && $first)
			{
				# Set the nessecary flags
				$soft_clipping = 1;
				$first = 0;

				# If we are at base number 1, increment the I at last positions
				if($reference_pointer == 1)
				{
					$master_alignment{$genome->length}{"I"} += 1;
				}
				else
				{
					$master_alignment{$reference_pointer-1}{"I"} += 1;
				}
			}

			# Handle the ending softclip, increment the insertion for
			# The postion at the end of the cigar alignment
			elsif(!$soft_clipping && !$first)
			{
				$soft_clipping = 1;
				$master_alignment{$sam->cigar->end_pos}{"I"} += 1;
			}
		}

		# When a D is popped we have a deletion
		# Increment the deletion counter at this position in the reference
		# Incremenet the reference pointer
		# Do no increment the read pointer becuase this was a deletion (ie not in the read)
		when("D")
		{
			# Accouting
			$soft_clipping = 0;
			$inserting = 0;
			if($first) { $first = 0;}

			$master_alignment{$reference_pointer}{"X"} += 1;
			$reference_pointer++;
		}

		# When an M is popped we have a match/mismatch
		# Increment the counter for what ever base is at the position of sam read pointer
		# Increment both counters
		when("M")
		{
			# Accouting
			$soft_clipping = 0;
			$inserting = 0;
			if($first) { $first = 0;}

			$master_alignment{$reference_pointer}{$sam->sequence->base_at($read_pointer)} += 1;
			$reference_pointer++;
			$read_pointer++;
		}

		# When an I is poped we have an insertion
		# Similar to the S, we just increment the I atprior base (check if its the first)
		# and increment the read pointer
		when("I")
		{
			# Accouting
			$soft_clipping = 0;
			if($first) { $first = 0;}

			if(!$inserting)
			{
				if($reference_pointer == 1)
				{
					$master_alignment{$genome->length}{"I"} += 1;
				}
				else
				{
					$master_alignment{$reference_pointer-1}{"I"} += 1;
				}
				$inserting = 1;

			}
			$read_pointer++;
		}
	}
}



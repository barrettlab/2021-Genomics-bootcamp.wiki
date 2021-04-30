Detailed ISSR-seq Protocol
# I. Preliminary panel to test ISSR PCR Amplification

a. Isolated genomic DNA was diluted to **20ng/ul** before proceeding. This can be checked with nanodrop, but preferably using Qubit fluorometry.

b. First, test multiple primer motifs (from the University of British Columbia (Pharmawati et al. 2005)) must be tested on selected samples to determine which should be used for amplification.  

c. Choose 2-4 accessions from different populations as a panel to test all primers. ** ALWAYS** run a negative control, and a positive if you have previous samples that worked well.

d. The PCR reaction and conditions are below.

## ISSR PCR Reaction: 
```bash

10ul reactions:

5 ul		2 x PCR Master Mix
2.5 ul		H20
1 ul 		Single ISSR primer
0.5 ul		Betaine
1 ul 		DNA (diluted to 20ng/ul)

```
## Thermocycler Conditions:
```bash

95°C – 4min
94°C – 30s
50°C – 45s       x 30 cycles
72°C – 2min
72°C – 10min
4°C – hold

```

e. After amplification, all products should be run on a **1% agarose gel** to visualize banding.  

f. Successful ISSR amplification will have **multiple bands** with sizes varying from a few kb to as low as 200 base pairs.  

g. Once gel(s) have been run, determine which primers worked across all 2-4 samples used for testing, as these should be used for the rest of the experiment.  

Optional: You may want to try multiple primers in a single reaction as well, as long as they don’t form strong dimers (e.g. ACACACACACACYT  + TGTGTGTGTGTGYA)


# II. Full-Project ISSR PCR Amplification

a. Using the ISSR primers that were chosen, a PCR will need to be run for each sample with each primer This can easily be set up with a single 96-well plate. (e.g. 1 sample x 8 primers = 8 PCRs; 96 samples x 8 primers = 8 individual PCR plates, one per primer master mix).  

b. After PCR, products can be run on an a **1% agarose gel** to show amplification.  

c. The ISSR bands on the gel can be scored and used as dominant presence-absence data, however, that is not necessary for this protocol.

Caveat: running 8 x 96 individual amplicons on a gel can be exhaustive and wasteful. Instead, we suggest running a gel on the pooled amplicons for each sample from many primers (below).

d. Following PCR and gels, PCR product from each sample is **pooled** to have one pool per sample containing all products.  So if you used 8 primers in 10 ul reactions for each sample, then you will have 80 ul for each sample’s pool.

e. Pooled samples should be cleaned with a 1:1 bead cleanup to remove impurities, followed by two 80% ethanol washes.

f. Use the Qubit BR assay to determine DNA concentration.  

g. Pools should be diluted to **5ng/ul** to prepare for library preparation.

# III. Library Preparation of ISSR products
Library preparations can be made with preferred kits.  Some examples are below:
[NEBNext® Ultra™ II FS DNA Library Prep Kit for Illumina]( https://www.neb.com/products/e7805-nebnext-ultra-ii-fs-dna-library-prep-kit-for-illumina#Product%20Information)
[sparQ DNA Frag & Library Prep Kit]( https://www.quantabio.com/sparq-fraglibrary-prep-293)

a. We used the **Quantabio sparQ DNA Frag & Library Prep Kit** and reduced the reaction size from **50ul to 20ul**.  This kit uses a fragmentase in place of sonication, and is very efficient.

[Here is the manual/protocol]( https://www.quantabio.com/media/contenttype/IFU-122.1_REV_05_95194_sparQ_DNA_Frag_Library_Prep_Kit.pdf)



b. The optimal time for fragmentase was **3.5 minutes** for our pooled ISSR amplicon samples to have product between the target range of 300-500 bp.  

However, that time may vary depending on conditions.  A test should be run using a couple of samples to determine if 3.5 minutes results in the desired size and, if not, fragmentase time should be adjusted accordingly (more time = shorter library size).

Sequencing preparation
After libraries are complete, an agarose gel should be run to show successful amplification and product in the correct size range (300-500bp).  Libraries should be analyzed using a Qubit to determine DNA concentration.  If concentration is too low (< 1ng/ul), the library must be redone or reamplified.  We used the KAPA HiFi HotStart Library Amplification Kit to reamplify low concentration libraries (protocol below).  Libraries should be pooled at equal molarity and run on a Bioanalyzer.  Size selection should be run on a Pippin Prep to select for DNA between 300 and 500bp.  Sequences were run on Illumina HiSeq and MiSeq.




Modified SparQ Fragmentase Protocol – ISSR Amplicons

Additional note: All reactions in protocol have been calculated to be 40% the recommended volume of original SparQ kit protocol
Prior to starting the protocol:
Perform bead cleanups on pooled PCR products, such that amplicons below XX bp are excluded.
Dilute samples to 5 ng/ul.
Prepare a fresh 80% ethanol solution.  The Adapter Ligand clean-up will require 400uL/sample, and the Library Amplification clean-up requires 200uL/sample.
Prepare a solution of 10 mM Tris-HCL @ pH 8.0.
Remove DNase and RNase from work area (use 70% ethanol and RNAzap).
Thaw reagents on ice – finger flick DNA Frag & Polishing Mix, DNA Ligase, and HiFi PCR Master Mix – others can be vortexed.
Program thermocyclers with the programs listed below.
Make a spreadsheet in excel with all samples, fragmentase time, and iTru barcodes.  You MUST know which barcodes code for which sample.  Cannot use the same pair of primers for different samples, each sample must have a unique primer pair for later identification.


DNA Fragmentation and Polishing

Thermocycler Program – lid at 70°C
Step	Temperature	Time
1	4°C	Initially paused, then 1 minute
2	32°C	Varies (3.5 minutes for ISSR)
3	65°C	30 minutes
4	4°C	Hold

Reagent		ul per reaction	
DNA Frag & Polishing Buffer (10X)	2
DNA (pooled, cleaned PCR product @ 5ng/ul)	8
Nuclease-free H20	5
DNA Frag Enhancer Solution	1
Total	16


Set thermocycler block to hold at 4°C.
Set up master mixes on ice, sans the DNA Frag and Polishing Enzyme.
Label PCR tubes and add 4 ul of the DNA Frag and Polishing Enzyme to each.
Add 20 ul of the master mix and template DNA to each tube – pipette mix (5x).  Keep plate on ice.
Place each tube into the thermocycler.
Resume the PCR program once all samples are loaded. 
Transfer tubes to ice at run completion.
Proceed immediately to adapter ligation.

Adapter Ligation

Adapter ligation reaction mix
Reagent	ul per reaction
DNA Rapid Ligation Buffer (5X)	8
DNA ligase	4
Nuclease-free H2O	6
Total	18

Thermocycler Incubation Program – lid NOT heated
Step	Temperature	Time
1	20°C	25 minutes

Transfer 2 ul of 15 uM core-supplied Y-adapter into each tube – pipette mix, and store on ice.
Prepare ligation reaction mix – pipette mix and store on ice.
Add 18 ul of ligation reaction mix to the fragmented DNA and adapter tube – pipette mix.
Incubate at 20°C for 25 minutes – use a thermocycler with heated lid disabled.
Proceed immediately to adapter ligation cleanup.





Adapter Ligation Cleanup

Equilibrate AMPure XP beads to room temperature -- ~ 20 minutes.
Vortex beads and add 32 ul to each ligation sample – pipette mix.
Incubate at room temperature for 5 minutes.
Pellet beads using the magnetic plate, and discard supernatant.
Remove from magnetic plate.
Wash beads with 200 ul of fresh 80% ethanol.
Place on magnetic plate, discard supernatant – repeat steps 5 – 7, once.
Place on magnetic plate and allow beads to air-dry -- ~ 5-10 minutes.
Resuspend beads in 9.2 ul of 10 mM Tris-HCL, pH 8.0.  If pellets are cracking, add Tris-HCL to dry pellets until all are dry.  Add Tris-HCL and let sit for 2 minutes to soften pellets.
Place on magnetic plate and transfer 7.6 ul of supernatant to a thin-walled PCR tube.
Samples can now be stored at -20°C.  Can stop at this point and resume later.

Library Amplification

Library Amplification Master Mix
Reagent	ul per reaction
HiFi PCR Master Mix (2X)	10
Primer Mix	1.5 ul + (NOT for Illumina - skip)
+ 1.5 each i5 & I7 
(sample-specific dual barcodes)
Total	13

Library amplification thermocycler program – set heated lid to 105°C.
Step	Temperature	Time	Cycles
1	98°C	2 minutes	1
2	98°C	20 seconds	varies
3	60°C	30 seconds	
4	72°C	30 seconds	
5	72°C	1 minute	1
6	4°C	Hold	

Add 10 ul of the library amplification master mix to each tube – pipette mix and store on ice.
Pulse spin tubes and proceed immediately to amplification.
After completion, proceed immediately to post-amplification cleanup.

Library Amplification Cleanup
Equilibrate AMPure XP beads to room temperature -- ~ 20 minutes.
Vortex beads and add 20 ul (1X) to each ligation sample – pipette mix.
Incubate at room temperature for 5 minutes.
Pellet beads using the magnetic plate, and discard supernatant.
Remove from magnetic plate.
Wash beads with 200 ul of fresh 80% ethanol.
Place on magnetic plate and allow beads to air-dry -- ~ 5-10 minutes.
Resuspend beads in 19.2 ul of 10 mM Tris-HCL, pH 8.0.  If pellets are cracking, add Tris-HCL to dry pellets until all are dry.  Add Tris-HCL and let sit for 2 minutes to soften pellets.
Place on magnetic plate and transfer 17.6 ul of supernatant to tube for storage.
Samples can now be stored at -20°C.

KAPA HiFi HotStart Library Amplification Kit Protocol
This protocol is intended for library re-amplification if concentrations are too low, not for building libraries.  Note the primer mix used in this protocol is the primer mix from the SparQ protocol that is not used for building libraries.

Reaction mix (25 ul rxns):
	12.5 ul KAPA Master Mix
	.75 ul primer mix (from SparQ kit)
	11.75 ul Adapter Ligated DNA (Library)*
	* can use 5.875 ul of DNA and 5.875 ul of molecular water if library sample is small.

Thermocycler settings:
		98C		45 sec
10-18 cycles:  98C 		15 sec
		60C		30 sec
		72C		30 sec
		72C 		1 min
		4C		 Hold
	*10-18 cycles depending on your start concentration.  For very low concentrations, 	increase the number of cycles.

Qubit and gel to check for successful amplification.
 


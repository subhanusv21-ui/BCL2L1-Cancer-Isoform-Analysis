Comparative Sequence, Domain, and Structural Profiling of BCL2L1 Cancer-Associated Splice Isoforms (Bcl-xL vs. Bcl-xS)


Overview

Alternative splicing of the human apoptotic regulator gene BCL2L1 generates two functionally antagonistic protein isoforms from the same genomic locus:
• Bcl-xL (Q07817-1, 233 aa): An anti-apoptotic isoform frequently overexpressed in tumors to promote cell survival and chemoresistance.
• Bcl-xS (Q07817-2, 170 aa): A pro-apoptotic isoform expressed in normal tissues that promotes programmed cell death.
This project investigates the exact molecular, domain, motif, and secondary-structure differences driving this functional switch using an end-to-end bioinformatics workflow executed on Vecura.

Methodology & Workflow

1. Sequence Retrieval: Canonical (Q07817-1) and alternatively spliced (Q07817-2) human BCL2L1 amino acid sequences were retrieved from UniProt.
2. Conserved Domain Identification (HMMER / hmmscan): Both isoforms were scanned against the Pfam-A HMM database to detect conserved functional domains and evaluate gathering thresholds.
3. Pairwise Sequence Alignment (MAFFT E-INS-i): Full-length sequences were aligned to map exact splice boundaries, amino acid substitutions, and deletion coordinates.
4. Functional Motif Mapping (PROSITE / Pattern Scan): Individual Bcl-2 homology motifs (BH1, BH2, BH3, and BH4) were mapped across both sequences to determine motif retention versus disruption.
5. Secondary Structure Prediction (GOR IV): Per-residue secondary structure propensities (α-helix, extended strand, and coil) were calculated and compared across the splice junction.

Key Results


1. Pairwise Alignment (MAFFT)

• 100% Non-Gap Sequence Identity: Across all 170 shared residues, Bcl-xL and Bcl-xS exhibit 0 amino acid substitutions.
• Exact Splice Deletion: Functional divergence is driven entirely by a single 63-amino-acid internal deletion spanning residues 126–188 of Bcl-xL (72.96% overall alignment identity).

2. Conserved Pfam Domain Analysis (HMMER)


Feature	Bcl-xL (Q07817-1)	Bcl-xS (Q07817-2)
Protein Length
	233 aa	170 aa
BH4 Domain (PF02180)
	Present (Residues 1–26, E-value: 5.9e-15)	Present (Residues 1–26, E-value: 3.9e-15)
Bcl-2 Family Domain (PF00452)
	Present (Residues 90–188, E-value: 1.5e-33)	Not Detected (Disrupted by 126–188 deletion)


3. BH1–BH4 Functional Motif Mapping

• Retained Motifs: Both BH4 (4–24) and BH3 (86–100) remain intact in Bcl-xS. Retention of the exposed BH3 motif enables Bcl-xS to heterodimerize with and neutralize anti-apoptotic proteins.
• Lost/Disrupted Motifs: The 63-residue deletion completely removes BH1 (129–148) and truncates BH2 (180–195), abolishing the hydrophobic BH3-binding groove required to sequester pro-death effectors (BAX/BAK).

4. Secondary Structure Composition (GOR IV)

• Bcl-xL (233 aa): 34.33% α-helix | 13.30% extended strand | 52.36% coil
• Bcl-xS (170 aa): 32.35% α-helix | 7.06% extended strand | 60.59% coil
• Structural Impact: The deleted 63-aa segment accounts for 27 helical, 13 extended-strand, and 23 coil residues in Bcl-xL. While local secondary structure within BH3 and BH4 remains unchanged, alternative splicing increases overall coil content and alters structural propensity near the residual BH2 splice junction.

Visual Summary
![Secondary Structure Comparison](figures/secondary_structure_comparison.png)

Repository Structure

• data/ — Input FASTA sequences for Bcl-xL (Q07817-1) and Bcl-xS (Q07817-2).
• results/ — Raw and processed outputs from HMMER (.csv), MAFFT (.fasta, .txt), BH1–BH4 motif mapping (.csv), and GOR IV (.csv).
• figures/ — Comparative secondary structure and BH motif alignment figure (.png).

Tools Used

• Database: UniProtKB (Q07817)
• Bioinformatics Platform: Vecura (HMMER, MAFFT, PROSITE motif scan, GOR IV)

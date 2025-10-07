# CHM13 Telomeric Region Browser Images

This repository contains automated downloads of UCSC Genome Browser images showing the first and last 200kb of each chromosome in the CHM13 (T2T) human genome assembly.

## What's Included

- **Assembly**: CHM13 (hs1) - Telomere-to-Telomere human genome
- **Chromosomes**: chr1-22, chrX, chrY (24 chromosomes)
- **Regions**:
  - First 200kb (start of chromosome)
  - Last 200kb (end of chromosome)
- **Tracks Displayed**:
  - Gene annotations (pack view with gene names)
  - Repeat annotations from RepeatMasker (dense view)
- **Format**: PNG images (2000px width)
- **Total Images**: 48 (2 per chromosome × 24 chromosomes)

## Files

- `download_chm13_telomeres.sh` - Script to download all images
- `images/` - Directory containing all downloaded PNG images

## Usage

To re-download or update all images:

```bash
./download_chm13_telomeres.sh
```

The script will:
1. Create an `images/` directory if it doesn't exist
2. Download browser images for first and last 200kb of each chromosome
3. Skip chrM (mitochondrial DNA) as it's only 16kb total

## Image Naming Convention

Files are named as:
- `{chr}_first_200kb.png` - First 200,000 bp of the chromosome
- `{chr}_last_200kb.png` - Last 200,000 bp of the chromosome

Examples:
- `chr1_first_200kb.png` - chr1:1-200000
- `chr1_last_200kb.png` - chr1:248187328-248387328

## Requirements

- `wget` - For downloading images from UCSC
- Internet connection

## About CHM13

CHM13 is the first truly complete, telomere-to-telomere assembly of a human genome, including previously unresolved centromeric and telomeric regions. This makes it ideal for studying:
- Telomeric repeats and structure
- Subtelomeric gene families
- Centromeric satellite DNA
- Complete ribosomal DNA arrays
- Other highly repetitive regions

## UCSC Genome Browser

Images are downloaded from the UCSC Genome Browser using the `hgRenderTracks` API:
- Database: `hs1` (CHM13 v2.0)
- Gene track: NCBI RefSeq genes (packed view)
- Repeat track: RepeatMasker annotations (dense view)

## References

- CHM13 Assembly: https://genome.ucsc.edu/cgi-bin/hgGateway?db=hs1
- T2T Consortium: https://sites.google.com/ucsc.edu/t2tworkinggroup
- UCSC Genome Browser: https://genome.ucsc.edu

## License

Images are from UCSC Genome Browser and subject to their usage policies.
The download script is provided as-is for research purposes.

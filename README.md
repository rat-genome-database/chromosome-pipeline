# chromosome-pipeline
Loads chromosome (and optionally scaffold) sizes and cytoband information for RGD assemblies (maps).

## Chromosome sizes (`--load chrSizes`)

Source: NCBI assembly files under `https://ftp.ncbi.nlm.nih.gov/genomes/all/GCF/` (RefSeq)
or `.../GCA/` (GenBank):

 - `<acc>_<name>_assembly_report.txt` — list of sequences: name, role, GenBank and RefSeq accessions, length
 - `<acc>_<name>_assembly_stats.txt`  — per-chromosome statistics: total and ungapped length, scaffold count, gaps

Logic, for the given map key:

1. **Assembly accession**: RefSeq assembly acc (`GCF_xxx`) of the map; if not set, the GenBank assembly acc (`GCA_xxx`).
   If neither is set, the load is skipped.
2. **Assembly name**: RefSeq assembly name of the map; if not set, the map name.
   Characters other than letters, digits, `.`, `_` and `-` are replaced with `_`, as NCBI does in its directory names
   (f.e. "Naked mole-rat maternal" -> "Naked_mole-rat_maternal").
3. The assembly report is downloaded and parsed:
   - every `assembled-molecule` sequence is a chromosome, named after its Assigned-Molecule column (f.e. `1`, `X`, `MT`);
   - with `--load_scaffolds`, every `unplaced-scaffold` with a RefSeq `NW_` accession is loaded as well,
     named after its accession without version (f.e. `NW_004939164`);
   - other sequences (unlocalized scaffolds, alt scaffolds, patches) are skipped.
4. For every chromosome (not for scaffolds) the assembly stats file is read to set
   total length, gap length (total minus ungapped length), gap count (spanned + unspanned gaps) and contig count
   (scaffold count). The total length from the stats file overrides the length from the assembly report.
5. Every chromosome/scaffold is inserted into, or updated in, the `CHROMOSOMES` table.
6. Rows in `CHROMOSOMES` for this map key that are not in the set loaded in this run are **deleted**.
   Scaffolds (`NW_...`) are deleted only by a run with `--load_scaffolds`; a run without it leaves them untouched.
   If the assembly report yields no chromosomes or scaffolds at all, nothing is loaded or deleted.

For every chromosome/scaffold, these columns are stored:

 - map_key      (f.e. 720)
 - chromosome   (f.e. `1`, or `NW_004939164` for a scaffold)
 - refseq_id    (f.e. NC_005100.2, or NW_004939164.1)
 - genbank_id   (f.e. JH395895.1)
 - seq_length   — sequence length in base pairs
 - gap_length, gap_count, contig_count — chromosomes only, from the assembly stats file

## Cytobands (`--load cytoband`)

Source: UCSC `cytoBandIdeo.txt.gz` files. The supported map keys and their UCSC URLs are listed
in `properties/AppConfigure.xml`, in the `ideoFiles` property of the `cytomapLoader` bean;
a map key not listed there loads nothing.

Only bands on regular chromosomes are loaded (`chr1`, `chrX`, ...); bands on `chrUn_...`, `chr10_..._random` etc.
are skipped. UCSC positions are 0-based, so 1 is added to start and stop positions.
Every band is inserted into, or updated in, the `MAPS_CYTOBANDS` table (chromosome, band name, start, stop, Giemsa stain);
bands are never deleted.

## Scripts

`loadChromosomes.sh <map_key>` — load assembled chromosomes for the given assembly.
Only information for assembled chromosomes is loaded.

`loadScaffolds.sh <map_key>` — load both assembled chromosomes and unplaced
scaffolds. Use this for scaffold-only or mixed assemblies (chinchilla, squirrel).

`loadCytobands.sh <map_key>` — load cytoband regions from UCSC for the given assembly.

Each script emails `logs/summary.log` when done.

Command line, as run by `_run.sh`:

    --load <chrSizes|cytoband> --map_key <map_key> [--load_scaffolds]

(`cytomap` is accepted as an alias of `cytoband`.)

## Build

    ./gradlew createDistro

The distribution is created in `build/install/chromosome-pipeline`.
Downloaded files are kept in `data/` with a date stamp prepended to the file name.

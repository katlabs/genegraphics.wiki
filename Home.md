# Gene Graphics Wiki

## File Import 
To upload a file, click on Data > "Choose file" under "File Import".

#### Supported input files include:
- TSV files from [Seed](http://pubseed.theseed.org/)
- TSV files from [GizmoGene.com](http://www.gizmogene.com/)
- Legacy save TSV files from v1 of Gene Graphics
- Genbank files that include only one species
- JSON save files exported from Gene Graphics

Click on a button to indicate whether the file should be appended to the current Gene Graphic or a new Gene Graphic should be created. You may also cancel the import to start over or choose another import method.

When importing previously saved data in JSON format, a new Gene Graphic is always created. If your export contains multiple Gene Graphics, they will all be uploaded to your client's database, along with any selections you have saved. If you re-import your data into the same database that you exported from, the data will be over-written by the imported file.

If legacy save TSV files include Gene Graphic settings data, the settings will be applied to the Gene Graphic that the data is imported to. You may want to create a new Gene Graphic or remove the last line that appears (a JSON string) in the legacy save TSV file if you do not want your previous Gene Graphic settings to be applied.

## NCBI Import
The NCBI Importer uses NCBI's [E-Utilities API](https://www.ncbi.nlm.nih.gov/books/NBK25500/) to search for a feature using an identifier along with a region window, or a genome with specific start and end points.

To import from NCBI, click on Data and use the "Search By" field under "NCBI Import" to select a search type. Fill out the form that appears, then click the "Import" button.

### Gene ID Search
A Gene ID is the UID (or GI) used in [NCBI's Gene database](https://www.ncbi.nlm.nih.gov/gene). It only includes numbers, with no letters or special characters.

### Protein ID Search
The protein ID can be the UID/GI used in [NCBI's Protein database](https://www.ncbi.nlm.nih.gov/protein), or the GenBank file accession, which may contain numbers, letters and/or an underscore. Some accessions do not resolve to a single feature, and will not produce reliable results.

### UniprotKB Accession Search
The UniprotKB Accession search is a new search type that first queries the [Uniprot ID Mapping API](https://www.uniprot.org/help/id_mapping) for a gene in the NCBI database given a UniProtKB/Swiss-Prot Accession. Not all Uniprot Accessions map to a single NCBI gene, so results may vary.

### Gene Symbol and Genome
A gene symbol (examples: yggS, comB, purM, etc.) and a genome are used to query NCBI to find the gene associated with the symbol. A list of genomes from NCBI is automatically populated when the user's database is created for auto-completion in the "Organism" input field. Start typing the full species name of your organism and click on the correct option when it appears.

### Genome Region
If you know the start and stop base-pair numbers of the genome that you want to display, you can use them directly to import the region.


## Exporting
To export your image, click Export and choose a file type. Then click the Export button.

### SVG Export
There are two options for SVG export. Exporting the SVG without embedded fonts is much faster and more reliable, but depends on the user having the fonts installed and usable by the application that will be viewing the file. Exporting the SVG with fonts embedded will create much larger files that can be viewed without having the fonts installed.

#### Font options in Gene Graphics:
- Arial and Times (Microsoft fonts included with Windows and MacOS)
- Computer Modern Sans and Computer Modern Serif (available for free download [here](https://checkmyworking.com/cm-web-fonts/), included with most LaTeX packages)
- Open sans, Roboto Mono, Roboto and Source Code Pro ([Google fonts available for free](https://fonts.google.com/))


### PNG and TIFF export
Gene Graphics uses the [html-to-image](https://github.com/bubkoo/html-to-image) package and [UTIF.js](https://github.com/photopea/UTIF.js/) to export PNG and TIFF files client-side.

### JSON export
Gene Graphics uses dexie to store data in IndexDB, and the [dexie-export-import](https://dexie.org/docs/ExportImport/dexie-export-import) extension to export your data to JSON format. You can export only the current Gene Graphic or your whole database.
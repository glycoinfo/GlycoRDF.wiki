# GlycoRDF

GlycoRDF is a standard representation for storing Glycomcis data (glycan structures, publication information, biological source information, experimental data) in RDF. The RDF language is defined by an OWL ontology and documented in the ontology and generated WORD files. The repository also contains source code for the generation of RDF data for glycomics databases.

## Current version of GlycoRDF

Ontology: https://github.com/ReneRanzinger/GlycoRDF/blob/master/ontology/glycan.owl

Documentation: https://github.com/ReneRanzinger/GlycoRDF/blob/master/ontology/documentation.docx

Online ontology visuzalization: http://www.visualdataweb.de/webvowl/#opts=[sidebar=0;doc=0;filter_disjoint=false;]#iri=https://raw.githubusercontent.com/ReneRanzinger/GlycoRDF/master/ontology/glycan.owl

## Updates to GlycoRDF

Users should send an email to the following 
* Rene Ranzinger (rene@ccrc.uga.edu)
* Kiyoko F. Aoki-Kinoshita (kkiyoko@soka.ac.jp)
* Issaku Yamada (issaku@noguchi.or.jp)
* Matthew Campbell (m.campbell2@griffith.edu.au)

with the following information:
* what changes have been made to which branch
* a date by which responses should be sent when the changes will be merged to the master branch

## Publications

Ranzinger R, Aoki-Kinoshita KF, Campbell MP, Kawano S, Lütteke T, Okuda S, Shinmachi D, Shikanai T, Sawaki H, Toukach P, Matsubara M, Yamada I, Narimatsu H. GlycoRDF: an ontology to standardize glycomics data in RDF. Bioinformatics. 31(6):919-925, 2015. (doi: 10.1093/bioinformatics/btu732.) (PMID: 25388145)

Aoki-Kinoshita, K.F., Bolleman, J., Campbell, M., Kawano, S., Kim, J.D., Luetteke, T., Matsubara, M., Okuda, S., Ranzinger, R., Sawaki, H., Shikanai, T., Shinmachi, D., Suzuki, Y., Toukach, P., Yamada, I., Packer, N.H., and Narimatsu, H. Introducing glycomics data into the Semantic Web, J. Biomed. Semantics. 4(1):39, 2013.

## List of developers
The following table contains the people involved in the development of the standard ontology.

<table>
  <tr><th>Name</th>		<th>Institution</th></tr>
<tr><td>Rene Ranzinger</td>		<td>Complex Carbohydrate Research Center, University of Georgia</td></tr>
<tr><td>Kiyoko F. Aoki-Kinoshita</td>		<td>Faculty of Engineering, Soka University</td></tr>
<tr><td>Matthew P. Campbell</td>		<td>Biomolecular Frontiers Research Centre, Macquarie University</td></tr>
<tr><td>Shin Kawano</td>		<td>Database Center for Life Science, Research Organization of Information and Systems</td></tr>
<tr><td>Thomas Lütteke</td>		<td>Institute of Veterinary Physiology and Biochemistry, Justus-Liebig-University Giessen</td></tr>
<tr><td>Shujiro Okuda</td>		<td>Niigata University Graduate School of Medical and Dental Sciences</td></tr>
<tr><td>Hiromichi Sawaki</td>		<td>Research Center for Medical Glycoscience, National Institute of Advanced Industrial Science and Technology</td></tr>
<tr><td>Daisuke Shinmachi</td>		<td>Faculty of Engineering, Soka University</td></tr>
<tr><td>Philip Toukach</td>		<td>N.D. Zelinsky Institute of Organic Chemistry</td></tr>
<tr><td>Issaku Yamada</td>		<td>Laboratory of Glyco-organic Chemistry, The Noguchi Institute</td></tr>
</table>

## List of databases
The following table show the databases and online resources providing their glycan information in GlycoRDF format.

<table>
  <tr><th>Database</th> <th>List of data types</th> <th>Documentation</th> <th>Example</th></tr>
  <tr><td>CSDB</td> <td>
- Glycan<br/>
- Sequence (GlycoCT, CSDB, CarbBank)<br/>
- Aglycon<br/>
- Polymerization frame positioning<br/>
- Cross references<br/>
- Biological annotation (taxon, strain)<br/>
- Bibliographic annotation (incl. abstracts)<br/>
- NMR spectra,assignment, experimental conditions<br/>
- Composition<br/>
- Analytical methods involved
</td><td><a href="http://csdb.glycoscience.ru/bacterial/core/help.php?db=bacterial&topic=extras#rdf">CSDB documentation</a></td> <td><a href="http://csdb.glycoscience.ru/integration/make_rdf.php?id_list=1&mode=structure&db=bacterial&format=turtle">Single structure</a><br/><br/><a href="http://csdb.glycoscience.ru/integration/bcsdb_rdf.zip">All in one archive</a></td></tr>

  <tr><td>GlycomeDB</td> <td>
- Glycan<br/>
- Sequence (GlycoCT, GlydeII, LINUCS, CarbBank)<br/>
- Image (cfg, oxford, iupac) in png and svg<br/>
- Cross references<br/>
- Biological annotation (taxon)<br/>
- Composition
</td><td><a href="https://github.com/ReneRanzinger/GlycoRDF/wiki/GlycomeDB-documentation">GlycomeDB documentation</a></td> <td><a href="http://rdf.glycome-db.org/glycan/13">Single structure</a><br/><br/>
<a href="http://glycome-db.org/downloads/glycomedb.rdf.zip">All in one archive</a>
</td></tr>

  <tr><td>MonosaccharideDB</td> <td>
Monosaccharide properties and notation, including:<br/>
- Size<br/>
- Stereochemistry<br/>
- Ring type<br/>
- Core modifications<br/>
- Substituents<br/>
- Absolute Configuration (D/L)<br/>
- Alias names (GlycoCT, CSDB, CarbBank, Linucs, LinearCode, PDB, etc.)
</td><td><a href="http://www.monosaccharidedb.org/rdf/about.action">Documentation (in development)</a></td> <td><a href="http://www.monosaccharidedb.org/rdf/monosaccharide.action?name=a-dgro-dgal-NON-2:6|1:a|2:keto|3:d||%285d:1%29n-acetyl&scheme=msdb">Single structure</a></td></tr>

  <tr><td>UniCarbKB</td> <td>
- Glycan<br/>
- Sequence (GlycoCT, IUPAC)<br/>
- Image (cfg, oxford, iupac) in png and svg<br/>
- Biological annotation (taxon)<br/>
- Composition<br/>
- Glycoprotein information (global and site-specific)<br/>
- UniProt cross-references<br/>
- Bibliographic annotation<br/>
- Reported analytical methods<br/>
</td><td><a href="UniCarbKB---RDF">Documentation</a></td> <td><a href="UniCarbKB EndPoint">SPARQL EndPoint and Interface</a></td></tr>

   <tr><td>GlycoNAVI</td> <td>
- Glycan<br/>
- Chemical Synthetic Reaction<br/>
- Image (atomic) in png and/or svg<br/>
- Carbohydrate Interaction Information (STD-NMR)<br/>
- Small Molecule (solvent for analysis)<br/>
- Conformer<br/>
- TLC, Melting Point, Optical Rotation<br/>
- NMR data<br/>
- Proportion of Anomeric Isomers<br/>
</td><td><a href="http://ws.glyconavi.org/WebTool/rdf.php">GlycoNAVI documentation</a></td> <td><a href="http://rdf.glyconavi.org/Entities/mol/N-0000-000159&amp;format=xml">Single structure</a></td></tr>

   <tr><td>GlycoEpitope</td> <td>
- Epitope: name, identifier, carbohydrate structure, species or tis-sues expressing the epitope, and other related information <br/>
- Antibody: name, identifier, carbohydrate structure, species or tis-sues expressing the epitope, and other related information<br/>
- Glycoprotein: N-glycan or O-glycan, the glycosylation sites, epitope attachment sites, and other gene sequence related information<br/>
- Glycolipid: name, aliases, classification of the glycolipid, the sequence, carbohydrate composition, etc<br/>
- Enzyme: enzymes involved in the synthesis and degradation of the epitope, catalysis reaction, EC number, and other gene sequence information<br/>
</td><td><a href="https://github.com/ReneRanzinger/GlycoRDF/wiki/GlycoEpitope-documentation">Documentation (in development)</a></td> <td><a href="http://www.glycoepitope.jp/epitopes/1.ttl">Single structure</a></td></tr>

   <tr><td>GlycoProtDB</td> <td>
- Glycoprotein sequence<br/>
- Glycosylated Position (captured by lectin)<br/>
- Glycopeptide (IGOT) sequence<br/>
- Lectin (SSA, WGA, RCA120, AAL, ConA, Amide80, Gal6, DAS)<br/>
- Tissue<br/>
- Organism (C.elegans, Mus musculus, Homo sapiens)<br/>
- RefSeq cross-references<br/>
- Cross references of Protein<br/> 


</td><td><a href="https://github.com/ReneRanzinger/GlycoRDF/wiki/GlycoProtDB-documentation">Documentation (in development)</a></td> 
<td><a href="http://jcggdb.jp/rcmg/gpdb/GiDetail?gproId=GPMMU00001318.rdf">Single structure</a></td></tr>

</table>
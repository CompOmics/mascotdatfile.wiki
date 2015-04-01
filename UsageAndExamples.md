# Usage And Examples

 * [Introduction](#introduction)
 * [How to parse the peptide hits](#how-to-parse-the-peptide-hits)
 * [Using MascotDatfile in Maven](#using-mascotdatfile-in-maven)
 * [Project Funding](#project-funding)

----

## Introduction

This library was developed as a tool for the large scale analysis of all data inside one or more complex [Mascot](http://www.matrixscience.com/) MS/MS datfiles for a variety of purposes.

The main functionality consists of retrieving a Mascot datfile from multiple sources (a harddisk, database or MascotServer URL) and transforming into a functional object model.

A MascotDatfile instance captures all the data from PeptideHits and Queries into easy accessible objects. Standard methods are integrated into the objects to analyse small details like:

  * threshold calculation of an MS/MS spectrum versus ionscore of a peptide identification
  * sequence coverage of a peptide identification in a MS/MS spectrum
  * processing of modified aminoacid residues on peptide identifications
  * processing of MS/MS spectra
  * etc ..

*In summary, this library makes the raw data inside Mascot datfiles easily accessible for research purposes.*

The library was written by Kenny Helsens (kenny.helsens@UGent.be) and you can contact the author for any questions concerning this library. 

Also feel free to contact the developers if you have suggestions/enhancements/comments to library.

----

## How to parse the peptide hits

`com.compomics.mascotdatfile.research.script.PeptideHitParser`

### print usage by running the JAR without parameters

```
$ java -jar mascotdatfile-3.2.11.jar
	SimpleParser arguments:	 <alpha> <output> <input 1> [<input 2> <input 3> ... <input n>]
		
	Input Structure:
	<alpha> 	 alpha=0.05 reports peptide hits above 95% probability threshold
	<output> 	 output file
	<input> 	 one or more MascotDatfile input files

	Output structure:
	<MascotDatfile> <query number> <spectrum title> <charge state> <peptide> <peptide+PTM> <ionscore> <rank>
```


### example usage
```
$ java -jar mascotdatfile-3.2.11.jar 0.05 /tmp/test_peptidehitparser.txt /tmp/mascot/results/directory/F004071.dat

	Processing /tmp/mascot/results/directory/F004071.dat
	Successfully parsed 77 PSMs from 56 (1000) Queries above alpha 0.05
```

### example output
```
	F004071.dat;3;51008_1.6.1mox_9087_210.mgf;3+;PAQEVYR;Ace-PAQ<Dam>EVYR-COOH;6.66;1;
	F004071.dat;3;51008_1.6.1mox_9087_210.mgf;3+;PAQEVYR;PAQEVYR-COOH;6.66;2;
```

### notes
If you want to include -ALL- the PeptideHits, then set alpha to '100000000' which will produce a negative confidence threshold. As the IonScore is by definition positive, all PeptideHits will be included.

----

## Using MascotDatfile in Maven
MascotDatfile is hosted at our public maven repository.
Add the following code into your `pom.xml` file:

**Repository**
```
    <repositories>
    <!-- Compomics Genesis Maven 2 repository -->
        <repository>
            <id>genesis-maven2-repository</id>
            <name>Genesis maven2 repository</name>
            <url>http://genesis.UGent.be/maven2</url>
            <layout>default</layout>
        </repository>
    </repositories>
```

**Dependency**
```
 <dependencies>
        <dependency>
            <groupId>com.compomics</groupId>
            <artifactId>mascotdatfile</artifactId>
            <version>X.Y.Z</version>
            <type>jar</type>
      </dependency>
</dependencies>
```

Update the version number (X.Y.Z) to latest released version.

Note that the [repository](http://genesis.ugent.be/maven2/com/compomics/mascotdatfile/) can be manually accessed to download the *src* or *javadocs*.
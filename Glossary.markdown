# Glossary

Back to [[Table of Contents|Table of Contents]].

### HDF5

[HDF5](https://www.hdfgroup.org/HDF5/) is a data model, library, and file format for storing and managing data. It supports an unlimited variety of datatypes, and is designed for flexible and efficient I/O and for high volume and complex data.

### Interpreter

The SysSon interpreter is an editor that directly executes instructions written in ScalaCollider without previously compiling them into a machine language.

### NetCDF

[NetCDF](http://www.unidata.ucar.edu/software/netcdf/) is a set of software libraries and self-describing, machine-independent data formats that support the creation, access, and sharing of array-oriented scientific data. NetCDF is the standard format supported by SysSon for importing data sources.

### Mellite

[Mellite](http://sciss.github.io/Mellite/) is a computer music application, implemented as a graphical front end for SoundProcesses. The entire workspace navigation in SysSon is based on Mellite,
i.e. SysSon is technically an extension of Mellite that adds sonification specific objects.

### Scala

[Scala](http://www.scala-lang.org/) is a object-functional programming language. SysSon is both implemented in Scala and uses an embedded Scala compiler for the code fragments written as part of the definition of sound and sonification objects.

### ScalaCollider

[ScalaCollider](http://sciss.github.io/ScalaCollider/) is a SuperCollider client for the Scala programming language. The real-time sound generating part of sonification definitions in SysSon is written in ScalaCollider, with a few additional UGen abstractions for handling matrix data.

### Sonification

"Sonification is the data-dependent generation of sound, if the transformation is systematic, objective and reproducible, so that it can be used as scientific method." ([Katharina Vogt](http://iaem.at/Members/vogt/katharina-vogt), [IEM](http://iem.kug.ac.at/))

Interested people read more about the topic in the [Sonification Handbook](http://sonification.de/handbook/).

### SoundProcesses

[SoundProcesses](https://github.com/Sciss/SoundProcesses) is an extension for ScalaCollider to describe, create and manage sound processes in the Scala programming language. It is the foundation of the Mellite graphical user interface, and normally you will not get directly in touch with the SoundProcesses API.

### SuperCollider

[SuperCollider](http://supercollider.github.io/) is a programming language for real time audio synthesis and algorithmic composition. The SuperCollider server is used for the real-time sound synthesis production in SysSon.

#### Introduction
DISCVR-Seq is a subset of [DISCVR](https://github.com/bbimber/discvr/wiki) modules designed for next-generation sequencing.

The core of DISCVR-Seq is the SequenceAnalysis module, and the BLAST and JBrowse modules are optional extensions. The overall goal of DISCVR-Seq is to provide a friendly, web-based way for both bioinformaticians and non-informatician scientists to manage and analyze sequence data. Our goal is to allow complex tasks to be performed without the need to use the command line. This module places heavy focus on managing samples and their metadata. Once raw data is imported once, it can be repeatedly re-analyzed without the need to re-enter sample details. The system also keeps thorough records of analysis parameters and makes it easy to repeat an analysis on new data.

The primary features are:

- [Management of raw data, metadata and outputs](https://github.com/bbimber/discvr-seq/wiki/Sequence-Management)

- [Analysis of data, leveraging LabKey Server's pipeline to provide background processing, a job queue and optional remote processing on dedicated servers](https://github.com/bbimber/discvr-seq/wiki/Sequence-Analysis)

- [Management and versioning of reference genomes, tracks and non-published reference sequence data](https://github.com/bbimber/discvr-seq/wiki/Reference-Genomes-and-Tracks)

- [Integration with BLAST](https://github.com/bbimber/discvr-seq/wiki/BLAST-Integration)

- [Integration with the JBrowse Genome Browser](https://github.com/bbimber/discvr-seq/wiki/JBrowse-Genome-Browser-Integration)

Welcome to the CoRAL wiki!

# Interpreting Outputs
### Breakpoint Graphs
The breakpoint `*_graph.txt` file outputted for each amplicon consists of sequence/concordant/discordant edges, path constraints, and amplified intervals.
- Sequence Edges: Segments of the reference genome.
- Concordant Edges: Edges connecting consecutive segments from the reference genome
- Discordant Edges: Edges connecting nonconsecutive segments from the reference genome.
- Path Constraints: Paths of edges with high read support from the provided long-read data. Long reads can potentially sapn multiple breakpoints, and we use this to our advantage during our cycle extraction by prioritizing solutions that contain these sequences as subpaths.  In graph output files, we use the following short-form for edges:
    - e: sequence
    - c: concordant
    - d: discordant
- Amplified Intervals: Segments of high copy number from the provided long-read sequencing data. We  


Here's an example Graph for GBM39 cell line
```SequenceEdge: StartPosition, EndPosition, PredictedCN, AverageCoverage, Size, NumberOfLongReads
sequence	chr7:54659673-	chr7:54763281+	4.150534	45.907363	103609	576
sequence	chr7:54763282-	chr7:55127266+	89.340352	1052.714362	363985	40637
sequence	chr7:55127267-	chr7:55155020+	2.843655	32.729552	27754	172
sequence	chr7:55155021-	chr7:55609190+	89.340352	1013.182857	454170	49675
sequence	chr7:55609191-	chr7:55610094+	2.868261	31.027655	904	915
sequence	chr7:55610095-	chr7:56049369+	89.340352	1023.280633	439275	49106
sequence	chr7:56049370-	chr7:56149664+	4.150534	49.623899	100295	562
BreakpointEdge: StartPosition->EndPosition, PredictedCN, NumberOfLongReads
concordant	chr7:54763281+->chr7:54763282-	4.150534	26
concordant	chr7:55127266+->chr7:55127267-	2.843655	36
concordant	chr7:55155020+->chr7:55155021-	2.843655	32
concordant	chr7:55609190+->chr7:55609191-	2.697741	38
concordant	chr7:55610094+->chr7:55610095-	2.697741	41
concordant	chr7:56049369+->chr7:56049370-	4.150534	45
discordant	chr7:55610095-->chr7:55609190+	86.642611	869
discordant	chr7:56049369+->chr7:54763282-	85.189818	981
discordant	chr7:55155021-->chr7:55127266+	86.496697	978
...
PathConstraint: Path, Support
path_constraint e2+:1,c2-:1,e3+:1,c3-:1,e4+:1   6
path_constraint e4+:1,c4-:1,e5+:1,c5-:1,e6+:1   34
AmpliconIntervals: chr, start, end
interval        chr7    54659673        56149664
```

### Cycles
The `*_cycles.txt` file


### Summary
`amplicon_summary.txt`
```
1/1 amplicons solved.
------------------------------------------------------------
AmpliconID = 1
#Intervals = 2
AmpliconIntervals:
        Amplicon-1>chr2:11,450,087-12,860,095
        Amplicon-1>chr2:14,821,054-16,175,121
Total Amplicon Size: 2764077
# Chromosomes: 1
# Sequence Edges: 23
# Concordant Edges: 21
# Discordant Edges: 11
# Non-Source Edges: 55
# Source Edges: 0
Heaviest graph walk solved was a cycle.
Cycle=1;Copy_count=101.72274978772717;Segments=2+,3+,14+,18-,20+,21+,22+,11+,12+,5+,6+,7+,8+,9+
```
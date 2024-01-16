# Models

||Current|NextGen|
|-|-|-|
|Sample|Sample table|Sample entity|
|SequencingRead|Sample table|SequencingRead entity (can now have multiple sequencing reads from the same sample)|
|Uploaded file|InputFile table|File objects|
|CG workflow run|WorkflowRun of type `consensus-genome`|Generic Workflow row and outputs are entities, e.g. `ConsensusGenome` entity|


# Queries

## Discovery View



### Get all samples/workflow runs and their status




## Upload

e.g. if user uploads sample1.fastq, sample2_R1.fastq, and sample2_R2.fastq:
3 File objects
2 Sample entities: sample1, sample2
2 SequencingRead entities: one with r1_file only (sample1) and one with r1_file/r2_file (sample2)



# Models

||Current|NextGen|
|-|-|-|
|Sample|Sample table|Sample entity|
|SequencingRead|Sample table|SequencingRead entity (can now have multiple sequencing reads from the same sample)|
|Uploaded file|InputFile table|File objects|
|CG workflow run|WorkflowRun of type `consensus-genome`|Generic Workflow row and outputs are entities, e.g. `ConsensusGenome` entity|

# Special fields: id vs _id
You'll notice that all GraphQL types in the Entities service have both an `id` and an `_id` field. The `id` field contains a unique identifier for every object in our system, and is the value that we use to refer to objects internally. The `_id` field is *only* a helper field to enable relay clients to be able to perform object lookups from the base `node` type in our GraphQL graph! Please let the team know if you're relying on the `_id` field - we're hoping to deprecate it eventually.

# Queries

## Discovery View

### Count samples in a project

```gql
query getSampleCount {
  samplesAggregate(where: {
    collectionId: { _eq: 444 }
    railsSampleId: { _eq: null }
  }) {
    aggregate {
      count
    }
  }
}
```

### Count samples grouped by project

```gql
query getSampleCount {
  samplesAggregate {
    aggregate {
      groupBy {
        collectionId
      }
      count
    }
  }
}
```

### Average reads per sample

```gql
query getReadsStats {
  metricsConsensusGenomesAggregate(where: {
    collectionId: { _eq: 444 }
  }) {
    aggregate {
      avg {
        mappedReads
        totalReads
      }
    }
  }
}
```

### Get samples and the count of their SequencingReads, grouped by technology
```gql
query getSamplesWithSequencingReadCounts {
  samples {
    sequencingReadsAggregate {
      aggregate {
        count
        groupBy {
          technology
        }
      }
    }
    id
  }
}
```

### Get count of SequencingReads, grouped by technology and Taxon name
```gql
query getSequencingReadCount {
  sequencingReadsAggregate {
    aggregate {
      groupBy {
        technology
        taxon {
          name
        }
      }
      count
    }
  }
}
```


### Get all samples/workflow runs and their status

First get workflow run IDs of interest:

```gql
query getWorkflowRuns {
  runs (
    where: {
      deprecated: { _eq: false },
      collection_id: { _in: [ 123, 456 ] } # or `_eq: 123` for one project
    }
  ) {
    id
    owner_user_id
    started_at
    inputs_json
    status
    workflow_version
  }
}
```

Then query for entities produced by that run ID and get all required info:

```gql
query getConsensusGenomes {
  consensusGenomes(where: {
    producingRunId: { _in: [ <IDs from query above> ] }
  }) {
    metrics {
      edges {
        node {
          totalReads
          gcPercent
          nActg
        }
      }
    }
    sequenceRead {
      id
      protocol
      technology
      sample {
        id
        name
        description
        # We will be getting metadata from Rails DB until after we launch mNGS
        # metadatas {
        #  edges {
        #    node {
        #      value
        #    }
        #  }
        # }
        hostTaxon {
          name
        }
      }
    }
  }
}
```

### Metadata in a project

**NOTE**: We will be fetching metadata from Rails DB until after mNGS is launched.

If you want to fetch metadata for a sample while you're already getting other info about it, you can query Samples -> Metadatas -> ....
But if you want to populate the sidebar stats asynchronously, you can query Metadatas directly:

```gql
query getMetadataForProject {
  metadatas (where: {
    collectionId: { _eq: 444 }
  }) {
    field  # structure of metadatas in flux
    value
  }
}
```

### Sorting examples

**Supported:**
* We support ordering by the following directions: `asc`, `asc_nulls_first`, `asc_nulls_last`, `desc`, `desc_nulls_first`, `desc_nulls_last`
* Sorting by multiple fields; we will apply sorting by the fields in the order they are passed in
* Sorting in a nested query
* Sorting by a related object's fields, IF the relationship is 1:1 (ex: sorting `consensusGenomes` by `metricsConsensusGenome` fields or `sequencingRead` fields)

**Unsupported:**
* Sorting by a related object's fields, if the relationship is 1:M (ex: sorting `samples` by `sequencingRead` fields)
* Sort by a field, query for related objects, and include those objects even if the top level object doesn't exist (ex: sort `consensusGenomes` and include `samples`/`sequencingReads` data that don't have a `consensusGenome`)
* Sorting aggregates

**GAPS/IN PROGRESS:**
* orderBy with related objects is currently implemented with an INNER join rather than an OUTER join, so some results might not be included. There is [a ticket](https://czi-tech.atlassian.net/browse/CZID-9349) to fix this, please let us know if this is a blocker and needs to be prioritized!
* How to support sorting samples by a specific metadata field (ex: sort samples by metadata value, where metadata fieldName is "hostAge")

#### Ordering samples by collectionLocation
```gql
query sortSamplesByLocation {
  samples(orderBy: {collectionLocation: asc}) {
    id
  }
}
```

#### Order samples by multiple columns
Samples will be sorted in ascending order of `collectionLocation`; samples with the same `collectionLocation` will be listed in descending order of `collectionDate`.
```gql
query sortSamplesByMultipleColumns {
  samples(orderBy: [{collectionLocation: asc}, {collectionDate: desc}]) {
    id
  }
}
```

#### Get samples, with their sequencing reads sorted by their technology
```gql
query getSamplesWithSortedSequencingReads {
  samples {
    id
    sequencingReads(orderBy: {technology: asc}) {
      edges {
        node {
          id
        }
      }
    }
  }
}
```


#### Order consensus genomes by total reads
```gql
query sortConsensusGenomesByTotalReads {
  consensusGenomes(orderBy: {metrics: {totalReads: asc}}) {
    id
  }
}
```

---

## Upload

If a user uploads `sample1.fastq`, `sample2_R1.fastq`, and `sample2_R2.fastq`:
* 3 File objects
* 2 Sample entities: sample1, sample2
* 2 SequencingRead entities: one with `r1_file` only (sample1) and one with `r1_file` & `r2_file` (sample2)

### Upload a file

Mutation to create the Sample:

```gql
mutation CreateSample {
  createSample(
    input: {
      name: "My sample 4",
      sampleType: "Nasal Swab",
      collectionLocation: "My backyard",
      waterControl: false,
      collectionId: 444
    }
  ) {
    id
  }
}
```

Using the returned sample ID, create the SequencingRead:

```gql
mutation CreateSequencingRead {
  createSequencingRead(
    input: {
      collectionId: 444
      hasErcc: true
      nucleicAcid: DNA
      protocol: TARGETED
      technology: Illumina
      sampleId: "018bd904-7082-76d8-8350-61fbbe04d65a"
    }
  ) {
    id
    protocol
    technology
  }
}
```

Pass in the id previous mutation, which creates the file and links it to the SequencingRead entity:

```gql
mutation uploadFile {
  uploadFile(
    file: {name: "hello.fastq.gz", fileFormat: "fastq"}
    entityFieldName: "r1_file"
    entityId: "018bd906-1fcb-7670-8daa-494427743f75"
  ) {
    file {
      id
      namespace
      protocol
      status
    }
    credentials {
      accessKeyId
      secretAccessKey
    }
  }
}
```

When the file is uploaded, mark it as complete:

```gql
mutation markComplete {
  markUploadComplete(fileId: "018b724d-753b-798b-a07f-a9560ed38e40") {
    id
    namespace
  }
}
```

To have a sample run through both mNGS and viral CG pipelines, it’s up to the GraphQL Federation server to route the requests (one to the old rails backend to create the mNGS run, one to the next gen architecture to create the CG run)

### Register an existing file in NextGen

For our first pass at supporting WGS in next gen, we’ll follow the existing pattern of uploading a copy of the reference genome file for each sample to maintain consistency with the existing architecture. We can revisit this after the migration to move away from this pattern.

```gql
mutation createFile {
  createFile(
    entityFieldName: "r1_file"
    entityId: "018bd906-1fcb-7670-8daa-494427743f75"
    file: {
      name: "helloooo",
      protocol: "S3",
      namespace: "local-bucket",
      path: "some/path/to/myfile.fastq"
      fileFormat: "fastq"
    }
  ) {
    entityFieldName
    fileFormat
    namespace
    path
    protocol
    size
    status
  }
}
```

### Export to Nextclade

**If the user wants to upload a tree:**

Create a `PhylogeneticTree` entity:

```gql
mutation CreatePhylogeneticTree {
  createPhylogeneticTree(input: {
    collectionId: 444,
    format: auspice_v2
  }) {
    id
  }
}
```

With the tree ID, initiate a file upload:

```gql
mutation UploadPhylogeneticTree {
  uploadFile(
    entityId: "018c847f-04fb-763c-aae2-282cd83a04ff",
    entityFieldName: "tree",
    file: {
      name: "nextclade-tree.json", # you can call the file whatever you want, doesn't have to match the name of the file being uploaded
      fileFormat: "json" # the "auspice" format we use for tree is a JSON format
    }
  ) {
    file { id status }
    credentials { path namespace accessKeyId secretAccessKey sessionToken expiration }
  }
}
```

Using those credentials, upload directly to S3 at the location path (currently the upload is done in Rails). Once done, mark the upload as complete:

```gql
mutation MarkAsComplete {
  markUploadComplete(fileId: "018c8481-4703-73be-a664-955f79e6cde0") {
    status
    downloadLink { url }
  }
}
```

The status should be SUCCESS, and you’ll get a downloadLink, which is a signed URL that we’ll use below to let Nextclade access that tree file.

**Concatenate Consensus Genomes**

With the IDs of the consensus genomes selected in the UI, fetch the download links of all their FASTA files:

```gql
query FetchCGInfo {
  consensusGenomes (where: {
    id: {
      _in: ["018c6a24-1cbd-77fa-b123-73ebcc9654f4", ...]
    }
  }) {
    sequence { id }  # get file IDs
  }
}
```

With the resulting list of File IDs, you can concatenate them:

```gql
mutation ConcatenateConsensusGenomes {
  concatenateFiles (ids: ["018c6a24-1934-783b-9341-3608c8f82fba", "018c6a24-193c-7218-a298-e67c2fa8726b"]) {
    url
  }
}
```

The result is a signed URL that lets you access the concatenated file.

**Export to Nextclade**

Now you have 1 signed URL for the phylogenetic tree, and 1 signed URL for the FASTA file containing all the consensus genomes the user wants to export to NextClade.

With those signed URLs, generate the Nextclade URL:

```
https://clades.nextstrain.org
    &dataset-name=sars-cov-2
    ?input-tree=SIGNED_URL_TREE
    &input-fasta=SIGNED_URL_CONCATENATED_FASTA
```

Then open that link in a new tab and Nextclade will use the signed URLs to run the analysis it needs in the browser (it can do that because our bucket’s CORS setting are such that we explicitly allow the Nextclade domain to do that).

---


## Downloads

### Download a single consensus genome output ("Download all" button on report page)

Sample query (alternatively, you can fetch the `intermediate_outputs` attribute directly when you query ConsensusGenome to get info to populate the sample report page).

```gql
query getDownloadLink {
  consensusGenomes (where: {
    id: { _eq: "uuid-here" }
  }) {
    intermediate_outputs {
      downloadLink {
        url
        protocol
      }
    }
  }
}
```

### Consensus genome - concatenate into one FASTA

Launch the `bulk_download` pipeline with parameters: { "action": "concatenate", "files": [ file_ids ] }

(files are obtained from `ConsensusGenome.sequence`)

### Consensus genome - one FASTA per CG, all in 1 zip file

Launch the `bulk_download` pipeline with parameters: { "action": "zip", "files": [ file_ids ] }

(files are obtained from `ConsensusGenome.sequence`)

### Intermediate output files

Launch the `bulk_download` pipeline with parameters: { "action": "zip", "files": [ file_ids ] }

(files are obtained from `ConsensusGenome.intermediate_outputs`)

### CSV files for metadata and consensus genome metrics

In NextGen, this no longer goes through the bulk downloads system. Instead, FE makes a GQL query to fetch the information. With the result, we can generate a CSV file and [launch a download from that string](https://stackoverflow.com/a/18197341). That way, the FE can customize what information the CSV contains without having to modify the backend (does not create a BulkDownload entity)

```gql
query GetCGMetrics {
  metricsConsensusGenomes (where: {
    consensusGenome: { id: { _in: ["018c6a24-1cbd-77fa-b123-73ebcc9654f4", ...] } }
  }) {
    id
    totalReads
    mappedReads
    ...
  }
}
```

```gql
# NOTE: If Metadata stored in Rails, can query Metadata tables in Rails and return JSON to FE
query GetSampleMetadata {
  samples (where: ...) {
    name

    # Required metadata
    sampleType
    collectionDate
    collectionLocation
    waterControl

    # Metadata inherited from sequencing reads
    sequencingReads {
      edges {
        node {
          nucleicAcid
        }
      }
    }

    # Custom metadata fields
    metadatas {
      edges {
        node {
          fieldName
          value
        }
      }
    }
  }
}
```

### List bulk downloads

Can query entities for all BulkDownload entities


## Soft-deleted data
Soft-deleted data (i.e. objects where the `deletedAt` timestamp is not `null`) is filtered out of query results by default. The client can still fetch soft-deleted data if it's specifically requested.

For example, if there are 5 total samples, but 2 have been soft-deleted:
* This query:
  ```gql
  query MyQuery {
    samples {
      id
    }
  }
  ```
  will return the 3 non-deleted samples.

* And this query:
  ```gql
  query MyQuery {
    samples(where: {deletedAt: {_is_null: false}}) {
      id
    }
  }
  ```
  will return the 2 soft-deleted samples.


This also applies to aggregate queries, so:
* This query:
  ```gql
  query MyQuery {
    samplesAggregate {
      aggregate {
        count
      }
    }
  }
  ```
  will return `{count: 3}`.

* And this query:
  ```gql
  query MyQuery {
    samplesAggregate(where: {deletedAt: {_is_null: false}}) {
      aggregate {
        count
      }
    }
  }
  ```
  will return `{count: 2}`.


# Pagination

## Relay support

For pagination, we currently support it for relay-style node/edge type queries (see example below).

**Step 1: Create 3 SequencingReads, example:**

```gql
mutation CreateSequencingReads {
  createSequencingRead(
    input: {
      sampleId: "018cef3c-4a47-7b23-92b9-bd2ed5e6551f"
      protocol: midnight
      technology: Nanopore
      nucleicAcid: RNA
      hasErcc: true
      collectionId: 444
    }
  ) {
    id
    protocol
  }
}
```

**Step 2: Query page 1, where each page has 1 sequencing read:**

```gql
query GetPage1 {
  samples (where: { id: { _eq: "018cef3c-4a47-7b23-92b9-bd2ed5e6551f" } }) {
    id
    name
    sequencingReads ( first: 1 ) {
      edges {
        cursor  # for example, this returns "YXJyYXljb25uZWN0aW9uOjA="
        node {
          id
          protocol
          nucleicAcid
        }
      }
    }
  }
}
```

**Step 3: Query page 2**

```gql
query GetPage2 {
  samples (where: { id: { _eq: "018cef3c-4a47-7b23-92b9-bd2ed5e6551f" } }) {
    id
    name
    sequencingReads ( first: 1, after: "YXJyYXljb25uZWN0aW9uOjA=" ) {
      edges {
        cursor
        node {
          id
          protocol
          nucleicAcid
        }
      }
    }
  }
}
```

## Top-level pagination

We currently support top-level pagination by providing `limit` and `offset` inputs. There is [a ticket](https://czi-tech.atlassian.net/browse/CZID-8682) to extend Relay to top-level queries in the future.

Note that if you include `offset` as an input, `limit` is also required.

**In ascending order by name, get 5 samples with an offset of 10**
```gql
query GetSamples {
  samples(orderBy: {name: asc}, limitOffset: {limit: 5, offset: 10}) {
    name
  }
}
```
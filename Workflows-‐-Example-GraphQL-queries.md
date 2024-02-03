## Queries

## Get a manifest for a workflow version

```gql
query GetManifest {
  workflowVersions(where: {id: {_eq: "" }}) {
    id
    manifest
  }
}
```

## Count workflow versions for a given workflow
```gql
query CountWorkflowVersions {
  workflowVersionsAggregate(where: {workflow: {name: {_eq: "workflow_name"}}}) {
    aggregate {
      count(columns: id, distinct: true)
    }
  }
}
```

## Get all execution ids in a project
```gql
query GetAllExecutionIds {
  workflowRuns(where: {collectionId: {_eq: 444}}) {
    executionId
  }
}
```


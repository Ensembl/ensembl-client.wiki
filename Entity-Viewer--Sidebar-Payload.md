
```typescript
type Option = {
    value: string,
    label: string
};
```
```typescript
type ExternalLink = {
    label: string | null,
    url: string,
    anchor_text: string
}
```

```typescript
type EntityViewerSidebarResponse = {
    "gene_symbol": String,
    "gene_name": string,
    "stable_id" : string,
    "synonyms": string[],
    "additional_attributes" : string[],
    "function": {
        "description": string,
        "provider" : ExternalLink
    },
    "sequence": {
        "transcripts" : Option[],
        "gene": Option[]
        "tark_url" : ExternalLink
    },
    "other_data_sets": {
        "current_assembly" : string,
        "previous_versions" : string[]
    },

    "external_references" : ExternalLink[]

}

```
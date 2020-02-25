```typescript
type Option = {
    value: string,
    label: string
};

type ExternalLink = {
    label: string | null,
    url: string,
    anchor_text: string
}

type Assembly = {
    "species_name": string,
    "assembly_name": string,
    "stable_id": string
}

type Allele = {
    "allele_name": string,
    "stable_id": string
}

enum DataSetType{
    "Current assembly",
    "Gene",
    "Protein"
}

type DataSet = {
    "type": DataSetType,
    "stable_id": string
}

type Homologue = {
    "type": string,
    "stable_id": string
}

type Strain = {
    "strain_name": string,
    "stable_id": string
}

type EntityViewerSidebarResponse = {
    "gene_symbol": String,
    "gene_name": string,
    "stable_id" : string,
    "synonyms": string[],
    "additional_attributes" : string[],
    "function": {
        "description": string | null,
        "provider" : ExternalLink
    },
    "sequence": {
        "transcripts" : Option[],
        "gene": Option[]
        "tark_url" : ExternalLink
    },
    "other_data_sets": DataSet[],
    "other_assemblies": {
        "assemblies": Assembly[],
        "strains": Strain[]
    },
    "homeologues": Homologue[],
    "alternative_alleles" : Allele[],
    "external_references" : ExternalLink[]

}
```

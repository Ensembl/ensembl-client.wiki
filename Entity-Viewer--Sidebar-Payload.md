GraphQL Schema:

```typescript

type Assembly {
  name: String!
  accession_id: String!
  species: Species!
}

type Species {
  scientific_name: String!
  name: String
  strains: [Strain!]
}

type Allele = {
    allele_name: String!,
    stable_id: String!
}

type Homeologue = {
    type: string,
    stable_id: string
}

type Strain = {
    strain_name: string,
    stable_id: string
}

type Attribute = {
    description: String!
    displayName: String!
    code: String!
}

type Source {
  name: String!
  uri: String!
}

type Metadata {
  key: String!
  value: String!
  source_uri: String!
  source: Source!
}

// reference to given entity in other source
type ExternalReference {
  source: Source
  link {
    text
    uri
  }
}

type Attribute {
    code:  String! // protein coding
    label: String! // Protein Coding
}

type Slice {
  region: Region!
}


type Region {
  name: String!
  strand: Strand
  assembly: String!
}


type Gene { 
    symbol: String!
    so_term: Attribute
    externl_reference: [ExternalReference]
    additional_attributes: [Attribute]
    metadata {
        function: Metadata
        name:     Metadata!
        synonyms: [Metadata!]!
    }
    slice: Slice!

    ??? other_attributes {}
    ??? other_assemblies {}
    ??? alleles or allele_group { alternative_alleles: [Gene] }
    ??? homeologues: {} 
    ??? releated_genes/relationships: {homeologues, orthologues & alternative_alleles }
}

```

Suggested structure of the transformed payload:

```typescript
type Option = {
    "value": string,
    "label": string
};

type ExternalLink = {
    "label": string | null,
    "url": string,
    "anchor_text": string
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

type Homeologue = {
    "type": string,
    "stable_id": string
}

type Strain = {
    "strain_name": string,
    "stable_id": string
}

type AdditionalAttribute = {
    description,
    displayName,
    code
}
type EntityViewerSidebarResponse = {
    "gene_symbol": string,
    "gene_name": string,
    "stable_id" : string,
    "dbprimary_acc" : string, // HGNC:1101
    "synonyms": string[],
    "additional_attributes" : AdditionalAttribute[],
    "function": {
        "description": string | null,
        "provider" : ExternalLink
    },
    "sequence": {
        "transcripts" : Option[],
        "gene": Option[], // Find out if there is any indication to enable these options
        "tark_url" : ExternalLink
    },
    "other_data_sets": DataSet[],
    "other_assemblies": {
        "assemblies": Assembly[],
        "strains": Strain[]
    },
    "homeologues": Homeologue[],
    "alternative_alleles" : Allele[],
    "external_references" : ExternalLink[]

}
```

Questions to ask Kieron:
* Display name for biotypes
* A way to retrieve alternative assemblies { assemblies -> gene_id => {species, name}}
* Specifically retrieve all the external references from the metadata



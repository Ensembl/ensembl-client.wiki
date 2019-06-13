# ASIDE: HOW DO WE PASS ARRAY PARAMETERS WHEN WE SEND GET REQUESTS?

using brackets in the parameter name, like this?
`GET /example_objects?genome_id[]=homo_sapiens37&genome_id[]=homo_sapiens38&foo=bar&baz[]=quoxx`

or multiple parameters without the brackets, like this (Dan's favourite)?
`GET /example_objects?genome_id=homo_sapiens37&genome_id=homo_sapiens38&foo=bar&baz=quoxx`

or using comma-separated values, like this?
`GET /example_objects?genome_id=homo_sapiens37,homo_sapiens38`

or doing some sort of JSON.stringify of the array, like this:
`GET /example_objects?genome_id="[homo_sapiens37,homo_sapiens38]"`

---

We will go ahead with Dan's version as it works for flask.
`GET /example_objects?genome_id=homo_sapiens37&genome_id=homo_sapiens38&foo=bar&baz=quoxx`

# SPECIES SELECTOR

## SEARCH ENDPOINT

Example of response

```typescript
const sampleMouseSearchResponse = {
  matches: [
    [
      // <-- note the nested array
      {
        genome_id: 'mus_musculus',
        reference_genome_id: null,
        common_name: 'Mouse',
        assembly_name: 'GRCm38.p6',
        scientific_name: 'Mus musculus',
        matched_substrings: [
          {
            length: 3,
            offset: 0,
            match: 'common_name'
          }
        ]
      }
    ]
  ]
};
```

## ALTERNATIVE ASSEMBLIES ENDPOINT

The endpoint accepts `genome_id` as a parameter. The response does not include the assembly associated with the `genome_id` in the request

Example response:

```typescript
const sampleAlternativeAssembliesResponse = {
  alternative_assemblies: [
    {
      assembly_name: 'GRCm38.p5',
      genome_id: 'mus_musculus_bdc'
    }
  ]
};
```

## POPULAR SPECIES ENDPOINT

Currently the frontend assumes that the response shape will be as follows:

```typescript
const popuparSpeciesResponse = {
  popular_species: [
    {
      genome_id: 'homo_sapiens38',
      reference_genome_id: null,
      common_name: 'Human',
      scientific_name: 'Homo sapiens',
      assembly_name: 'GRCh38',
      image: 'https://some-host-name/some-path-to-imageshuman38.svg'),
      division_ids: [],
      isAvailable: true
    },
  ]
}
```

The assembly_field was included, because the initial design required displaying it in the tooltip.

However, the design changed recently; see https://xd.adobe.com/view/38482aac-ac76-4d51-57e7-35bd3d85a424-4e79/screen/4d07bcb2-3b98-4de8-b07e-8c9754ce2033/ss-tooltip-human-38. THe latest changes make the assembly_name field redundant and pose the question of whether the subtype field will also be needed here.

Fields on this object should not be semantically different from identically named fields in the search match object

**NOTE**: Design of this endpoint is related to the design of the search endpoint, because if we switch to having alternative assemblies in the search match result, we will have to add the same field to the popular species objects (because both searching for a species using the search box, and selecting a species by pressing a popular species button should display the assembly, or a selector of assemblies).

**NOTE**: The backend should host images associated with the popular species (and it should be easy to update them).

# GENOME BROWSER

## URL SCHEMA

`/app/browser/:genome_id?location=13:blah-blah&focus=human_sapiens37:region:13:1234-123456`

focus is an optional parameter
we want a namespace for the value of the focus parameter (gene, transcript, region?)

**Question:** What do focus objects mean, what do they do? Specifically, should you be able to share a url with a focus object that is a region? Do we expect anything focus-object-specific to appear in the trackpanel if focus object is a region?
Walk us through the behaviour of the reset button (for region focus objects).

If the focus object is a `gene:stable_id`, and someone presses the reset button, how do we convert the focus object into the target destination?

## EXAMPLE OBJECTS ENDPOINT

_Scenario 1:_ user navigates from Species Selector screen to Genome Browser screen for the first time. At this point, we know genome_id of the selected species, but we do not know coordinates of the region that genome browser should show. We should request example objects passing to the endpoint a single genome_id

_Scenario 2:_ user has selected several species in Species Selector and navigates to the Home screen. We should show multiple example objects (for all selected species), see https://xd.adobe.com/view/38482aac-ac76-4d51-57e7-35bd3d85a424-4e79/screen/edea57aa-b851-49b7-9703-6283806b5c38/HOME-human-wheat-from-browser. Therefore, we request example objects passing to the endpoint multiple genome_id's

_Scenario 3:_ User follows direct link to genome browser. From the url, they know genome_id, location and perhaps the focus object, but do not know species information to show in the selected species tab (see e.g. https://xd.adobe.com/view/38482aac-ac76-4d51-57e7-35bd3d85a424-4e79/screen/b8580540-5069-4cc5-9c27-e417170b6c6c/gb-human-gene-1-transcript-select). So there should be an endpoint for getting this information by genome_id:

Example objects array contains only ids of example objects, which are then fetched separately

```typescript
const genomeInfoResponse = {
  genome_info: {
    homo_sapiens37: {
      genome_id: 'homo_sapiens37',
      reference_genome_id: null,
      common_name: 'Human',
      assembly_name: 'GRCh37',
      scientific_name: 'Homo sapiens',
      example_objects: [
        'human_sapiens37:gene:ENSG000001',
        'humans_sapiens37:region:18:189789-189989'
      ]
    }
  }
};
```

## TRACK CATEGORIES

Rationale for this endpoint: track categories belong to a genome rather than to an object; but since they are a large payload it would be expensive to include them in the genome_info endpoint

/track_categories?genome_id=... (single genome id)

```typescript
const trackCategoriesResponse = {
  genome_id: 'homo_sapiens38',
  track_categories: [
    {
      label: 'Genes & transcripts',
      track_category_name: 'genes-transcripts',
      track_list: [
        {
          additional_info: 'Forward strand',
          colour: 'DARK_GREY',
          label: 'Protein coding genes',
          track_name: 'gene-pc-fwd'
        },
        {
          additional_info: 'Forward strand',
          colour: 'GREY',
          label: 'Other genes',
          track_name: 'gene-other-fwd'
        },
        {
          additional_info: 'Reverse strand',
          colour: 'DARK_GREY',
          label: 'Protein coding genes',
          track_name: 'gene-pc-rev'
        },
        {
          additional_info: 'Reverse strand',
          colour: 'GREY',
          label: 'Other genes',
          track_name: 'gene-other-rev'
        }
      ],
      types: ['Genomic']
    },
    {
      label: 'Assembly',
      track_category_name: 'assembly',
      track_list: [
        {
          label: 'Contigs',
          track_name: 'contig'
        },
        {
          label: '%GC',
          track_name: 'gc'
        }
      ],
      types: ['Genomic']
    },
    {
      label: 'Comparative genomics',
      track_category_name: 'comparative-genomics',
      track_list: [],
      types: ['Genomic']
    },
    {
      label: 'Short variants',
      track_category_name: 'short-variants',
      track_list: [
        {
          label: '1000 Genomes all SNPs & indels',
          track_name: 'snps-and-indels'
        }
      ],
      types: ['Variation']
    },
    {
      label: 'Somatic variants',
      track_category_name: 'somatic-variants',
      track_list: [],
      types: ['Variation']
    },
    {
      label: 'Structural variants',
      track_category_name: 'structural-variants',
      track_list: [],
      types: ['Variation']
    },
    {
      label: 'Experiment design',
      track_category_name: 'experiment-design',
      track_list: [],
      types: ['Genomic', 'Expression', 'Variation']
    },
    {
      label: 'References & evidence',
      track_category_name: 'references-evidence',
      track_list: [],
      types: ['Genomic']
    },
    {
      label: 'Regulatory features',
      track_category_name: 'regulatory-features',
      track_list: [],
      types: ['Expression']
    },
    {
      label: 'Gene expression correlations',
      track_category_name: 'gene-expression',
      track_list: [],
      types: ['Expression']
    },
    {
      label: 'Other regulatory regions',
      track_category_name: 'regulatory-regions',
      track_list: [],
      types: ['Expression']
    }
  ]
};
```

## ENSEMBL OBJECT ENDPOINT

_Scenario:_ User navigates to a gene on genome browser. Track panel should show all transcripts related to this gene (see design: https://xd.adobe.com/view/38482aac-ac76-4d51-57e7-35bd3d85a424-4e79/screen/b8580540-5069-4cc5-9c27-e417170b6c6c/gb-human-gene-1-transcript-select). Thus, we need an endpoint for this:

GET `/ensembl_objects?object_id=blah`, e.g.: `/ensembl_objects?object_id=human_sapiens37:gene:ENSG00000139618`

```typescript
const objectInfoResponse = {
  ensembl_objects: {
    bio_type: 'protein coding',
    label: 'BRCA2',
    ensembl_object_id: 'human_sapiens37:gene:ENSG00000139618',
    genome_id: 'human_sapiens37',
    location: {
      chromosome: '13',
      end: 32437359,
      start: 32271473
    },
    object_type: 'gene',
    spliced_length: 84793,
    stable_id: 'ENSG00000139618',
    strand: 'forward'
  }
};
```

This endpoint will not support multiple ensembl objects i.e. only one ensembl object per request can be retrieved.

## ENSEMBL OBJECT TRACK LIST

GET `/ensembl_object/:object_id/track_list`

```typescript
const objecttrack_listResponse = {
  track_list: [
    {
      additional_info: 'Protein coding',
      child_tracks: [
        {
          additional_info: 'Protein coding',
          colour: 'BLUE',
          label: 'ENST00000380152.7',
          ensembl_object_id: 'human_sapiens37:transcript:ENST00000380152.7',
          support_level: 'MANE Select',
          track_name: 'gene-feat'
        },
        {
          additional_info: 'Nonsense mediated decay',
          colour: 'GREY',
          label: 'ENST00000470094.1',
          ensembl_object_id: 'humans_sapiens37:transcript:ENST00000470094.1',
          support_level: 'TSL:5',
          track_name: 'gene-feat'
        }
      ],
      label: 'BRCA2',
      ensembl_object_id: 'human_sapiens37:gene:ENSG00000139618',
      track_name: 'gene-feat'
    }
  ]
};
```

# DISCUSS

- Do we want to be able to share Genome Browser views with several species tabs open (e.g. BRCA2 for human and some other region for Mouse, and some other region for Dog, etc.)? If yes, then what should be the mechanism for that (we understand that there is no way we can have this ready for June)?

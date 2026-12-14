# Work Description

The Work Description section of Marva contains all the BIBFRAME components used to describe the intellectual or artistic content of a bibliographic resource. Each component corresponds to specific MARC fields and follows a consistent pattern of Scope, Folio/MARC mapping, and detailed instructions.

*: Official RDA contains thousands of elements and over 10,000 options. The element links below provide some basic reference and possible initial check points for related cataloging policy. Continue to check resources beyond the Toolkit, including the relevant application profile and metadata guidance documents, to answer cataloging questions.

## Components

| BIBFRAME Component | Description | MARC Field(s) | Official RDA * |
|-----------|-------------|----------------|----------------|
| [Expression of (search for a Hub)](expression-hub.md) | Add a uniform title to a Work description | 130, 240 | [Work > preferred title of work](https://access.rdatoolkit.org/en-US_ala-f21836a5-7397-341a-bd4c-bd641e765511/253e34bf-5119-4e79-a983-2989172b1b0b) <br> [Work > authorized access point for work](https://access.rdatoolkit.org/Content/Index?externalId=en-US_ala-086aad00-3bd2-3cc1-8dd0-52a5353b227b) |
| [Work type](work-type.md) | Type of work | Leader, byte 6 | n/a |
| [Creator of Work](contributors.md) | Person, family, corporate body, jurisdiction, or conference that is the creator | 1XX | [Work > creator agent of work](https://access.rdatoolkit.org/en-US_ala-6277a869-961d-379f-8ae8-7ec159052a26) <br> [Work > creator person of work](https://access.rdatoolkit.org/en-US_ala-8ac5f265-a8bc-34e3-9a6f-95b46e9989be) <br> [Work > creator family of work](https://access.rdatoolkit.org/en-US_ala-c401692a-8d45-328a-9272-dd041a045c83) <br> [Work > creator corporate body of work](https://access.rdatoolkit.org/en-US_ala-017efb0a-3cd2-3797-9225-72ea771cba91) |
| [Title Information](title-information.md) | Title, Variant title and Parallel title of the Work | 245 $a, $n, $p ; 246 | [Work > title of work](https://access.rdatoolkit.org/Content/ContentById/dae851a8-c502-4f4a-9331-405408feec03) <br> [Manifestation > title proper](https://access.rdatoolkit.org/en-US_ala-4b9291c5-f525-37fd-b661-c469e763ce8a) |
| [Contributors](contributors.md) | Person(s), family(ies), corporate body(ies), jurisdiction(s), or conference(s) that are contributors | 7XX | [Work > related agent of work](https://access.rdatoolkit.org/en-US_ala-4b9291c5-f525-37fd-b661-c469e763ce8a) <br> [Expression > related agent of expression](https://access.rdatoolkit.org/en-US_ala-161ffefc-6e0f-3570-8edf-fd414bd6a066) <br> [Manifestation > related agent of manifestation](https://access.rdatoolkit.org/en-US_ala-dcb88128-0780-3036-be8c-91c7e5ef395c) |
| [Notes about the Work](notes-about-work.md) | Notes relating to the Work | 5XX | [Work > note on work](https://access.rdatoolkit.org/en-US_ala-521fa629-f515-3247-9db0-f03e8736bf15) |
| [Contents](contents.md) | Contents of the Work | 505 | [Manifestation > related expression of manifestation](https://access.rdatoolkit.org/en-US_ala-3d658370-5008-3f74-bc4d-dcc6c558c837) |
| [Summary](summary.md) | Summary of the Work | 520 | [Work > summary](https://access.rdatoolkit.org/en-US_ala-d32fd842-3845-313d-aaae-60521e4df6ae) |
| [Subjects](subjects.md) | Controlled access to subject content | 600, 610, 611, 630, 650, 651 | [Subject Heading Manual PDF Files](https://www.loc.gov/aba/publications/FreeSHM/freeshm.html) |
| [Geographic Coverage](geographic-coverage.md) | Geographic coverage of the Work | 043 | [Work > coverage of content](https://access.rdatoolkit.org/en-US_ala-b0a21725-2202-38d3-a1de-7be8199d845b) |
| [Genre/Form](genre-form.md) | Genre or form of the Work | 655, 6XX $v, 008/24-27, 008/29 | [Work > category of work](https://access.rdatoolkit.org/en-US_ala-28e39ed9-43ec-3a0d-bd30-83c805efaa8c) |
| [Classification Numbers](classification-numbers.md) | Classification and call numbers | 050, 051, 082 | n/a |
| [Intended Audience](intended-audience.md) | Intended audience of the Work | 008/22, 521, 385 | [Work > intended audience of representative expression](https://access.rdatoolkit.org/en-US_ala-d69eefb5-d2bd-3dba-8faf-4090bb26ebf7) |
| [Content Type](content-type.md) | RDA Content type of the Work | 336 | [Expression > content type](https://access.rdatoolkit.org/en-US_ala-1a6a5219-2cd5-3762-87e8-6ee28e327b8b) |
| [Language](language.md) | Language(s) of the Work | 008/35-37, 041 | [Work > language of representative expression](https://access.rdatoolkit.org/en-US_ala-9dbad164-5722-3594-acc9-ed80b49c9e2b) <br> [Expression > language of expression](https://access.rdatoolkit.org/Content/ContentById/c7e1d75e-e833-42a5-8010-34fd205aa9a3) |
| [Illustrative Content](illustrative-content.md) | Presence of illustrations | 008/18-21 | [Manifestation > illustrative content](https://access.rdatoolkit.org/en-US_ala-126a56dc-d07f-34bf-9e42-0bfa48a3e574) |
| [Color Content](color-content.md) | Presence of color illustrations | 300 $b | [Expression > colour](https://access.rdatoolkit.org/Content/ContentById/a14be2d7-3f4d-4ea0-bc50-5f27ab33aa48) <br> [Manifestation > colour content](https://access.rdatoolkit.org/en-US_ala-26e5e1f2-b7fb-383b-954a-b2560eb6eb40)  |
| [Supplementary Content](supplementary-content.md) | Bibliographies, indexes, etc. | 008/24-27, 008/31 | [Manifestation > supplementary content](https://access.rdatoolkit.org/en-US_ala-9d596c05-acc2-39b5-b52a-3274c90ab41d) |
| [Government Publication](government-publication.md) | Government involvement | 008/28 | [Manifestation > category of manifestation](https://access.rdatoolkit.org/en-US_ala-e3398611-9e88-31d1-835f-2c8aabab79b0) |
| [Input Transcribed Series](input-transcribed-series.md) | Transcribed series statement | 490 | [Manifestation > series statement](https://access.rdatoolkit.org/en-US_ala-60344275-5627-3f0e-9a61-438b6d27a5fa)  |
| [Search Related Work/Series](search-related-work.md) | Related works and series lookup | 7XX, 8XX | [Work > related work of work](https://access.rdatoolkit.org/en-US_ala-6d59d341-e10b-3a49-a076-807d014be546) |
| [Script](script.md) | Script of the Work | 546 $b | [Expression > script](https://access.rdatoolkit.org/en-US_ala-a89bae56-7f62-3c32-bd61-51fc145b0385) |
| [Date of Work](date-of-work.md) | Date of Work | 046 $k | [Work > date of work](https://access.rdatoolkit.org/en-US_ala-a23c8e78-ebc8-34ea-9a63-23c35b9c36ba) <br> [Expression > date of expression](https://access.rdatoolkit.org/en-US_ala-04e1ab9d-f78a-38b1-877b-f6e8670f49a3) |
| [Country of Origin](country-of-origin.md) | Country of origin of the Work | 370 $g | [Work > place of origin of work](https://access.rdatoolkit.org/en-US_ala-4a02af89-66ae-3c18-963f-1535c3d6d970) |
| [(Time) Coverage of the Content](time-coverage.md) | Time content associated with the Work | 045, 500 | [Work > coverage of content](https://access.rdatoolkit.org/en-US_ala-b0a21725-2202-38d3-a1de-7be8199d845b) |
| [Dissertation](dissertation.md) | Dissertation or thesis information | 502 | [Work > dissertation or thesis information](https://access.rdatoolkit.org/en-US_ala-cee24c77-b8b3-37ec-a34d-c3be11f2b504)  |

[Back to Table of Contents](../index.md)

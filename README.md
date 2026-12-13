# ESCO dataset

ESCO (European Skills, Competences, Qualifications and Occupations) is the European
Commission's classification of occupations and skills. It links occupations to the
skills and competences they require, and organises both into hierarchies.

This repository holds the English-language CSV release: 19 files covering
occupations, skills, skill groups, the relations between them, and the supporting
scheme and dictionary files. Every concept is identified by a URI under
`http://data.europa.eu/esco/`, which is how rows in different files refer to each
other (for example `occupationUri` and `skillUri` in the relation files).

## Files

| File | Contents |
| --- | --- |
| `occupations_en.csv` | Occupations, one per row: preferred and alternative labels, ISCO group, definition, scope note, status, code, NACE code. |
| `skills_en.csv` | Skills and competences, one per row: type (knowledge or skill/competence), reuse level, labels, definition, scope note. |
| `skillGroups_en.csv` | Skill groups, identified by ISCED-F codes, that skills are grouped under. |
| `occupationSkillRelations_en.csv` | Which skills each occupation requires, each flagged `essential` or `optional`. The largest file in the set. |
| `skillSkillRelations_en.csv` | Relations between skills (original skill to related skill), each flagged `essential` or `optional`. |
| `broaderRelationsOccPillar_en.csv` | Broader relations in the occupations pillar (each concept to its broader concept). |
| `broaderRelationsSkillPillar_en.csv` | Broader relations in the skills pillar (each concept to its broader concept). |
| `ISCOGroups_en.csv` | ISCO occupational groups, the classification level occupations are mapped to. |
| `skillsHierarchy_en.csv` | Four-level hierarchy of skills with codes, descriptions and scope notes. |
| `conceptSchemes_en.csv` | Concept schemes and their top concepts. |
| `dictionary_en.csv` | Data dictionary: each column of each file with its SKOS/RDF property and description. |
| `transversalSkillsCollection_en.csv` | Transversal skills collection. |
| `languageSkillsCollection_en.csv` | Language skills collection. |
| `digitalSkillsCollection_en.csv` | Digital skills collection. |
| `digCompSkillsCollection_en.csv` | DigComp digital competence skills collection. |
| `greenSkillsCollection_en.csv` | Green skills collection. |
| `researchSkillsCollection_en.csv` | Research skills collection. |
| `researchOccupationsCollection_en.csv` | Research occupations collection. |
| `greenShareOcc_en.csv` | Share of green skills per occupation and per ISCO group. |

## Source

ESCO data published by the European Commission. The concept URIs in the files are
under `http://data.europa.eu/esco/`.

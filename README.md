## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> ChEBI · Independent study guide

[Explore ChEBI in WebVOWL](https://webvowl.thompsonaxiomata.com/#chebi-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#chebi-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/chebi/) · [Publisher resource](https://www.ebi.ac.uk/chebi/)

2026-12-17 · EMBL-EBI. Complete OWL class index, including deprecated identifiers. Displays named parents and existential links. [Publisher source](https://ftp.ebi.ac.uk/pub/databases/chebi/ontology/chebi.owl.gz)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="ChEBI architecture: domain"></a>

**[About this map](axiomata/README.md)**

<p align="center"><a href="https://thompson-axiomata.github.io/ChEBI/"><img src="https://raw.githubusercontent.com/thompson-axiomata/ChEBI/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of ChEBI, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/ChEBI/) · 238,388 classes, 0 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/chebi.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/chebi> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/chebi/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/chebi.html) |

Chemical Entities of Biological Interest identifies chemical entities and roles. Use the publisher for releases. The GitHub project provides an overview and license.

```mermaid
flowchart LR
    A["Chemical entity"] -->|"has role"| B["Solvent role"]
    B -->|"realized in"| C["Dissolution"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [ebi-chebi/ChEBI](https://github.com/ebi-chebi/ChEBI) at [`7b28409008`](https://github.com/ebi-chebi/ChEBI/commit/7b28409008fdc8bdb22c1368a650b96b4372c55d). The diagram and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/ChEBI/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=ChEBI">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=ChEBI">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=ChEBI">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=ChEBI">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=ChEBI">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=ChEBI">Book a call</a></p>

---

# Chemical Entities of Biological Interest (ChEBI)

Chemical Entities of Biological Interest ([ChEBI](http://www.ebi.ac.uk/chebi)) is a freely available dictionary of molecular entities focused on ‘small’ chemical compounds. The term ‘molecular entity’ refers to any constitutionally or isotopically distinct atom, molecule, ion, ion pair, radical, radical ion, complex, conformer, etc., identifiable as a separately distinguishable entity. The molecular entities in question are either products of nature or synthetic products used to intervene in the processes of living organisms. ChEBI incorporates an ontological classification, whereby the relationships between molecular entities or classes of entities and their parents and/or children are specified.

ChEBI uses nomenclature, symbolism and terminology endorsed by the following international scientific bodies:

International Union of Pure and Applied Chemistry (IUPAC)
Nomenclature Committee of the International Union of Biochemistry and Molecular Biology (NC-IUBMB)
Molecules directly encoded by the genome (e.g. nucleic acids, proteins and peptides derived from proteins by cleavage) are not as a rule included in ChEBI.

All data in the database is non-proprietary or is derived from a non-proprietary source. It is thus freely accessible and available to anyone. In addition, each data item is fully traceable and explicitly referenced to the original source.

### Aims:

1. Given a hypothetical drug-disease association, propose a mechanism using known drug-gene and disease-gene interactions. Simplify and visualize the proposed pathway.

2. Based on the proposed pathways, suggest new drug-disease associations as potential new indications for drugs.

### Methods:
Interrogate bio2rdf for drug-gene and disease-gene associations
Exploit known protein-protein interactions (Intact) to expand genes possibly associated with drug of interest.
Infer disease enriched by the genes associated with drug of interest.

1. Extract relevant data sources.

2. Create a local sparql endpoint of collated data

3. Visualize paths between drug-disease using relfinder.

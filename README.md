# Disease genes and disease module on the Human Protein Network


<p align="center">
  <img src="Readme_demo.png" alt="" width="600">
</p>

This project generates a functional network by integrating human protein-protein interactions and gene ontology functions as data sources.

The resulting similarity network is projected onto a sphere, where disease-associated genes are highlighted with distinct colors. The largest connected component of the disease network is positioned at the center of the sphere.

To extend the disease network and identify functionally related disease genes, a random walk with restart (RWR) propagation algorithm is applied.

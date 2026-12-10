---
title: "Clique-based method for social network clustering"
collection: publications
permalink: /publication/ouyang2020clique
excerpt: 'In this paper, we developed a clique-based method for social network clustering. 
  A new index evaluating the quality of clustering results was proposed alongside an algorithm for inference.
  A statistical procedure of controlling under- and over-clustering was practically introduced. Simulation studies
  were carried out using stochastic blockmodels.'
date: 2019-04-02
venue: 'Journal of Classification'
paperurl: 'https://doi.org/10.1007/s00357-019-9310-5'
citation: 'Ouyang, G., Dey, D. K. and Zhang, P. (2020). 
  &quot;Clique-based method for social network clustering.&quot;
  <i>Journal of Classification</i>, <b>37</b>(1), 254--274.'
---
In this article, we develop a clique-based method for social network clustering. 
We introduce a new index to evaluate the quality of clustering results, and propose an efficient algorithm based on 
recursive bipartition to maximize an objective function of the proposed index. 
The optimization problem is NP-hard, so we approximate the semi-optimal solution via an implicitly restarted Lanczos method. 
One of the advantages of our algorithm is that the proposed index of each community in the clustering result is guaranteed 
to be higher than some predetermined threshold, <i>p</i>, which is completely controlled by users. We also account for the situation that p is unknown. 
A statistical procedure of controlling both under-clustering and over-clustering errors simultaneously is carried out 
to select localized threshold for each subnetwork, such that the community detection accuracy is optimized. 
Accordingly, we propose a localized clustering algorithm based on binary tree structure. Finally, we exploit the stochastic blockmodels 
to conduct simulation studies and demonstrate the accuracy and efficiency of our algorithms, both numerically and graphically.

[BibTex](https://panpanzhang99299.github.io/files/ouyang2020clique.bib)

[Download paper here](https://doi.org/10.1016/j.spl.2014.09.016)

[Mathematical review](https://mathscinet.ams.org/mathscinet-getitem?mr=4111894)

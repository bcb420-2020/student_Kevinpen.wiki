When we use clustered heatmaps, we tend to see from the picture how similar the grouped genes are. 
Cluster is based on a distance or similarity metric. But the cluster generated will lose some information of the distances between elements, so based on cluster alone is not enough to decide the actual distance, hence can't decide which are the most similar genes from the heatmap.

This is a caveat when viewing these heatmaps.

Concider for example the following dots in the plane:

![](https://github.com/Kevinpen/student_Kevinpen/blob/master/image/ss1.png)

and the cluster of the dots:

![](https://github.com/Kevinpen/student_Kevinpen/blob/master/image/ss2.png)

Dots 1,2,3,4,5 definitely cluster together, and form most closed elements group. But dots 6 and 13, which is the the most close to dot2 or dot4? The cluster has no information.

The distance definition above is most natural Euclidian, for more "unnatural" distances, like the similarity of genes, the situation is more away from intuition, and we can draw less conclusion based on cluster. 

# Reference: 
The above plots are from "NCSS Statistical Software", link: https://ncss-wpengine.netdna-ssl.com/wp-content/themes/ncss/pdf/Procedures/NCSS/Clustered_Heat_Maps-Double_Dendrograms.pdf
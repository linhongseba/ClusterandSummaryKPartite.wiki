# Table of Content
- [Publication](#related-publications)
- [Code Location](#code-location)
- [Usage](#usage)
- [Q and A](#common-questions)

# Related Publications
Unsupervised Entity Resolution on Multi-type Graphs.
Linhong Zhu, Majid Ghasemi-Gol, Pedro Szekely, Aram Galstyan and Craig Knoblock.
To be appeared in International Sematic Web Conference (ISWC), 2016. 
# Code Location
matlab/
  code/
    Basic_clustering/

    Implementation of graph summarization algorithm when
    the number of supernodes (i.e., clusters) are given as
    an input parameter.

    Usage: see the examples in the Demo code.

Search_clustering/

    Implementation fo the graph summarization algorithm
    whtn the number of supernodes (i.e., clusters) is
    computed automatically.

IOfunction/

    Shared code for loading data from disk and saving data
    to disk.

visualization/

    The Matlab visualization code to visualize the
    K-partite graph.  It reads data files directly (does
    not use IOfunction).

Demo_code/
    Citeseer/
    The .txt files are sample files.

    The input files are:
        author2author.txt   These two files record similarities between
        paper2paper.txt     the same-type vertices.

        author2attr.txt     These three files recode the co-occurrance
        author2paper.txt    between different types of vertices.
        paper2word.txt

    The ground truth files, provided to evaluate the
    performance of the clustering software:

            author2cluster_gnd.txt
            paper2cluster_gnd.txt

    The metadata files are '*-sort.txt". These are the
    "*.txt" files sorted by the second column.

    runpaper.m  Call the cluster search implementation.  It loads the data from
            input files, forming cell structure A, where A[i,i] is the
            similarity between same-type vertices, and A[i,j] is the
            co-occurance between different types of vertices.

            See GraphSumPlus.m for more documentation.

    runpapergrid.m  Call the basic cluster implementation where we vary the number
            of supernodes from 20 through 640 by factors of 2. It loads
            the input files and forms cells as described above.

            See GraphSum.m for more documentation.

    runscale.m   random sample [10-100] percentage of data and test the scalability.

Demo_code/
         /product/
    The input files are:
        product2attr.txt

            based on breaking the title, description,
            manufacturer, and price fields of the raw
            data (see below)) into tokens (merged into
            a single class, not distinguished by
            prefixes) and linking by TFID f-score
            (weighted co-occurance) to product ID.

        product2product.txt

                constructed by title similarity.

    The ground truth files (copied from the folder, below):

        product-GT-int.txt
        product-GT-string.txt

    The code:
        runproduct.m

        Call the basic cluster implementation where we
        vary the number of supernodes from 20 through
        640 by factors of 2. It loads the input files
        and forms cells as described above.

        See GraphSum.m for more documentation.

        runproductplus.m

        Call the cluster search implementation.  It
        loads the data from input files, forming cell
        structure A, where A[i,i] is the similarity
        between same-type vertices, and A[i,j] is the
        co-occurance between different types of
        vertices.

        See GraphSumPlus.m for more documentation.

        runscale.m   random sample [10-100] pencentage of data and 
                 test the scalability.

        productindex.txt

            the hashmap from the product ID string to
            an integer ID (between 1 to N, the number
            of products).

        attrindex.txt

            the hashmap from the attribute tokens to
            integer IDs (starting with 1, compact)

            Amzon_GoogleProducts_perfectMapping.csv

            This is the ground truth mapping.

        product-GT-int.txt

            The ground truth with the integet ID of
            the product mapped to the cluster ID.

        product-GT-string.txt

            The ground truth with the string ID of the
            product mapped to the cluster ID.

# Usage
   ## Simple Graph Summarization

   % function [B,C,fs]=GraphSum(A,[param,value])
%

% Input: 

  k-partite graph A, given as cell array with matrix A{i,j}=A{j,i}
      describing weights between vertices of color i and those of color j

Additional optional input [param,value]:

> 
clusters:      number of vertex clusters of given color (default [2 ...2])
>
numit:       number of iterations numit (default 1000)
>
abort:       abort iteration if (normalized) change of cost function is below this threshold (default 1e-10)
>
verbose:     text output (default true)
>
verbosecompact:  compact text output during counting (default true)
> 
  



Output:
>
   B   k-partite summary graph
>
   C   the mapping between original vertices and super nodes in summary graph
>
   fs  cost function value in each iteration

 Output is such that Aij-Ci*Bij*Cj' has minimal Frobenius norm.

## Advanced Graph Summarization


 Input: 
   k-partite graph A, given as cell array with matrix A{i,j}=A{j,i}
       describing weights between vertices of type i and those of type j

 Additional optional input [param,value]:
>
   clusters   maximum number of super vertices (default n)
>
   numit       number of iterations numit (default 500)
>
   abort       abort iteration if (normalized) change of cost function is below this treshold (default 1e-10)
>
   verbose     text output (default true)
>
   verbosecompact  compact text output during counting (default true)

 Output:
   Summary   a summary k-paritite super graph
>
   Cluster   clustering cell vector of the $k$-type vertices
> 
 fs  cost function value 


%
% Output is such that Aij-Ci*Bij*Cj' has minimal Frobenius norm.
%
# Common questions




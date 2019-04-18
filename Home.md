Welcome to the Data imputation for visualisation wiki!

Content

<b>[Introduction](#L1)<br>
<b>[Data with gaps](#L2)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Representation of incomplete points](#L21)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Distance between complete and incomplete point](#L22)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Distance between two incomplete points](#L23)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;kNN data repair](#L24)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;SVD with gaps](#L25)<br>
<b>[Results](#L3)<br>
<b>[Conclusion](#L4)<br>
<b>[References](#L5)<br>

## <a name="L1">Introduction
Let us consider problem of visualisation of incomplete data (data with missing values).

There are two main approaches of data visualisation: multidimensional scaling and principal objects. Principal object approaches can be presented as partial case of multidimensional scaling [[1](#R1)]. The main difference for us is creation of close form procedure of finding of coordinates of any point in low dimensional space by principal objects approach. Alternative multidimensional scaling approach works with similarity matrix only. This means that there is no way to find coordinates of low dimensional projection of any new point. There are many different principal objects [[2](#R2), [3](#R3), [4](#R4), [5](#R5), [6](#R6), [7](#R7), [8](#R8), [9](#R9), [10](R10)] from Principal Components (PCs) and principal curves to elastic maps and principal graphs.

All data visualisation methods are based on the distance between two points or distance between data point and principal object. Really we always can transfer any particular task to calculation distances between two points.
Distance between two incomplete points can be easily defined (see “Distance between two incomplete points”). The main drawback of such approach is long calculation. This does not mean usage of twice more time but adding one or two orders for time consumption.

As a result it is preferable to complete data (impute all missing values) before visualisation. There are many different data imputation approaches [[11](#R11)]. Widely used multiple imputation is not appropriate for our purpose because these methods create cloud of points instead of one point and confuse user by showing, for example, wrong density.

We consider four methods of data imputation: probabilistic PCA [[12](#R12)], kNN [[13](#R13)], unrestricted and restricted singular value decomposition proposed in this work.

There are very important question for method comparison: what does it mean "good" data imputation?

## <a name="L2">Data with gaps
In this section we consider calculation of distance for data with gaps.
### <a name="L21">Representation of incomplete points
There are two representation of points with gaps (missed coordinates): unrestricted (we have linear manifold with missed coordinates as basis) or restricted (for each coordinate we have interval of acceptable values).

Restricted representation can have individual restriction (intervals) for each data point or common restriction (the same intervals for all points).

Let us consider set of intervals _I<sub>1</sub>,&hellip;,I<sub>n</sub>,I<sub>k</sub>=_[_L<sub>k</sub>,U<sub>k</sub>_] where _L<sub>k</sub>_ is low border and _U<sub>k</sub>_ us upper border of interval _I<sub>k</sub>_. Let incomplete point _d_ contains missed values in coordinates _d<sub>g</sub>, g&isin;G_ where _G&sub;{1,&hellip;,n}_. Let us denote 

<img height=45 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form001.png"/>

point with zeros on the place of missed coordinates. Then point _d_ can be represented as multidimensional interval

<img height=54 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form002.png"/>

It is necessary to note that representation (2) is valid for both restricted and unrestricted representation with finite intervals in case of restricted representation and infinite intervals otherwise.

### <a name="L22">Distance between complete and incomplete points

There are two possible tasks: calculation of distance between complete and incomplete data points and calculation of distance between two incomplete data points. In this section we consider calculation of distance between complete point _y_ and multidimensional interval _I<sub>d</sub>_ (2) for data point _d_ with set of missed coordinates _G_. Set of known coordinates is _G&#773;_. In accordance with definition of distance between point and set [[14](#R14)] we have 

<img height=33 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form003.png"/>

For Euclidean distance we can write

<img height=120 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form0031.png"/>

All summands in the sum under infimum operator are independent and we can rewrite this formula as

<img height=50 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form004.png"/>

For unrestricted representation we have the zero second summand in (4). For restricted intervals we have

<img height=88 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form005.png"/>

Formula (5) can be used for unrestricted case too (with _L<sub>i</sub>=-&infin;,U<sub>i</sub>=&infin;_).

### <a name="L23">Distance between two incomplete points






### <a name="L24">kNN data repair
### <a name="L25">SVD with gaps
## <a name="L3">Results
## <a name="L4">Conclusion
## <a name="L5">References

1. <a name="R1">Borg, I.; Groenen, P. (2005). Modern Multidimensional Scaling: theory and applications (2nd ed.). New York: Springer-Verlag. pp. 207–212. ISBN 0-387-94845-7. [DOI: 10.1007/978-1-4757-2711-1](https://doi.org/10.1007/978-1-4757-2711-1)

1. <a name="R2">Pearson, K., 1901. LIII. On lines and planes of closest fit to systems of points in space. The London, Edinburgh, and Dublin Philosophical Magazine and Journal of Science, 2(11), pp.559-572.. [DOI: 10.1080/14786440109462720](https://doi.org/10.1080/14786440109462720)

1. <a name="R3">Smola, A.J., Williamson, R.C., Mika, S. and Schölkopf, B., 1999, March. Regularized principal manifolds. In European Conference on Computational Learning Theory (pp. 214-229). Springer, Berlin, Heidelberg. [DOI: 10.1007/3-540-49097-3_17](https://doi.org/10.1007/3-540-49097-3_17)

1. <a name="R4">Gorban, A. & Zinovyev, A. Elastic principal graphs and manifolds and their practical applications. Computing (Vienna/New York) 75, 359–379 (2005). [DOI: 10.1007/s00607-005-0122-6](https://doi.org/10.1007/s00607-005-0122-6)

1. <a name="R5">Gorban, A. N. & Zinovyev, A. Principal manifolds and graphs in practice: from molecular biology to dynamical systems. Int. J. Neural Syst. 20, 219–232 (2010). [DOI: 10.1142/s0129065710002383](https://doi.org/10.1142/s0129065710002383)

1. <a name="R6">McInnes, L. et al., 2018. UMAP: Uniform Manifold Approximation and Projection. Journal of Open Source Software, 3(29), p.861. [DOI: 10.21105/joss.00861 ](https://doi.org/10.21105/joss.00861)

1. <a name="R7">Gorban, A., Kégl, B., Wunch, D. & Zinovyev, A. Principal Manifolds for Data Visualisation and Dimension Reduction. Lect. notes Comput. Sci. Eng. 340 (2008). [DOI: 10.1007/978-3-540-73750-6](https://doi.org/10.1007/978-3-540-73750-6)

1. <a name="R8">Carlsson, G. & de Silva, V. Topological approximation by small simplicial complexes. Preprint 1–36 (2003).

1. <a name="R9">Gorban, A. N. & Zinovyev, A. Y. in Handbook of Research on Machine Learning Applications and Trends: Algorithms, Methods and Techniques (2008). [DOI: 10.4018/978-1-60566-766-9](https://doi.org/10.4018/978-1-60566-766-9)

1. <a name="R10">Albergante, L., Mirkes, E.M., Chen, H., Martin, A., Faure, L., Barillot, E., Pinello, L., Gorban, A.N. and Zinovyev, A., 2018. arXiv preprint arXiv:1804.07580.

1. <a name="R11">Enders, C.K. (2010). Applied missing data analysis. New York: Guilford Press.

1. <a name="R12">Tipping, M. E. and Bishop, C. M., Probabilistic Principal Component Analysis. Journal of the Royal Statistical Society: Series B (Statistical Methodology), 1999. [DOI: 10.1111/1467-9868.00196](https://doi.org/10.1111/1467-9868.00196)

1. <a name="R13">K.L. Clarkson Nearest-neighbor searching and metric space dimensions T. Darrell T, et al. (Eds.), Nearest-Neighbor Methods in Learning and Vision, The MIT Press (2005), pp. 15-59. [DOI: 10.7551/mitpress/4908.003.0005 ](https://doi.org/10.7551/mitpress/4908.003.0005 )

1. <a name="R14">Deza, E.; Deza, M. (2006), Dictionary of Distances, Elsevier, ISBN 0-444-52087-2. [DOI: 10.1016/B978-044452087-6/50020-2](https://doi.org/10.1016/B978-044452087-6/50020-2)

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

Please cite this as

Mirkes, EM, Zinovyev A, Gorban, AN “Data imputation”, available online on https://github.com/Mirkes/DataImputation, accessed Date_of_Access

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

Let us consider two incomplete points _d<sub>1</sub>_ and _d<sub>2</sub>_ with set of missed attributes _G<sub>1</sub>_ for the first point and _G<sub>2</sub>_ for the second one. We will use infimum of distances between points of different sets as distance between sets. In this case we can write

<img height=105 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form006.png"/>

It can be seen that the closest points in intervals _I<sub>d<sub>1</sub></sub>_ and _I<sub>d<sub>2</sub></sub>_ are points _x<sub>1</sub>_ and _x<sub>2</sub>_ defined as:

<img height=238 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form007.png"/>

where

<img height=43 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form008.png"/>

is the mean point of intervals _I<sub>1i</sub>_ and _I<sub>2i</sub>_ intersection. For infinite intervals we select _middle(I<sub>1i</sub>&cap;I<sub>2i</sub>)=0_.

### <a name="L24">kNN data repair
The main idea of this method is to use mean (weighted mean) value of required attribute of k nearest neighbours of target point. For this method we have to calculate distance between two incomplete points. Currently implemented version required memory for complete distance matrix.

### <a name="L25">SVD with gaps

The problem of SVD with missing data was considered in many works (see, for example, [[15](#R15), [16](#R16), [17](#R17)]). The main difference of our approach is consideration of restricted problem.

We have data matrix _D_ with elements _d<sub>ij</sub>_ where _i=1,&hellip;,n_ is number of object and _j=1,&hellip;,m_ is number of attribute. Attributes can have missed values. Let us denote missed values as ‘@’. For each attribute of each data point we define interval of acceptable values _I<sub>ij</sub>=_[_L<sub>ij</sub>,U<sub>ij</sub>_].

We want to use found principal components to restore data:

<img height=63 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form009.png"/>

where _k_ is number of principal component, _b<sup>s</sup>, y<sup>s</sup>_ are vectors of _s_ principal component (PC) and _x<sub>i</sub><sup>s</sup>_ is length of projection of _i_ data point to _s_ principal component. We need to find such components that for known values the difference between known value and reconstruction is as small as possible and for unknown values a reconstruction has to belong the interval of accepted values. This means that we want to find _k_ principal components _b<sup>s</sup>, y<sup>s</sup>_ such that minimise function

<img height=79 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form010.png"/>

This problem can be solved by greedy algorithm. Let us define _d<sub>ij</sub><sup>0</sup>=d<sub>ij</sub>_. Then we find one PC _b<sup>1</sup>, y<sup>1</sup>_ for data _d<sub>ij</sub><sup>0</sup>_, subtract reconstruction from this data _d<sub>ij</sub><sup>1</sup>=_d<sub>ij</sub><sup>0</sup>-b<sub>j</sub><sup>1</sup>-x<sub>i</sub><sup>1</sup> y<sub>j</sub><sup>1</sup>_ and will search the second principal component as the first principal component for data matrix _D<sup>1</sup>_.

As a result we can consider problem of one principal component search only. For this we have to find vectors _x, b, y_ which minimise

<img height=78 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form011.png"/>

Let us denote number of known values in _j_ attribute of data matrix as _m<sub>j</sub>_. We now will minimise function (11). Let us initialise vector _b_ by following values:

<img height=57 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form012.png"/>

To initialise vector _y_ we randomly generate all coordinates of this vector and then normalise vector to unit length.
Now we can use vectors _b_ and _y_ to calculate vector _x_. Then use fixed vectors _x_ and _y_ to calculate _b_, and then use vectors _b_ and _x_ to calculate _y_.

Let us consider all three steps of algorithm.

Search of _x_ for fixed _b_ and _y_. First of all, function (11) has minimum in the point of zero derivative or in the border of intervals _I<sub>ij</sub>_. Let us find the derivative with respect to _x<sub>p</sub>_:

<img height=111 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form0121.png"/>

After some algebra we have

<img height=65 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form013.png"/>

where _G=_{_j:d<sub>pj</sub>=@_}.
Now we can find projection point as _d'<sub>ij<sub>=b<sub>j</sub>+x<sub>i</sub>y<sub>j</sub>_. If for all missed values of data point we have _d'<sub>ij</sub>&isin;I<sub>ij</sub>_ then found vector _x_ is solution of problem (11) with fixed _b_ and _y_. Otherwise we have to provide hold of restriction. We can reformulate problem (11) with fixed _b_ and _y_ for one point _d_ as finding of projection _d'_ of point _d-b_ with unknown coordinates _d<sub>i</sub>, i&isin;G_ onto unit vector _y_ with restriction that _d'<sub>i</sub>&isin;I<sub>i</sub>,&forall;i&isin;G_. It means that we have to minimise distance between points _d_ and _d'_:

<img height=51 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form014.png"/>

Solution of this problem for fixed _x_ is 

<img height=86 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form015.png"/>

Now we can solve problem (14) with following algorithm:

1. Solve unconstrained problem (14) by formula (13).
1. Correct projection by formula (15).
1. Solve problem (14) for point 

<img height=45 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form016.png"/>

by formula

<img height=23 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form017.png"/>

1. Repeat steps 2 and 3 until convergence.

Really we firstly search projection by usage of known coordinates only. Then we project found point into multidimensional interval _I<sub>d</sub>_. Then we change the length of projection _x_ to minimise target function and repeat this process. Unfortunately, it is possible to have final projection which is not satisfied restrictions. In this case we have contradiction in restrictions for specified vectors _b_ and _y_.
The next step is search of vector _b_ for known _x_ and _y_. For this purpose we calculate derivative

<img height=109 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form0171.png"/>

After some algebra we have

<img height=108 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form018.png"/>

It is evident that during this step function (11) can decrease only.
The last step is to find vector _y_ for known _x_ and _b_.

<img height=110 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form0181.png"/>

After some algebra we have

<img height=103 src="https://github.com/Mirkes/DataImputation/blob/master/WikiFigures/form019.png"/>

And the last operation is normalisation of vector _y_ to unit length.
It is very important to stress that the last step of algorithm must be calculation of vector _x_ because this step provides hold of conditions.

## <a name="L3">Results

Results contins big tables and presenting of results in this wiki is not reasonable. Please look to the corresponding section of [document](https://github.com/Mirkes/DataImputation/blob/master/doc/Data%20imputation%20for%20visualisation.docx)

## <a name="L4">Conclusion

As we can see from Table 1 kNN is the fastest method and for very high dimensions it looks like only usable method. Probabilistic PCA is very slow method and usage of this method for big datasets is impossible. Moreover for database with large number of missed values PPCA sometimes impute inappropriate values (see Table 6).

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

1. <a name="R15">Gorban, A.N. and Rossiev, D.A., 1996. Neural networks on personal computer. Novosibirsk: Science (RAN), 276.

1. <a name="R16">Brand M. (2002) Incremental Singular Value Decomposition of Uncertain Data with Missing Values. In: Heyden A., Sparr G., Nielsen M., Johansen P. (eds) Computer Vision — ECCV 2002. ECCV 2002. Lecture Notes in Computer Science, vol 2350. Springer, Berlin, Heidelberg [DOI: 10.1007/3-540-47969-4_47](https://doi.org/10.1007/3-540-47969-4_47)

1. <a name="R17">Kurucz, M., Benczúr, A.A. and Csalogány, K., 2007, August. Methods for large scale SVD with missing values. In Proceedings of KDD cup and workshop (Vol. 12, pp. 31-38).

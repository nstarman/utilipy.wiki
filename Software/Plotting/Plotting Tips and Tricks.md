# Plotting tips and tricks

<!-- MarkdownTOC -->

- [Plotting tips and tricks](#plotting-tips-and-tricks)
- [Starkplot](#starkplot)
- [Matplotlib](#matplotlib)
  - [Colorbars](#colorbars)
    - [Set Matplotlib colorbar size to match graph](#set-matplotlib-colorbar-size-to-match-graph)
  - [Point Outline (Hulls)](#point-outline-hulls)
    - [Convex Hull](#convex-hull)
    - [Concave Hull (alpha shapes)](#concave-hull-alpha-shapes)
- [Plotly](#plotly)

<!-- /MarkdownTOC -->

<br><br>

- - -
- - -

<br><br>

<a id="starkplot"></a>
# Starkplot
See the [starkplot documentation](https://github.com/nstarman/starkplot).


<br><br>

- - -
- - -

<br><br>

<a id="matplotlib"></a>
# Matplotlib

<a id="colorbars"></a>
## Colorbars

<a id="set-matplotlib-colorbar-size-to-match-graph"></a>
### Set Matplotlib colorbar size to match graph
Answer from [stack overflow](https://stackoverflow.com/a/18195921).

> You can do this easily with a matplotlib AxisDivider.
> 
> The example from the linked page also works without using subplots:
> 
> ```{python}
> import matplotlib.pyplot as plt
> from mpl_toolkits.axes_grid1 import make_axes_locatable
> import numpy as np
> 
> plt.figure()
> ax = plt.gca()
> im = ax.imshow(np.arange(100).reshape((10,10)))
> 
> # create an axes on the right side of ax. The width of cax will be 5%
> # of ax and the padding between cax and ax will be fixed at 0.05 inch.
> divider = make_axes_locatable(ax)
> cax = divider.append_axes("right", size="5%", pad=0.05)
> 
> plt.colorbar(im, cax=cax)
> ```

<br>

<a id="point-outline-hulls"></a>
## Point Outline (Hulls)

<a id="convex-hull"></a>
### Convex Hull
If you have a collection of points and want to find a closed curve containing all the points, a simple solution is called a *Convex Hull*. [Wikipedia]((https://en.wikipedia.org/wiki/Convex_hull)) has lots to say on this and [scipy]((https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.ConvexHull.html)) has a code to solve this problem!

As example from [scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.ConvexHull.html),

>```python
>
>from scipy.spatial import ConvexHull, convex_hull_plot_2d
>points = np.random.rand(30, 2)   # 30 random points in 2-D
>hull = ConvexHull(points)
>
># # plot
># import matplotlib.pyplot as plt
># plt.plot(points[:,0], points[:,1], 'o')
># for simplex in hull.simplices:
>#     plt.plot(points[simplex, 0], points[simplex, 1], 'k-')
>```
>
>![](resources/plotting_tips_and_tricks/hulls/scipy-spatial-ConvexHull-1_00_00.png 'https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.ConvexHull.html')

If the data is "convex" then this works well.
If the data has any "concavities", then a convex hull will skip over them. For instance, the upper right corner of the above plot doesn't really capture the shape. For this we move onto Concave Hulls...

<a id="concave-hull-alpha-shapes"></a>
### Concave Hull (alpha shapes)
Unfortunately, there is no unique solution to the concave hull problem. 

Some solution codes:

- alphashape library ([link](https://pypi.org/project/alphashape/))
- towardsdatascience article ([link](resources/plotting_tips_and_tricks/hulls/The%20Concave%20Hull%20-%20Towards%20Data%20Science.webarchive))
    + original [link](https://towardsdatascience.com/the-concave-hull-c649795c0f0f)
    + [link](https://github.com/joaofig/uk-accidents/blob/master/geomath/hulls.py) to code
- random [notebook](https://github.com/dwyerk/boundaries/blob/master/concave_hulls.ipynb)

[Example](https://stackoverflow.com/a/57378168):
>```python
>
>import alphashape
>import matplotlib.pyplot as plt
>from descartes import PolygonPatch
>
>points = [(17, 158),(15, 135),(38, 183),(43, 19),(93, 88),(96, 140),(149, 163),(128, 248),(216, 265),(248, 210),(223, 167),(256, 151),(331, 214),(340, 187),(316, 53),(298, 35),(182, 0),(121, 42)]
>
>alpha = 0.95 * alphashape.optimizealpha(points)
>hull = alphashape.alphashape(points, alpha)
>hull_pts = hull.exterior.coords.xy
>
>fig, ax = plt.subplots()
>ax.scatter(hull_pts[0], hull_pts[1], color='red')
>ax.add_patch(PolygonPatch(hull, fill=False, color='green'))
>
>```
>
>![](resources/plotting_tips_and_tricks/hulls/sjuYo.png)



<br><br>

- - -

- - -

<br><br>

<a id="plotly"></a>
# Plotly
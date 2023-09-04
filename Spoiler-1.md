`translation_initialization.ipynb`

## Observation

The result is much worse than before - the moving image did not move at all.

## Explanation

Remember that the algorithm works using gradient descent: it finds a way to change our current transform to make it better. In
the case of a very large translation our object of interest (the brain) does not overlap at all. When there is no overlap,
moving the object a small amount does not improve the value of the metric - if there is no overlap now, and there is still no
overlap after a small change then the metric will not change, and the algorithm will not know what to do.

In technical terms - this means the gradient is zero (see below for more details and evidence that the gradient is zero).


### even more detail (optional)

Look at the output that elastix produced. The second column from the left shows the value of the metric, and the fifth colume
from the left (second from the right) shows the gradient.

Notice that the value of the gradient is always zero. This indicates that there is no way to locally change the transformation
to improve it. This is why the transformation does not change 

### Challenge (optional)

Besides using a good initialization of the transformation, what
might be another way to improve the result in this challenging case.
Hint: is there a way to "force" there to be an overlap of image content?


`translation_initialization.ipynb`

Explaining the translation transformation that elastix produced.

## My prediction for the translation

The moving image is translated down relative to the fixed image.
and "down" is in the +y direction. I found corresponding points
in the two images:

* (683,218) in the fixed imagej
* (683,1018) in the moving

So I predict the translation is `(0, 800)`.


## Elastix

The registration algorithm gave a result that is approximately `(0, -800)`. That is the inverse of the translation I expected.

Elastix must be producing the "inverse" transformation then, because it generally needs to apply the transformation to images,
and the inverse transform is what we need to do that.

So it seems I was right about what the transformation is, but I did not know whether elastix would produce the forward or inverse
transformation. Now I know.


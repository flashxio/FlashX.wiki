The current graph algorithms provided by FlashGraphR:

FIXME

Some examples of using FlashGraphR

To compute eigen values and vectors, we can run

<pre>
multiply  &lt;- function(x, extra) {
    fg.multiply(fg, x)
}
res  &lt;- arpack(multiply, sym=TRUE, options=list(n=fg.vcount(fg), nev=3, ncv=8))
</pre>
This page compiles some of the small tips and tricks that aren't worth of their own page.

# Reading in an IDL save file

See [here](http://docs.scipy.org/doc/scipy/reference/generated/scipy.io.readsav.html#scipy.io.readsav) for the documentation of this function.

```python
import scipy.io
idl_dict = scipy.io.readsav("file.sav")
```
* Default output, with 50 samples per pixel:

![](https://github.com/garfieldnate/smallpaint_rust_port/blob/master/examples/painterly/default.png?raw=true)

* Default parameters with 500 samples per pixel:

![](https://github.com/garfieldnate/smallpaint_rust_port/blob/master/examples/painterly/500.png?raw=true)

* Edited code to use *non*-correlated Halton sequences (base 2 and base 3):

![](https://github.com/garfieldnate/smallpaint_rust_port/blob/master/examples/painterly/500_hal2-3.png?raw=true)

* Interesting-looking bug caused by re-using the initial values of the Halton sequence repeatedly:

![](https://github.com/garfieldnate/smallpaint_rust_port/blob/master/examples/painterly/bug_reused_halton.png?raw=true)
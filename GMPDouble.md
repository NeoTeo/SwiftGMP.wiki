***Currently GMPDouble is only available in the swift3 branch!***

GMPDouble is a wrapper for [GNU MP's floating-point functions](https://gmplib.org/manual/Floating_002dpoint-Functions.html#Floating_002dpoint-Functions). This wiki page will list all the implemented functions in this wrapper.

## Initialization and Assigning Functions
Function: `public `**`init`**`()`  
Initialize to 0. The precision of x is undefined unless a default precision has already been established by a call to mpf_set_default_prec.
GNU MP functions called: `__gmpf_init`

Function: `public convenience `**`init`**`(_ x : Double)`  
Initialize to x. The precision of x is undefined unless a default precision has already been established by a call to mpf_set_default_prec.
GNU MP functions called: `__gmpf_set_d`

Function: `public convenience `**`init`**`(_ str : String)`  
Initialize to str. The precision of x is undefined unless a default precision has already been established by a call to mpf_set_default_prec.
GNU MP functions called: `__gmpf_set_str`

Function: **`deinit`**  
Free the space occupied by the initialized floating point reference.  
GNU MP functions called: `__gmpf_clear`

Functions currently unwrapped: `mpf_set_default_prec`, `mpf_get_default_prec`, `mpf_init2`, `mpf_inits`, `mpf_clears`, `mpf_get_prec`, `mpf_set_prec`, `mpf_set_prec_raw`, `mpf_set`, `mpf_set_ui`, `mpf_set_si`, `mpf_set_z`, `mpf_set_q`, `mpf_swap`

## Converting
Function: `public static func `**`string`**`(_ number: GMPDouble) -> String`  
Function: `public var `**`description`**` : String`  
Converts GMPDouble to a string of digits in base 10. The most accurate maximum number of digits are generated. The helper function `inBase(...)` is called with a defined base of 10.  
GNU MP functions called: `__gmpf_get_str`

Functions currently unwrapped: `mpf_get_d`, `mpf_get_d_2exp`, `mpf_get_si`, `mpf_get_ui`
## Arithmetic

## Comparison

## Input and Output Functions

No plans to implement `mpf_out_str` or `mpf_inp_str`

## Miscellaneous
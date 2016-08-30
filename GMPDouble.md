***Currently GMPDouble is only available in the swift3 branch!***

GMPDouble is a wrapper for [GNU MP's floating-point functions](https://gmplib.org/manual/Floating_002dpoint-Functions.html#Floating_002dpoint-Functions). This wiki page will list all the implemented functions in this wrapper.

GMPDouble conforms to the following protocols: `Equatable`, `Comparable`, `CustomStringConvertible`, `LosslessStringConvertible`

## Table of Contents
* [Initialization and Assigning Functions](#initialization-and-assigning-functions)
* [Converting](#converting)
* [Arithmetic](#arithmetic)
* [Comparison](#comparison)
* [Input and Output Functions](#input-and-output-functions)
* [Miscellaneous](#miscellaneous)

## Initialization and Assigning Functions
When defining a GMPDouble with a String keep the following in mind: The string is of the form ‘M@N’ or, if the base is 10 or less, alternatively ‘MeN’. ‘M’ is the mantissa and ‘N’ is the exponent. The mantissa is always in the specified base. The exponent is either in the specified base or, if base is negative, in decimal. The decimal point expected is taken from the current locale, on systems providing localeconv.  
The argument base may be in the ranges 2 to 62, or -62 to -2. Negative values are used to specify that the exponent is in decimal.  
For bases up to 36, case is ignored; upper-case and lower-case letters have the same value; for bases 37 to 62, upper-case letter represent the usual 10..35 while lower-case letter represent 36..61.  
Unlike the corresponding mpz function, the base will not be determined from the leading characters of the string if base is 0. This is so that numbers like ‘0.23’ are not interpreted as octal.  White space is allowed in the string, and is simply ignored. [This is not really true; white-space is ignored in the beginning of the string and within the mantissa, but not in other places, such as after a minus sign or in the exponent. We are considering changing the definition of this function, making it fail when there is any white-space in the input, since that makes a lot of sense. Please tell us your opinion about this change. Do you really want it to accept "3 14" as meaning 314 as it does now?]  
This function returns 0 if the entire string is a valid number in base base. Otherwise it returns -1. 

***

Function: `public `**`init`**`()`  
Initialize to 0. The precision of x is undefined unless a default precision has already been established by a call to mpf_set_default_prec.
GNU MP functions called: `__gmpf_init`

Function: `public `**`init`**`(precision : Int)`  
Initialize to 0 with a defined precision.  
GNU MP functions called: `__gmpf_init2`

Function: `public convenience `**`init`**`(_ x : Double, precision : Int)`  
Initialize to x with a define precision.  
GMP MP functions called: `__gmpf_init2`, `__gmpf_set_d`

Function: `public `**`init`**`(_ x : Double)`  
Initialize to x. The precision of x is undefined unless a default precision has already been established by a call to mpf_set_default_prec.
GNU MP functions called: `__gmpf_set_d`

Function: `public convenience `**`init`**`(_ str : String, base : Int, precision : Int)`    
Initialize to str with a defined base and precision.  
GMP MP functions called: `__gmpf_init2`, `__gmpf_set_str`

Function: `public convenience `**`init`**`(_ str : String, precision : Int)`  
Initialize to str with a base of 10 and a defined precision.   
GMP MP functions called: `__gmpf_init2`, `__gmpf_set_str`

Function: `public `**`init`**`(_ str : String, base : Int)`  
Initialize to str with default precision and a defined base.  
GMP MP functions called: `__gmpf_init_set_str`

Function: `public convenience required `**`init`**`(_ str : String)`   
Initialize to str with a base of 10 and default precision.  
GNU MP functions called: `__gmpf_init_set_str`

Function: **`deinit`**   
Free the space occupied by the initialized floating point reference.   
GNU MP functions called: `__gmpf_clear`

Properties  
`public static var `**`defaultPrecision`**` : Int`  
`public var `**`precision`**` : Int`

Functions currently unwrapped: `mpf_inits`, `mpf_clears`, `mpf_set_prec_raw`, `mpf_set`, `mpf_set_ui`, `mpf_set_si`, `mpf_set_z`, `mpf_set_q`, `mpf_swap`

## Converting
`public static func `**`strBase`**`(_ number: GMPDouble, _ base: Int) -> (str : String, exp : Int)`  
Generally used as a helper function, returns a raw string for a given base. The most accurate maximum number of digits are generated. If the generated string is a fraction, with an implicit radix (exp) point immediately to the left of the first digit.  
GMP MP functions called: `__gmpf_get_str`  

Function: `public static func `**`string`**`(_ number: GMPDouble) -> String`  
Property: `public var `**`description`**` : String`  
Converts GMPDouble to a string of digits in base 10. The most accurate maximum number of digits are generated.  
GNU MP functions called: `__gmpf_get_str`

Functions currently unwrapped: `mpf_get_d`, `mpf_get_d_2exp`, `mpf_get_si`, `mpf_get_ui`
## Arithmetic
The following arithmetic operators are supported for both `GMPDouble` in combination with `Double` as well:  
`+`, `-`, `*`, `/`    
These operators call static functions of `GMPDouble` and converts the `Double`s to `GMPDouble`s

`public static func `**`add`**`(_ a : GMPDouble, _ b : GMPDouble) -> GMPDouble`  
`public static func `**`sub`**`(_ a: GMPDouble, _ b: GMPDouble) -> GMPDouble`  
`public static func `**`mul`**`(_ x: GMPDouble, _ y: GMPDouble) -> GMPDouble`  
`public static func `**`div`**`(_ x: GMPDouble, _ y: GMPDouble) -> GMPDouble`  
`public static func `**`abs`**`(_ x: GMPDouble) -> GMPDouble`  
`public static func `**`sqrt`**`(_ x: GMPDouble) -> GMPDouble`  
`public static func `**`pow`**`(_ x: GMPDouble, _ pow : Int) -> GMPDouble`  
`public static func `**`neg`**`(_ x: GMPDouble) -> GMPDouble`  

Functions currently unwrapped: `mpf_add_ui` `mpf_ui_sub` `mpf_sub_ui` `mpf_ui_div` `mpf_div_ui` `mpf_sqrt_ui` `mpf_mul_2exp` `mpf_div_2exp`

## Comparison
The following comparison operators are supported for both `GMPDouble` in combination with `Double` as well:  
`<`, `>`, `<=`, `>=`, `==`, `!=`     
These operators call static functions of `GMPDouble` and converts the `Double`s to `GMPDouble`s

`public static func `**`cmp`**`(_ number: GMPDouble, _ y: GMPDouble) -> Int`  
Return a positive value if number > y, zero if number = y, and a negative value if number < y.

Functions currently unwrapped: `mpf_cmp_z` `mpf_cmp_d` `mpf_cmp_ui` `mpf_cmp_si` `mpf_eq` `mpf_reldiff` `mpf_sgn`

## Input and Output Functions

No plans to implement `mpf_out_str` or `mpf_inp_str`

## Miscellaneous

`public static func `**`floor`**`(_ x: GMPDouble)`   
`public static func `**`ceil`**`(_ x: GMPDouble) -> GMPDouble`   
`public static func `**`trun`**`(_ x : GMPDouble) -> GMPDouble`  
ceil rounds to the next higher integer, floor to the next lower, and trunc to the integer towards zero.

Function: `public func `**`isInteger`**`() -> Int32`  
Return non-zero if op is an integer.  
GMP MP functions called: `__gmpf_integer_p`

Functions currently unwrapped: `mpf_fits_ulong_p` `mpf_fits_slong_p` `mpf_fits_uint_p` `mpf_fits_sint_p` `mpf_fits_ushort_p` `mpf_fits_sshort_p`
Two flags and several variables comprising one saved value have been added to Softfloat 3a to support IBM Binary Floating Point.  The flags and variables were added to softfloat.c and declared in include/softfloat.h.

* Support for the return of scaled results:

    uint_fast64_t softfloat_rawSig64;       /* Rounded significand bits 0-63                        */
    uint_fast64_t softfloat_rawSig0;        /* Rounded significand bits 64-128                      */
    int_fast16_t  softfloat_rawExp;         /* signed unbiased exponent                             */
    bool          softfloat_rawSign;        /* sign of result                                       */
    bool          softfloat_rawInexact;     /* Is raw result inexact                                */
    bool          softfloat_rawIncre;       /* Has rounded result been incremented                  */
    bool          softfloat_rawTiny;        /* Was rounded result a subnormal                       */

The value stored in softfloat_rawSig64 and softfloat_rawSig0 are stored in the precision-independent form used by Softfloat 3a for 32- and 64-bit significands.  The binary point is located two bits to the right of the left-most bit position.  The units position is explicitly included. Pictorially:  

                     -----------------------------------------------
    bit              | 0 1 V 2 3 4 5 6 7 8 9 10 11 12 13 14... 127 |
    Place value      | 2 1 | fractional portion of significand     |
                     -----------------------------------------------

Note that Softfloat 3a _does not_ use this format for 128-bit values internally.  

The unbiased exponent is one less than a true unbiased exponent.  A value of 1.0 would be stored as:

   Exponent -1, rawSig64: 4000000000000000 0000000000000000

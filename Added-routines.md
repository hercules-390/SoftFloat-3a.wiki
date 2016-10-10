## List of routines added to Softfloat 3a

All three added routines return the scaled floating point result from the most recent operation.  A scaled result can be returned from any operation that creates a result value, such as the arithmetic and rounding operations.  Comparison operations do not generate a floating point result; return of a scaled floating point result is not possible. 

`     float32_t  f32_scaledResult(int_fast16_t)`
     `float64_t  f64_scaledResult(int_fast16_t)`
     `float128_t f128_scaledResult(int_fast16_t)`

The argument is the scale factor to be applied to the result in addition to the normal bias for the target precision.  There is no range testing of the scale factor.  While any scaling factor may be used, unpredictable results occur with use of other than those scale factors appropriate for the target precision and operation being performed.  

If, after application of the target precision's bias and the scaling factor, the resulting exponent is to large or small for the target precision, a Signaling NaN with payload 0xDEAD is returned instead of the scaled result.  

Refer to the _IBM z/Architecture Principles of Operation_, SA22-7832-10, Chapter 19, Binary Floating Point Instructions, for details on scaled results and appropriate scale factors for different instructions and target precisions.   
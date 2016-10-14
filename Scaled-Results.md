Scaled results are used to preserve significand precision when underflow or overflow occur as part of storing the precision independent result in the target precision.  Normally, when underflow or overflow occur, the return result is zero (resp. infinity).  

Underflow and overflow occur when the exponent field of the target precision is too small to contain the precision-independent unbounded exponent.  Significand bits exist--potentially for the full width of the target precision--but cannot be stored in the target precision because the exponent cannot be represented in the target precision. 

Scaled results are returned when the corresponding IEEE exception is trappable based on the exception masks in the Floating Point Control Register.  Non-trappable underflow returns zero, and non-trappable overflow returns infinity.  A scaled result is also returned when a subnormal result is created and underflow is trappable.  When a subnormal result is created and underflow is not trappable, the subnormal is returned and underflow is not returned in the Floating Point Control Register.  

Scaled results add or subtract a fixed pre-determined value from the exponent when underflow (resp. overflow) occurs such that the resulting exponent can be stored in the target precision, thus enabling storage of the significand bits in the target precision.  Scale factors exist for each target precision to ensure any underflow or overflow result can be stored in the target precision.  Because Load Rounded returns scaled results in the source precision rather than the target precision, a different set of scale factors are used.  

The concept underlying scaled results is in the accumulation of series.  If the number of underflows matches the number of overflows, the precision and magnitude of the result has been preserved.  If at the end of the series, there is a difference, the application program can report series underflow or overflow as appropriate. 

Note that while there is a rationale to the selection of the scale factors, it is only important that the values are known, complement for underflow and overflow, and prevent underflow or overflow when creating a scaled results.  The scale factors are defined in IEEE-754 1985 and are the factors implemented in IBM Binary Floating Point.

The following scale factors are used for all instructions other than Load Rounded.  Note that the scale factors adjust the exponent such that it is always within the range that can be represented in the target precision.  For example, multiplying a short +Nmin by a short +Nmin creates a result exponent that is two times the minimum that can be represented in short BFP.  The scale factor creates an exponent that is two times minimum plus 1.5 times the maximum, leaving an exponent that is halfway between that for 1.0 and Nmax.  

* Short BFP: +192 (underflow), -192 (overflow)
* Long BFP: +1536 (underflow), -1536 (overflow)
* Extended BFP: +24576 (underflow), -24576 (overflow)

The following scale factors are used for Load Rounded.  Because Load Rounded scaled results are returned in the source  format, scale factors are appropriate to the source format, not the target.  Note that Load Rounded never returns a short BFP result when scaling is required, _i.e., when underflow or overflow are trappable. 

* Long BFP: +512 (underflow), -512 (overflow)
* Extended BFP: +8192 (underflow), -8192 (overflow)

The fxx_scaledResults() routines return a Signaling NaN as evidence of a hardware failure; the routines should never be used with a scale factor inappropriate to the scaled result requested.  
The following additions to Softfloat 3a were required to enable Binary Floating Point support consistent with the z/Architecture Principles of Operation, Eleventh Edition (March, 2015), SA22-7832-10 (PoO), and to support operation in a multi-threaded (Hercules multiple processor support).  

SA22-7832-10 provides exact specifications for matters that are left as implementation-dependent in the 2008 standard.  It includes some functionality defined in the 1985 standard but not explicitly specified in the 2008 standard.  That 1985 standard functionality is consistent with permitted implementation specific functionality described in the 2008 standard.  

* Addition of the ability to retrieve a scaled version of the result from the immediately previous operation.  This ability is limited to those operations that must round a result to fit that result into the target format.  A scale factor is specified by the caller to support normal scaling and the scaling required for Load Rounded.  The IEEE-754 1985 standard included scaled results, while the 2008 standard does not.  Figure 19-8 on page 19-9 of SA22-7832-10 describes when scaled results should be returned and which scale factors should be used.  Learn more about [scaled results](https://github.com/hercules-390/SoftFloat-3a/wiki/Scaled-Results).

* Addition of a rounding mode to support IBM Round for Shorter Precision (RFS).  RFS corresponds to "sticky bit" rounding where the low-order bit of the significand is set to 1 if any 1-bits were shifted out when storing the precision-independent value in the target format.  Round for Shorter Precision is described on page 9-14 of SA22-7832-10.

* Changed fused multiply behavior such that if an infinity is multiplied by zero, the default NaN is returned, even if the third operand, the addend, is a Signaling NaN.  Softfloat originally returned the Signalling NaN.  This behavior is required by Figure 19-24 (Part 1 of 2) on page 19-39 of SA22-7832-10.  Note that, in the Figure, infinity multiplied by zero returns T(dNaN), a result stored in the target, not a P(dNaN), a NaN passed to Figure 19-24 (Part 2 of 2).  

* Addition of an exception flag that indicates the rounded result was incremented, to support the IBM Data Exception Codes (DXCs) that include "incremented" in their status.  Figure 19-10 on page 19-11 of SA22-7832-10 describes the DXC's that may be raised when performing Binary Floating Point arithmetic.  

* Addition of an exception flag that indicates a subnormal result was created.  This allows emulation code to raise underflow when underflow is trappable and a subnormal result is created.  Note that subnormals often round to zero when stored into the target format; examination of the result value is not sufficient to determine if a subnormal value was created.  Subnormal results created when underflow is trappable result in an underflow exception trap, DXC codes 0x10, 0x18, or 0x1c as appropriate, and return of a scaled result.  See the last three rows of Figure 19-8 on page 19-9 of SA22-7832-10.  

* Changed the default NaN from a negative to positive sign to conform to IBM requirements, as described in SA22-7832-10, page 9-3, left hand column, heading "Default QNaN."

* Changed the default for "detect tininess" to "detect tininess before rounding," consistent with the discussion on page 9-22, Programming Notes, 3(b), and following "Each of the above items is discussed below," (b) second paragraph, right hand column, of SA22-7832-10.

* Changed convert to unsigned integer to return zero instead of the maximum unsigned integer value when a negative input is provided.  This is required by 1-3 and 5-7 of Figure 19-19 on page 19-26 of SA22-7832-10.

* Changed the variables comprising the Softfloat global state (`softfloat_exceptionFlags`, `softfloat_roundingMode`, and the added `softfloat_raw` structure) to use thread-local storage.  Preprocessor code is used to deal with implementation-specific variations in thread-local storage declarations.  Learn more about [thread safety](https://github.com/hercules-390/SoftFloat-3a/wiki/Thread-Safety).

During the course of these modifications, and respecting the fact that I am not an expert on the binary floating point standards included in IEEE-754 2008, there were no instances where Softfloat 3a operated incorrectly or outside of compliance with those standards.  


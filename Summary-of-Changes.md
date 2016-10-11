The following additions to Softfloat 3a were required to enable Binary Floating Point support consistent with the z/Architecture Principles of Operation, Eleventh Edition (March, 2015), SA22-7832-10.

* Addition of the ability to retrieve a scaled version of the result from the immediately previous operation.  This ability is limited to those operations that must round a result to fit that result into the target format.  A scale factor is specified by the caller to support normal scaling and the scaling required for Load Rounded.  The IEEE-754 1985 standard included scaled results, while the 2008 standard does not.  

* Addition of a rounding mode to support IBM Round for Shorter Precision (RFS).  RFS corresponds to "sticky bit" rounding where the low-order bit of the significand is set to 1 if any 1-bits were shifted out when storing the precision-independent value in the target format. 

* Addition of an exception flag that indicates the rounded result was incremented, to support the IBM Data Exception Codes (DXCs) that include "incremented" in their status.

* Addition of an exception flag that indicates a subnormal result was created.  This allows emulation code to raise underflow when underflow is trappable and a subnormal result is created.  Note that subnormals often round to zero when stored into the target format; examination of the result value is not sufficient to determine if a subnormal value was created.  

* Changed the default NaN from a negative to positive sign to conform to IBM requirements, as described on from negative to positive signs per SA22-7832-10, page 9-3, left hand column, heading "Default QNaN."

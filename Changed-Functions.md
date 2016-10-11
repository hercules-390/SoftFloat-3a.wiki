The following Softfloat 3a functions have been changed to support the requirements of Binary Floating Point support in Hercules.  All changes are enclosed by the preprocessor directives #ifdef IBM_IEEE/#else/#endif.  The preprocessor variable IBM_IEEE is defined in softfloat.h.  

    f32_to_ui64.c        Convert float to unsigned 64-bit integer
    f64_to_ui64.c
    f128_to_ui64.c
    f32_roundToInt.c     Round float value to floating point integer
    f64_roundToInt.c
    f128_roundToInt.c
    s_addMagsF32.c       Add magnitudes (significands)
    s_addMagsF64.c
    s_addMagsF128.c
    s_mulAddF32.c        Multiply and Add
    s_mulAddF64.c
    s_roundPackToF32.c   Round and pack to floating point interchange format
    s_roundPackToF64.c
    s_roundPackToF128.c
    s_roundPackToI32.c   Round and pack to signed integer
    s_roundPackToI64.c
    s_roundPackToUI32.c  Round and pack to unsigned integer
    s_roundPackToUI64.c
    softfloat_state.c    Softfloat 3a Global State
    include/softfloat.h  Softfloat 3a declarations

    8086-SSE/specialize.h          Default NaNs
    8086-SSe/s_propagateNaNF32UI   NaN propagation
    8086-SSe/s_propagateNaNF64UI
    8086-SSe/s_propagateNaNF128UI
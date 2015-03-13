#summary Various delay functions from nanoseconds to seconds for a !PicoBlaze running at 100 MHz

= lib_Sleep_100MHz.psm =

This library defines various delay functions from nanoseconds to seconds for a !PicoBlaze running at 100 MHz.

== How to calculate a delay? ==

*TODO*

== public functions ==

|| *Name*        || *Arg0*                        || *Description* ||
|| __Sleep_n_cy  || delay in cycles: 6 to 255     || Delays execution for 6 to 255 cycles. ||
|| __Sleep_1_us  || ---                           || Delays execution for 1 us. ||
|| __Sleep_n_us  || delay in microseconds: 1..255 || Delays execution for 1..255 us. ||
|| __Sleep_1_ms  || ---                           || Delays execution for 1 ms. ||
|| __Sleep_n_ms  || delay in milliseconds: 1..255 || Delays execution for 1..255 ms. ||
|| __Sleep_1_s   || ---                           || Delays execution for 1 sec. ||

Note: __Sleep_n_cy delay from 120 ns (Arg0 = 6) up to 5100 ns (Arg0 = 255).

== private functions ==

|| *Name*        || *Tmp5 & Tmp4 & Tmp3*       || *Description* ||
|| _Sleep_loop3  || delay in iterations (23:0) || Loops until Tmp5 & Tmp4 & Tmp3 = 0x000000 ||
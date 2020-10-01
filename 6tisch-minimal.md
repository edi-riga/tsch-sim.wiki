The 6TiSCH minimal schedule is defined in the [RFC 8180](https://tools.ietf.org/html/rfc8180).

It consists of a single slotframe with size `N`. The slotframe contains a single shared active cell used both for rexeption and transmission, and `N-1` idle cells.


# Configuration parameters

* `TSCH_SCHEDULE_CONF_DEFAULT_LENGTH` - The 6TiSCH minimal slotframe size. Positive integer, default: 7.

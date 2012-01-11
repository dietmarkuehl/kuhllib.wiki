# kuhllib - yet another standard C++ library

This library is created primarily to experiment with techniques to implement the standard C++ library. The primary focus is on two parts of the standard C++ library:

1. An implementation of the "STL" algorithms using an extended/modified interface:
    1. optionally access elements indirectly using [_property maps_](https://github.com/dietmarkuehl/kuhllib/wiki/Property-Maps) and _cursors_
    2. optionally use ranges as parameters and results
    3. delimit all ranges, including output ranges by a begin and an end
    4. support different types of iterators/cursors for the begin and the end for single-pass and multi-pass sequences
    5. implement algorithms optimized for _segmented sequences_
2. An implementation of the I/O streams and locales library
    1. support low-footprint configurations when features are unused
    2. implement the I/O operations in a way caching lots of data to avoid virtual function calls for trivial operations
    3. implement the formatting logic without delegating to `<stdio.h>` functions
    4. expose the stream buffers as a segmented sequence
    5. implement the `<stdio.h>` interface in terms of I/O streams to support user-defined stream buffers as a destination for `FILE*`
3. There are a number of additional goals and principles followed
    1. the code should be operational on a compiler without a standard C++ library, i.e. kuhllib would be _the_ standard C++ library
    2. dependencies between components shall be minimal
    3. header shall only define/declare what they are meant to; anything else needed shall stay hidden
    4. there shall be no cyclic dependencies between components
    5. components should use other components as much as possible

The entire library will use C++2011 throughout. Although most features can be achieved with C++2003 this will not be supported. Especially for the interaction of general property maps with cursors this simplifies the implementation quite drastically.
    
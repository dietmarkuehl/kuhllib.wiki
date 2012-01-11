Property maps a simple objects with a function-like interface which provide access to values associated with a position. The idea is that an object is passed to a property which accesses a sub-object of its argument: the property mapped to. Although this view of a projection is what is driving property maps, they can be more generally any useful transformation.

## A Simple Application: `find()`

The basic idea is rather simple: when an algorithm needs to access a value at given position it doesn't just use the dereference operator on an iterator to access the value. Instead, the iterator is derefenced to obtain a _key_ suitable to be used with a property map. The property map has a function call operator taking the key as argument and returning the corresponding property. For example, a property map could use an `std::pair<int, std::string>` as a key and return the second element of this key, i.e. the `std::string`. If the key is instead a pointer, a property map could dereference the pointer to get hold of the value. Below are a few uses of property maps taken from a simple [example program](https://github.com/dietmarkuehl/kuhllib/blob/master/examples/property_map_find.cpp) of how `find()` and a few property maps could be implemented and used. First, a the well-known application of `find()` without any explicit property map - yes, this should still work:

    std::vector<int> const vi({ 1, 2, 3, 4, 5, 6, 7, 8, 9 });
    auto vit(demo::find(vi.begin(), vi.end(), value)); // well-known
    std::cout << "vit  offset=" << (vit - vi.begin()) << "\n";

Next, using a `std::vector<std::pair<int, int>>` the value is sought first in the `first` component and then in the `second` component:

    std::vector<std::pair<int, int>> pi({
                    std::make_pair(1, 2), std::make_pair(3, 4),
                    std::make_pair(5, 6), std::make_pair(7, 8),
                    std::make_pair(9, 10), std::make_pair(11, 12)
                });
    auto pit1(demo::find(_1, pi.begin(), pi.end(), value));
    auto pit2(demo::find(_2, pi.begin(), pi.end(), value));
    std::cout << "pit1 offset=" << (pit1 - pi.begin()) << "\n";
    std::cout << "pit2 offset=" << (pit2 - pi.begin()) << "\n";

The `_1` and `_2` objects are names of global constants for property maps access the `first` and the `second` element of a `std::pair<F, T>`, respectively. In a real implementation they would also be used as property maps accessing the first and second element of `std::tuple<T...>` in addition to being placeholder applicable to a `std::get<P>(tuple)`.

Another useful example is using a property map dereferencing pointers to search in a range of smart pointers:

    std::vector<std::shared_ptr<int>> si({
                    std::make_shared<int>(1), std::make_shared<int>(2),
                    std::make_shared<int>(3), std::make_shared<int>(4),
                    std::make_shared<int>(5), std::make_shared<int>(6),
                    std::make_shared<int>(7), std::make_shared<int>(8),
                    std::make_shared<int>(9), std::make_shared<int>(10),
                });
    auto sit(demo::find(demo::deref_pm(), si.begin(), si.end(), value));
    std::cout << "sit  offset=" << (sit - si.begin()) << "\n";
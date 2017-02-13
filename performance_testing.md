# New Grid2!(T, V) types performance tests

Here is some data (in image form) collected from performance testing subclasses of Grid2!(T, V) in testing_world_1. There are three categories of arrays tested *Array_grid2!*, *Dict_array_grid2!* and *Dict_grid2!*.
* *Array_grid2!* uses a big 2-tensor -- an array of arrays -- to store values. The dimensions of the internal arrays are changed if new data is injected outside of the arrays boundaries in world space.
* *Dict_array_grid2!* uses a dictionary like *Dict_grid2!*'s to store 2-tensors like *Array_grid2!*. The dimensions of the internal array 'blocks' cannot be changed. These tests use *Dict_array_grid2!* with block size 10 x 10

I performed three tests. All of these tests were performed under a debug compilation.
* *Get test*: measuring the timing of `Grid2!(T, V).get(Vector2!V)`
* *Walk left test*: measuring the timing of `Grid2!(T, V).set(T, Vector2!V)` as a character walks left and extends the world
* *Walk around test*: measuring the timing of `Grid2!(T, V).set(T, Vector2!V)` as a character extends the world in two orthogonal directions and then fills in the rectangle created by those directions (the characters walks in a spiral)

Here are graphs of the results:

The get test:
![](imgs\get_get.png)
Notice that *Array_grid2!* is *much* faster than the others with *Dict_array_grid2!* in close second.

Walk left test:
![](imgs\walk_set.png)
Notice that both *Dict_grid2!* and *Dict_array_grid2!* are very close and that *Array_grid2!* is **much** slower than the others. This is because extending *Array_grid2!*'s internal array bounds is really expensive; though, once the bounds are extended *Array_grid2!* is much faster than the others when getting and setting inside its boundary.

Walk around test:
![](imgs\walk_around_set.png)
The buildup of *Array_grid2!*'s line between t = 0 ms and t ~= 8 000 ms is when initially expanding its internal boundary horizontally. The spike (which extends up to around 800 hnsecs) between t ~= 8 000 ms and t ~= 12 000 ms is when expandings its internal boundary vertically which takes significantly more time since the horizontal bounds are already very large. Also, notice that once its bounds have been extended that *Array_grid2!*'s set function is slightly faster than the other types.

### Conclusion:

* *Dict_array_grid2!* is basically better than, or is as good as, *Dict_grid2!* in every way. This grid type should be used for highly mutable worlds that will expand in one axis-aligned direction often, or which are extremely spread out
* *Array_grid2!* is much better than the other 2 types for immutable worlds that don't expand very often and are generally compact.

Another important detail: There is probably a tremendous amount of speedup that can be done to *Array_grid2!* as the algorithm now is fairly inefficient (I think). It may even be possible to get the time complexity down from O(n) to O(1) using linked lists (although this would fug up any caching benefits - if there are any currently). *Dict_array_grid!* may also be made more efficient; although, its current algorithm is much less complex that *Array_grid2!*'s. *Dict_grid2!* is as simple as it gets: it cannot be made more efficient (its basically just a wrapper for D's associative array).
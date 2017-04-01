There are a few issues I need to investigate with the library. This seems as good a place as any to list them.

1. Some of the documentation in `parallel::distributed` linked erroneously to the parallel versions of functions instead of the serial ones.

2. That awful doxygen compilation bug where the tag file ends up in the wrong directory.

3. ~~There are many references to `gcc 2.95` and `gcc 2.96`. I think the later may be the devil's compiler.~~

4. Does deal.II still support xfig? The documentation mentions it ocassionally.

Other TODOs:

1. There are several TODO labels in the `TriaObject` and `TriaObjects` code. Investigate these.

2. I bet that there are multiple functions in that library which check whether or not a character is a whitespace character or not. We should just roll our own at this point since `std::isspace` is a bit wonky.

3. The test `get_fe_from_name` seems to be duplicated between the `bits` and the `fe` directories.

4. The TimeStepping base class uses `std::vector<std::vector<double>>`; `Table` would be nicer.

5. ~~Run `cppcheck` on the `source` directory and fix the results~~ Update: I have addressed all of cppcheck's comments.

6. `fe_values.cc` contains some workarounds (in the implementation of `Cache`) for gcc 4.1. We can probably get rid of those.

7. As Matthias mentioned ages ago, the LAPACK CMake configuration needs to be cleaned up. It should resemble the Trilinos configuration.

8. The `Table` class needs to be more like an STL container: one cannot currently do

```cpp
Table<2, DoFTools::Coupling> table(10, 10);
for (auto &entry : table)
  {
    entry = DoFTools::Coupling::always;
  }
```

9. It is surprisingly hard to find good explanations of slope limiting for DG: the only one I have found so far that I really found illuminative was 'Discontinuous Galerkin Methods: General Approach and Stability' by Shu. Hence, I think it would be useful to try to write an equivalent of Warburton's Sod shock tube solver as a demo program.

10. The strings given to `DEAL_II_CXX_FLAGS_DEBUG` cannot start with whitespace. Fix this.

11. `MappingCartesian` should really be the default for 1D: it makes stuff faster and fancier mappings don't make sense in 1D anyway.

12. `FEFaceValues` has to recompute *everything*, it seems, on `reinit`. It should implement some mechanism for caching values on each face. For example: in 1D standard basis functions always have the same values on the left boundary point of each cell. However, if we `reinit` with `face_n = 1` (so on the right side of the cell) this information is erased. There should be a way to cache this information.

13. `Subscriptor` and `SmartPointer` instances can throw in their destructors. In C++11 this should be marked by adding `noexcept(false)` to the declaration of the destructor.

14. Some of the `data_out` tests may be duplicated (multiple tests do approximately the same things). Check if we can delete some of them.

15. The documentation for `Manifold` and friends is very poorly formatted: fix `include/grid/manifold_lib.h`.

16. As dealii/dealii#3589 showed, we may have bugs in the library with our `clone` functions. It would be good to double check every `clone` to make sure that it passes all arguments and does not rely on default values.

17. ~~The MueLu wrapper is one of the most expensive files to compile in the entire library. Splitting this into two different instantiations should be relatively easy: one for `double` and a second for `float`.~~ Update: one should compile Trilinos with explicit instantiations.

18. ~~`GridTools::find_cell_around_point` fails on the unit square for points with values `(1e-7, 1e-7)`: I should carefully read this function and make sure that it does not make any absolute tolerance assumptions.~~ Update: I could not reproduce.

19. Convince CMake to *start* by compiling Doxygen if multiple jobs are available: this step in building the library takes the longest and usual starts near the end.

20. Several classes could benefit (a little!) by us moving some of their functions to `.templates.h` files:
    1. `tensor_product_polynomials_bubbles`
    2. `tensor_product_polynomials_const`
    3. `polynomial_space`
    4. `block_info` (the `MemoryConsumption` stuff)
    5. `dof_levels`

21. See if we can fix the forward declarations in `dof_renumbering.h`: we should not need specific `DoFHandler` classes.

22. Move `MappingRelatedData` out of `fe_update_flags`: it should have its own file.

23. See if we can get rid of the `distribute_local_to_global` member functions of `DoFAccessor`. We can compile the library without them and only half a dozen or so tests use them.

24. Double check face_to_cell_index repeated docs: it looks like the documentation is duplicated between `fe.h` and `fe_q_base.h` for this method. Should that be necessary?

    I think that we can just omit the docs for `fe_q_base.h` since FE_Q_Base inherits from FE_Poly which inherits from FiniteElement: since the function is overloaded doxygen should automatically pick the right documentation for the function.

    Also check the same implementation in `fe_system.h`.

25. Comments in `ConstraintMatrix::condense`

    These comments reference functions that have since been deprecated (namely `sparsity.get_column_numbers` and possibly `sparsity.colnums`) but I don't understand the implementation well enough to rewrite the comments in a more accurate way.

    There is a similar issue on line 179 of `constraint_matrix.templates.h` (it also mentions `sparsity.get_column_numbers`)

26. Double check `ConstraintMatrix` docs: "Sometimes it is not desirable, or not possible..." ends in an awkwardly formatted reference to one of Shephard's papers.

27. Typos in `FE_Q_Bubbles`

28. When we require C++11 we should be able to get rid of a lot of instances of `int_2_type`: for example, in `tensor.h`, we use this to avoid partial specialization of template functions in the `subscript` functions.

29. Redo the `Subscriptor` code to use a `std::vector` instead of a `std::map`: this saves a fair amount of memory. Do something like

```cpp
class Subscriptor
{
  [...];
private:
  struct SubscriptionRecord
  {
    const char * type_name;
    unsigned int n_subscriptions;
  };

  std::vector<SubscriptionRecord> reference_records;
};
```

30. After this is done we can enable a small vector optimization for `Vector`: embed a length 4 (or 3?) `Number` array. This should be at least 3 since we use `Vector<double>(structdim)` in a lot of places in the Manifold code.

31. Redo the file `dof_accessor.inst.in`: it is a complete mess and, at the time of writing this, we are missing some 1D instantiations for unclear reasons.

32. `QIterated<0>(QGauss<1>(..>), 2)` does not work: fix this to make generic code easier.

33. `QCollection` stores a `std::vector<std::shared_ptr<Quadrature<dim>>>` instance but only ever adds entries to this vector by copy-constructing as `new Quadrature<dim>(quad)`: hence we can get rid of the `shared_ptr` bit and just use `emplace_back` directly.
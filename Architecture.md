# Architecture

- [Architecture](#architecture)
  - [Filter Primitives](#filter-primitives)
    - [Supported Filter Primitives](#supported-filter-primitives)
      - [Exact Match Filter](#exact-match-filter)
      - [Key-Value Match Filter](#key-value-match-filter)
    - [Challenges](#challenges)

## Filter Primitives

Filtering primitives are [filter operators](./core/src/main/java/com/meylism/sparser/core/operator/FilterOperator.java) 
that are [derived](./core/src/main/java/com/meylism/sparser/core/operator/compiler/RawFilterCompiler.java) 
from the given [predicate](./core/src/main/java/com/meylism/sparser/core/predicate/Predicate.java) 
and Sparser uses them to decide whether to filter data or not.

### Supported Filter Primitives

#### Exact Match Filter

Being the main filtering primitive of Sparser, [Exact Match Filter](./core/src/main/java/com/meylism/sparser/core/operator/ExactMatchFilterOperator.java) 
searches for the exact match of a string in the given record.

Let's take the predicate `event = "RepositoryCreate" AND plang = "rust" AND lang = "en"` as an example. Exact Match 
Filter could search for a variety of substrings to determine whether a record can be filtered or not. If we assume the data is in 
UTF-8, here are some of the options: `Repo`, `toryCreate`, `ust`, `en`. 

To prove that **Sparser produces false positives, but not false negatives**, hypothetically, let's say Sparser has chosen 
the substring `en` to decide to filter or not. In this case `en` always matches as it is a substring of the key 
`event`. However, this is not the `en` that we are looking for, a false positive. If any of those substring is absent in the 
record, we can safely discard the record as its absence is certain.

#### Key-Value Match Filter

> Note: This filter is currently not supported. Therefore, preemptively converted into Exact Match Filter.

Besides searching for the exact match of a string in the given record, [Key-Value Match Filter](./core/src/main/java/com/meylism/sparser/core/operator/KeyValueMatchFilterOperator.java) 
makes sure that the value being looked up belongs to the key.

### Challenges

There are two key challenges in designing filtering primitives:
1. Filters should be hardware-efficient. Certain families of string search algorithms perform better under certain 
   conditions. Therefore, size of substring or any other factor that affects search time should be taken into 
   account while deriving filter operators from Sparser predicates.
   For example, the SIMD-based algorithm that authors suggested is optimized for 2-, 4-, and 8-byte substring look-ups.
2. Choosing an efficient filter [cascade](./core/src/main/java/com/meylism/sparser/core/filter/Cascade.java). To 
   decrease the overall false positive rate, a set of filtering primitives are combined into a cascade. In this case, 
   all substrings inside cascade are looked-up for existence before being 
   able to discard a record. The problem here is two-fold: (1) Sparser should choose the most optimal cascade and (2) it
   should do it fast since the search space for choosing the best cascade is combinatorial.

Sparser's solutions for the challenges above:
1. TODO: how to optimize string search time in Java
2. Sparser encompasses a cost-based [optimizer](./core/src/main/java/com/meylism/sparser/core/optimization/CostBasedOptimizer.java)
   that help select the optimal cascade. Furthermore, Sparser [prunes](./core/src/main/java/com/meylism/sparser/core/optimization/transformation/FilterPruningTransformer.java) the search space by
   restricting the number of filter primitives considered to avoid long search times.

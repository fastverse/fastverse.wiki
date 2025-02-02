User contributed benchmarks involving *fastverse* packages. Please add yours under the respective category.
***

## General Benchmarks

Title + Link | System | Date | Author | Features
------------ | ------ | ---- | ------ | --------
[Database-like ops benchmark](https://duckdblabs.github.io/db-benchmark/) | Linux Server (AWS E6i) | Recurring | [DuckDB Labs](https://github.com/duckdblabs) | S T C L
[DataFrame package benchmark](https://github.com/AdrianAntico/Benchmarks?tab=readme-ov-file#background) | Windows Server | June 2024 | [Adrian Antico](https://github.com/AdrianAntico) | S T C R L
[*collapse* and *dplyr*](https://sebkrantz.github.io/collapse/articles/collapse_and_dplyr.html#benchmarks) | Windows Laptop | January 2021 | [Sebastian Krantz](https://sebastiankrantz.com/) | S T R
[*collapse* intro benchmark](https://sebkrantz.github.io/Rblog/2020/08/31/welcome-to-collapse/#benchmark) | Windows Laptop | August 2020 | [Sebastian Krantz](https://sebastiankrantz.com/) | T R

## Specific Functionality Benchmarks

Title + Link | System | Date | Author | Features
------------ | ------ | ---- | ------ | --------
[Benchmarking rolling window functions in R](https://roald-arboel.com/blog/posts/2024/10/03/Benchmark-rolling/) | - | October 2024 | [Mikkel Roald-Arbøl](https://roald-arboel.com) | C 
[Joins: *collapse* vs. *data.table*](https://rpubs.com/zander-prinsloo/1114652) | - | 2024 | [Zander Prinsloo](https://github.com/zander-prinsloo) | T C
[P-value simulation](https://andrewghazi.github.io/posts/collapse_is_sick/sick.html) | - | November 2023 | [Andrew Ghazi](https://github.com/andrewGhazi) |
[Unique values: *collapse* vs. *data.table* vs. *dplyr*](https://johnmackintosh.net/blog/2020-11-25-collapse/#post-publishing-update) | Windows Laptop | December 2020 | [John MacKintosh](https://github.com/johnmackintosh) | T R


***
A benchmark can have the following desirable features: 

ID | Feature Name
-- | ------------
S  | Different Data Sizes (Number of Rows)
T  | Different Data Types (Integer, Double, String, etc.)
C  | Different Cardinality (Number of Groups)
R  | Real Data (Not Generated)
L  | Different Languages (R, Python, etc.)

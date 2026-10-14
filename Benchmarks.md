**User contributed benchmarks involving *fastverse* packages. Please add yours!**

### Desirable benchmark features

ID | Feature Name
-- | ------------
S  | Different Data Sizes (Number of Rows)
T  | Different Data Types (Integer, Double, String, etc.)
C  | Different Cardinality (Number of Groups)
R  | Real Data (Not Generated)
L  | Different Languages (R, Python, etc.)

***

## General Benchmarks

Title + Link | System | Date | Author | Features
------------ | ------ | ---- | ------ | --------
[Database-like ops benchmark](https://duckdblabs.github.io/db-benchmark/) | Linux Server 256Gb (E6i) | Recurrent | [DuckDB Labs](https://github.com/duckdblabs) | S T C L
[DataFrame package benchmark](https://github.com/AdrianAntico/Benchmarks?tab=readme-ov-file#background) | Windows Server 256Gb | June 2024 | [Adrian Antico](https://github.com/AdrianAntico) | S T C R L
[*collapse*, *arrow*, and *data.table*](https://htmlpreview.github.io/?https://raw.githubusercontent.com/SebKrantz/collapse/master/misc/arrow%20benchmark/arrow_benchmark.html) ([source](https://github.com/SebKrantz/collapse/tree/master/misc/arrow%20benchmark)) | M1 MacBook Pro 16Gb | August 2022 | [Sebastian Krantz](https://sebastiankrantz.com/) | T C R
[*collapse* and *dplyr*](https://sebkrantz.github.io/collapse/articles/collapse_and_dplyr.html#benchmarks) | Windows Laptop 8Gb | January 2021 | [Sebastian Krantz](https://sebastiankrantz.com/) | S T R
[*collapse* intro benchmark](https://sebkrantz.github.io/Rblog/2020/08/31/welcome-to-collapse/#benchmark) | Windows Laptop 8Gb | August 2020 | [Sebastian Krantz](https://sebastiankrantz.com/) | T R

## Specific Functionality Benchmarks

Title + Link | System | Date | Author | Features
------------ | ------ | ---- | ------ | --------
[Benchmarking rolling window functions in R](https://roald-arboel.com/blog/posts/2024/10/03/Benchmark-rolling/) | - | October 2024 | [Mikkel Roald-Arbøl](https://roald-arboel.com) | C 
[Joins: *collapse* vs. *data.table*](https://rpubs.com/zander-prinsloo/1114652) | - | 2024 | [Zander Prinsloo](https://github.com/zander-prinsloo) | T C
[300k p-value simulation](https://andrewghazi.github.io/posts/collapse_is_sick/sick.html) | - | November 2023 | [Andrew Ghazi](https://github.com/andrewGhazi) |
[Panel-lags and demeaning (slide 40)](https://raw.githubusercontent.com/SebKrantz/collapse/master/misc/useR2022%20presentation/collapse_useR2022_final.pdf) | M1 MacBook Pro 16Gb | June 2022 | [Sebastian Krantz](https://sebastiankrantz.com/) | R
[Unique values: *collapse* vs. *data.table* vs. *dplyr*](https://johnmackintosh.net/blog/2020-11-25-collapse/#post-publishing-update) | - | December 2020 | [John MacKintosh](https://github.com/johnmackintosh) | T R
[Vector processing benchmarks](https://github.com/kadyb/vector-benchmark) | - | May 2023 | [Krzysztof Dyba](https://github.com/kadyb) | L
[Raster processing benchmarks](https://github.com/kadyb/raster-benchmark) | - | May 2023 | [Krzysztof Dyba](https://github.com/kadyb) | L
[broadcasted addition ('+') of decimal numeric arrays: 'broadcast' ('R') vs 'Numpy' ('Python')](https://tony-aw.github.io/broadcast/about/benchmarks_numpy.html#results) | Windows 11, 32GB RAM, 2.50 GHz | April 2025 | [Tony Wilkes](https://github.com/tony-aw) | S C L
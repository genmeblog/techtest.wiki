# Functionality of tech.ml.dataset version 2.0-beta30

Based on article: https://atrebas.github.io/post/2019-03-03-datatable-dplyr/#addupdatedelete-columns

Full source code with results and R (through `clojisr`): https://github.com/genmeblog/techtest/blob/master/src/techtest/datatable_dplyr.clj

Some helper functions are created to perform certain operations, they are placed at the beginning of the code:

| fn name | desctiption |
| - | - |
| `aggregate` | aggregate dataset and add result to the given (or empty) map |
| `aggregate->dataset` | convert result of `aggregate` to a dataset |
| `group-by-columns-or-fn-and-aggregate` | group dataset by column(s) or fn and aggregate, return dataset |
| `sort-by-columns-with-orders` | sort-by columns with given order (`:asc` or `:desc`) |

All functions are not optimized and should be rewritten to use tech.ml.dataset internal functions. Issues are filled already.

## Dataset creation

## Basic operations

| Operation | Code | Comments |
| - | - | - |
| a | `b` | |
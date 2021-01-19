Objective: go through the prep material for BCB420.  
Estimated time: 8hr

Already went through most of _Basic course prep_ and _R basics_ in BCB441. Just review some important points below.

## Plagiarism  
> Estimated time: 30min  
> Actual time:  5min
> Jan. 18, 2021  

* Basically, any code that's not yours, you need to cite (stackoverflow, vignettes, code from other courses(!))

## R vectors
> Estimated time: 30min  
> Actual time:  20min
> Jan. 18, 2021 

Use `typeof()`, `class()`, `mode()`  
Vector elements must be of the same type  
Can index like `A[c(1,2,1,2)]`  
Omit indices 1 through 4 with `A[-(1:4)]`  
Get odd elements with `A[c(T, F)]`  
Can arbitrarily extend a vector like `A[7] <- "Seven"` even if `length(A) == 3` before, middle elements filled with `NA`  
Be careful with `sample()` and `seq()` on single element ranges!  
Reshape with `dim(A) <- c(2,3)`  
`cbind(a, b, specialname=9:12)` names the third one column  
Batch dimension for 3D matrices is the third dimension!  

## R data frames
> Estimated time: 20min  
> Actual time:  5min
> Jan. 18, 2021

Reading a csv:  
```
( data <- read.table("data.csv",
                    sep=",",
                    header=TRUE,
                    stringsAsFactors = FALSE) )
```

Remove a row with `data <- data[-2, ]`  
Add a row with `data <- rbind(data, x)`  
Access row names with `data$row.names`  

## R lists
> Estimated time: 5min  
> Actual time:  5min
> Jan. 18, 2021

Create with `data <- list(name="NoName", age=5)`  
Remember to use double brackets for indexing like `data[['name`]] <- "YesName"`  
Apparently need to do `x[[1]][1]` for result of `strsplit()`  

## R subsetting
> Estimated time: 20min  
> Actual time:  5min
> Jan. 18, 2021

Sort by some entry: `data[order(data$size), ]`  
Filter by substring: `data[grep("TATA", data$seq), ]`  

## R plots
`smoothScatter() and densCols` look great  


To better enable planning an algorithm for `lcov-rs`, this page will track how `lcov` aggregates the coverage data. This is helpful for:
* Finding surprising edge cases that aren't obvious from the `.gcda`/`.gcno` specifications
* Using as a guideline for `lcov-rs`
* Grokking the overarching process from `.gcda`/`.gcno` to `.info`

-----

## Workflow

1. Read `.gcno` file, from top to bottom, parsing only "lines" and "function" records

  ![](http://i.imgur.com/9LYBFOE.png)
  1. Within each "lines" record, track the global priority of "source files" per function by the order in which the "source files" are encountered (so, respective to the ordering of the file)
  2. Append each record's details to a global graph
  ![](http://i.imgur.com/HkvdWlp.png)
2. For each function, only keep the highest-priority "source file"
3. Convert graph from `{$function}->{$file}->$line` to `{$file}->{$function}->$line`
  ![](http://i.imgur.com/R8BL6Um.png)
4. Run `gcov` on related`.gcda` file.
5. Parse temporary `.gcov` file:

  ```
             -:    0:Source:tmp.c
             -:    0:Graph:tmp.gcno
             -:    0:Data:tmp.gcda
             -:    0:Runs:1
             -:    0:Programs:1
             -:    1:#include <stdio.h>
             -:    2:
             -:    3:int main (void)
             1:    4:{
             1:    5:  int i, total;
             -:    6:
             1:    7:  total = 0;
             -:    8:
            11:    9:  for (i = 0; i < 10; i++)
            10:   10:    total += i;
             -:   11:
             1:   12:  if (total != 45)
         #####:   13:    printf ("Failure\n");
             -:   14:  else
             1:   15:    printf ("Success\n");
             1:   16:  return 0;
             -:   17:}
```
  1. Filter to lines with markers such as `#####`, `call` and `function`.
  2. Using the filtered lines and the `.gcno` graph, output `FNDA`, `FN`, `FNF`, `FNH`, etc. lines into the output `.info` file
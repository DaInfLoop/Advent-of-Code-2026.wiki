# Day 1
Day 1 was easier than I expected, but obviously also AoC had just started, so I might be overstating it.

## Part 1
My initial idea was to use `collections.Counter` to count each line of the puzzle input:
```py
from aoc_utils import get_input
from collections import Counter

data = get_input("d1")
counter = Counter(data.splitlines())
```

`collections.Counter` exposes a `most_common(n: Optional[int])` method that returns a list with tuples of `(str, int)`, where the integer part is the frequency of that element. 

```py
>>> counter.most_common(3)
[('737', 7), ('671', 6), ('120', 6)]
```

I used that to get the first 3 most common elements, which ended up scoring me Part 1's star.

```py
part1 = 1
for k, _ in counter.most_common(3):
    part1 *= k

print("PART 1 ANSWER:", part1)
```

## Part 2
Part 2 required you to then get the least common elements. `collections.Counter` itself doesn't have a `least_common` function. However, if `n` is not given or is None for `most_common`, the element and frequency for all elements in the list are given:

```py
>>> counter.most_common()
[('737', 7), ('671', 6), ('120', 6), ..., ('770', 2), ('799', 1), ('496', 1)]
```

The idea with this was to use list slicing to get the last three tuples. I re-wrote a bit of my Part 1 code to have this work without having to call the method twice, but I ended up with the following code:
```py
from aoc_utils import get_input
from collections import Counter

data = get_input("d1")
counter = Counter(data.splitlines())
common = counter.most_common()

part1 = 1
for k, _ in common[:3]:
    part1 *= int(k)

print("PART 1 ANSWER:", part1)

part2 = 1
for k, _ in common[-3:]:
    part2 *= int(k)

print("PART 2 ANSWER:", part2)
```

## Aftermarks
I did some research of other people's solutions as well after solving the puzzle. One solution I saw by [WinslowJosiah](https://aoc.winslowjosiah.com/solutions/2026/day/1/) used Python's built-in `heapq` module, and is honestly much more cleaner than my method.

`heapq` exposes `nlargest` and `nsmallest`, which, as the name suggests, gets the `n` largest and `n` smallest elements from a heap (in this case, the counter).

```py
>>> from heapq import nlargest, nsmallest
>>> # Where each key of counter is already an integer, unlike my solution:
>>> nlargest(3, counter, key=lambda n: counter[n])
[737, 671, 120]
>>> nsmallest(3, counter, key=lambda n: counter[n])
[770, 799, 496]
```

Then, by using the `math.prod` function, each list was then multiplied out to calculate the product.
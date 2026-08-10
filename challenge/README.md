# Fix My Code Challenge

Five small programs, in five different languages, that all almost work. The
point of the project is not to rewrite them but to read someone else's code
carefully enough to find the one line that is wrong.

## What was wrong

### `0-fizzbuzz.py`

The branches were in the wrong order. `if (i % 3) == 0` was tested before the
`i % 3 == 0 and i % 5 == 0` branch, so every multiple of 15 matched "Fizz" first
and the FizzBuzz branch could never be reached. Moving the two-condition test to
the top fixes it: the most specific case has to be checked first.

### `1-print_square.js`

`parseInt(process.argv[2], 16)` was reading the size in base 16, so `10` became
16 and `4` stayed 4 (which is why small squares looked fine). The radix should be
10.

### `2-sort.rb`

Insertion sort, inserting in the wrong place. `result.insert(i - 1, i_arg)` puts
the value one slot too early, and when `i` is 0 the index `-1` counts back from
the end of the array instead, so values landed near the tail. `insert(i, i_arg)`
puts the value just before the first element that is greater than it, which is
where it belongs.

### `3-user.py`

Two bugs, both in the password handling:

- The setter stored the hash in `self._password`, one underscore, while the
  getter and `is_valid_password` read `self.__password`, two. Because of Python's
  name mangling those are genuinely different attributes, so the hash was written
  somewhere nothing ever looked.
- `is_valid_password` hashed the candidate and called `.upper()` on it, but the
  stored hash was lowercased. Two hexadecimal strings in different cases never
  compare equal.

### `4-delete_dnodeint/`

The bug is in the `else` branch of `delete_dnodeint_at_index`, the one handling
any index other than 0:

- `(*head)->prev->prev = (*head)->prev` made the previous node point back at
  itself. What it needs to do is bridge over the node being removed, so the line
  becomes `(*head)->prev->next = (*head)->next`.
- The node was freed *before* `(*head)->next` was read, so the relinking below
  worked on freed memory. That is why the deleted `98` came back as garbage
  instead of disappearing.

The fix saves the node in `tmp` first, relinks both of its neighbours, and frees
it last, once nothing needs to read through it any more.

I also added a `*head == NULL` check after the walk loop. If the index is exactly
the length of the list, the loop ends with `p == index` but `*head` already past
the last node, and the `else` branch would dereference NULL.

## Checks I ran

```
$ ./0-fizzbuzz.py 50          # 15, 30 and 45 now say FizzBuzz
$ ./1-print_square.js 10      # 10 lines of 10
$ ruby 2-sort.rb 12 41 2 C 9 -9 31 fun -1 32
$ ./3-user.py                 # prints "Test User" and nothing else
$ gcc -Wall -pedantic -Werror -Wextra -std=gnu89 main.c free_dlistint.c \
      print_dlistint.c add_dnodeint_end.c delete_dnodeint_at_index.c -o delete_dnodeint
$ ./delete_dnodeint
```

The C build is warning free and the program reports no leaks.

## Environment

Ubuntu 20.04 LTS. Python 3, Node, Ruby, gcc.

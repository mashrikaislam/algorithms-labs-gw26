## Fibonacci numbers

Source: [https://en.wikipedia.org/wiki/Fibonacci_sequence](https://en.wikipedia.org/wiki/Fibonacci_sequence)

The Fibonacci sequence is a sequence of numbers where:

1. The first and second numbers are both `1`, that is, `fibonacci(1) = fibonacci(2) = 1`
2. The numbers that follow are the sum of the previous TWO numbers, so\
   `fibonacci(3) = fibonacci(2) + fibonacci(1) = 1 + 1 = 2`\
   `fibonacci(4) = fibonacci(3) + fibonacci(2) = 2 + 1 = 3`.

```
fibonacci(5) = 5
fibonacci(6) = 8
fibonacci(7) = 13
fibonacci(8) = 21
fibonacci(9) = 34
```

## Basic implementation

Let's take a look at an implementation:

```python
def fibonacci(n):
    if n <= 0:
        return 0
    if n == 1:
        return 1
    return fibonacci(n-1) + fibonacci(n-2)
```

You can also find this in `algorithms-labs-gw26/lab1/fibonacci.py`, and run it:

```bash
cd algorithms-labs-gw26/lab1
python fibonacci.py
```

The code version also tells you how much time does it take to complete each calculation.

```
1. Explain what the code above is doing.
A: The function recursively calculates Fibonacci numbers by adding the previous two Fibonacci numbers. It returns 0 when n is less than or equal to 0 and returns 1 when n is 1. These base cases stop the recursion.

2. What happens if we remove the "if ... return ..." and only keep the last line?
A: There would be no base case to stop the recursion. The function would continue calling itself until Python raises a RecursionError.

3. What is fibonacci(20)? how much time did it take to calculate that?
A: fibonacci(20) = 6765. Time: [insert measured time].

4. What is fibonacci(30)? how much time did it take to calculate that?
A: fibonacci(30) = 832040. Time: [insert measured time].

5. How much time did it take you to calculate fibonacci(40)? (this might take a while...)
A: fibonacci(40) = 102334155. Time: [insert measured time].
```

## How many function calls?

Modify `fibonacci_counting.py` so that it does the same calculation as `fibonacci.py`, but it also counts how many times the function `fibonacci(n)` had to be called. Then answer the following:

```
1. How many function calls does fibonacci(1) take?
A: 1 function call.

2. How many function calls does fibonacci(5) take?
A: 15 function calls.

3. How many function calls does fibonacci(10) take?
A: 177 function calls.

4. Why is it so slow? Where does the complexity come from?
A: The function repeatedly calculates the same Fibonacci numbers. Each non-base-case call makes two recursive calls, causing the number of calls to grow exponentially.

5. Is this O(n)? is this O(2^n)? Why?
A: It is not O(n) because the number of calls grows exponentially rather than linearly. It is O(2^n) because each recursive call can create two additional calls and the recursion depth is at most n.

6. Is this Ω(n)? Why?
A: Yes, because the function makes at least n calls along its longest recursive branch. Its running time grows at least linearly.
```

## Memoization Optimization

Take a look at `fibonacci_counting.py`, where memoization is used.

```
1. How is this one different from the previous one?
A: This version stores previously calculated Fibonacci numbers and reuses them instead of calculating them again.

2. How much time does it take to calculate fibonacci(30)?
A: [insert measured time].

3. Why is it often faster?
A: It avoids repeated calculations by storing the results of previous function calls. Each distinct Fibonacci number only needs to be calculated once.

4. Also modify this file to count: how many times the function had to be called for fibonacci(30)?
A: 59 function calls, assuming an initially empty cache and that all function calls, including cache hits, are counted.

5. Is this O(n)? is this O(2^n)? Why?
A: It is O(n) because each distinct Fibonacci number is calculated only once. It is also technically O(2^n), but O(n) is a tighter upper bound.

6. Is this Ω(n)? is this Ω(2^n)? Why?
A: It is Ω(n) because a linear number of Fibonacci numbers must be calculated when starting with an empty cache. It is not Ω(2^n) because the number of calculations does not grow exponentially.
```

## Extension: Staircase Problem

Implement `fibonacci_threeway.py`, where:

1. The first, second, and third numbers are `1`.
2. The numbers afterwards are the sum of the previous **THREE** numbers, instead of two.
3. Your implementation should be optimized, taking less than 1 second to calculate `fibonacci_threeway(50)`.

## Optional, challenge problems

1. Instead of recursion, implement `fibonacci(n)` using iteration instead.
2. `fibonacci_memoized.py` fails if you give it a very large input number such as one million - why? Try fixing it.
3. There is an even faster way to calculate fibonacci numbers, in (almost) O(1) time. Read Wikipedia and try to implement it, or if you like a big challenge, implement it without looking it up.

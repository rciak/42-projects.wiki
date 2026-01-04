# Philosophers - Collection of questions

## Generall questions

* What is the sense of life?
* Is there any after all?

## Project related questions

The following questions about *structuring*, *algorithmic aspects* and
*technical* aspects* come to mind.

### Structuring

1. In which way should the information from the command line

    * `number_of_philosophers`
    * `time_to_die`
    * `time_to_eat`
    * `time_to_sleep`
    * `[number_of_times_each_philosopher_must_eat]`

    be stored / handled?
    which treads need that information?

### Algorithmic aspects

2. How to ensure the survival of as much philosophers as possible?

### 3. Technical aspects

3. How to clock time precise (enough) with the allowed functions?
4. Can Mutexes be used in printing to use the more convenient
  `printf` instead of `malloc` and `write`?

### 4. Clarification

5. Is it allowed that the eating, sleeping and thinking phases have duration 0 /
  are skipped?


# Learnings and notes - short

1. Threads share some parts of memory:

   * **global variables**,
   * **static variables** and,
   * **heap allocated memory**
  
   But each thread has its own stack, so stack-variables are not shared.

2. **Mutexes** can be used to prevent concurrent access to shared resources.

3. If there are threads besides the main thread those need to be joined
   (or detached).

# Learnings and notes - more detailed

1. 
    *

    *

      ```math
      e^{2\pi i} = 1
      ```

2. No additional details



### 📚 References

* **Threads and Mutexes:** 
  cf. Kerrisk, *The Linux Programming Interface*, Chapter 29, 30

# Collection of open questions

# Notes after I evaluated philosophers projects of other persons

# Appendix: Unsorted notes

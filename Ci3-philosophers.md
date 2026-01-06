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
5. How to best ensure that (in particular if `time_to_sleep == 0`)
   philosopher who just have finished eating is not grabbing the fork
   immeadiately again?

### 4. Clarification

6. Is it allowed that the eating, sleeping and thinking phases have duration 0 /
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

4. Though casting an integer `j` to a void pointer `void *j_ptr = (void *) j;`
   is provided by many compilers, it is no guranteed by the standard, cf.
   Kerrisk, *The Linux Programming Interface*, Section 29.3, p. 622

# Learnings and notes - more detailed

1. 
    *

    *

      ```math
      e^{2\pi i} = 1
      ```

2. No additional details

# 📚 References

* **Threads and Mutexes:**
  cf. Kerrisk, *The Linux Programming Interface*, Chapter 29, 30

* **A good think yourself guide:**
  [Gibbon][gibbon]

# Appendix

## A Unsorted notes

## B Notes after I evaluated philosophers projects of other persons

## C Collection of open questions

### From Gibbon's Webpage

Stuff from the webpage of [Gibbon][gibbon] where I lack good understanding;
if time allows after the project is evaluated the following would be interesting
to deal (deeper) with:

* [ ] *Context Switching*: How the system alternates between different threads
* [ ] *Thread States*: Running, ready, blocked, and how transitions occur
* [ ] What is a *semaphore*?
  * [ ] What is the difference between a mutex and a semaphore?
  * [ ] and when would you use each?
* [ ] **!!!** How to implement a solution guaranteeing no deadlocks will occur?

And particular for time and timing related stuff, more general ...

* [ ] *Timeouts*: Implementing time limits for operations
* [ ] *Time Precision*: Understanding the granularity of time measurements

... and more specific:

* [ ] How would you accurately track when a philosopher last ate and determine
      if they've died?
* [ ] What synchronization is needed around time-related operations?
* [ ] How would you implement a monitoring system that doesn't interfere
      with the philosophers' activities?

[gibbon]: https://www.gibbontech.com/ecole42/philosophers/index.html

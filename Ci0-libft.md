# Learnings and notes - short

## C stuff

1. The C Standart does not seem to specify whether strings (including their
  nullterminator) can be larger than `SIZE_MAX` bytes, cf. a
  [conversation](https://groups.google.com/g/comp.std.c/c/NewGPYEXSCE).
  But assuming a **regular C string**, i.e. having a *size* between
  1 byte (only nullterminator) and `SIZE_MAX` bytes, it's *length*
  is between 0 bytes and `SIZE_MAX - 1` bytes,
  since the nullterminator is not counted.  
  Short: *length* = *size* - 1.
2. General it seems that at least in practice it is assumed that more
  `SIZE_MAX` bytes for a string (or other objects) are not feasible.

3. The **modulo operation** `%` in C follows the *symmetric variant* (going along
  with *truncated division*). Another common approach goes along with
  *floored division*. Cf.
  [wikipedia][wiki_modulo] and see also some details below.

4. **Casting** As a special case of the C99 Standard, casting an `int` to an
  `unsigned int` is always defined. But casting an `unsigned int ui;` to an
  `int` is guaranteed to work only if the `ui <= INT_MAX` holds true, cf.
  also the details below.  
  (*Remark*: This was noticed during the ft_printf project)

## A very good article

In the Joel Spolsky's 
[Article](https://www.joelonsoftware.com/2001/12/11/back-to-basics/)
many interesting topics are mentioned.
[Details.](https://github.com/rciak/42-projects/wiki/Ci0-libft#polsky-back-to-basics)

* Strlcat and other string catenation implementations 
  are **Shlemiel the Painter**'s algorithms and can hence be slow.
  
* Insights to **malloc** and why allocating in powers of `2` is interesting.

## Signed vs unsigned variables

* `int` is always signed
* `char` in contrast can mean `unsigned char` or `signed char`
  (depending on the implementation / plattform)

**Literature:**
[The anomaly of the char type in c][char_anaomaly]

[char_anaomaly]: https://abstractexpr.com/2023/04/30/the-anomaly-of-the-char-type-in-c/

# Learnings and notes - more detailed

1. No additional details.
2. No additional details.
3. **Modulo operator `%`**: Given numbers $a \in \Z$ and
   $n \in \Z \setminus \{0\}$ there are (in the interesting case $|n| \geq 2$)
   exactly two possible ways of writing $a$ in the form

    ```math
    a = q n + r 
    ```

    with $q, r \in \Z$ and $|r| < |n|$. There is exactly one possible choice
    $r = r_+ \in \{0, 1, 2, \ldots, n-1\}$. Whereas the second
    possibility consists in choosing $r = r_- \in \{-(n-1), \ldots, -1, 0\}$.

    Instead of choosing between these alternatives individually for each pair
    $(a, m)$, it is common to choose $r$ such that its sign relates to the sign
    of either $a$ or $m$.
    C.f. [wikipedia][wiki_modulo] for the following common variants of
    defining $\operatorname{mod}\colon\Z \times (\Z\setminus\{0\}) \to \Z$.

    * *symmetric variant:* Fractional digits of $\tfrac an$ are just truncated,
      i.e. we have a rounding towards $0$. In other words

        ```math
        q := \operatorname{trunc}(\tfrac an) \quad \leadsto \quad
        \underbrace{r}_{=: a \bmod n} = a - \operatorname{trunc}(\tfrac an) n\,.
        ```

      In this approach the identities

      ```math
      \begin{align}
          a  \bmod (-n) &=   a \bmod n   \nonumber\\
        (-a) \bmod   n  &= -(a \bmod n)  \nonumber
      \end{align}
      ```

      holds true for all $a \in \Z$ and all $n \in (\Z \setminus \{0\})\,$.
      In particular $a$ and $a \bmod n$ have the same sign for this way
      of defining $\operatorname{mod}\colon\Z \times (\Z\setminus\{0\}) \to \Z$.

    * Another common approach 
      (used in quite a bunch of other programming languages)
      follows *Donald Knuth* via *flooring* the division, i.e. rounding it
      towards $-\infty$.

      ```math
       q := \lfloor \tfrac an \rfloor \quad \leadsto \quad
       \underbrace{r}_{=:a \bmod  n}={} a - \lfloor \tfrac an \rfloor n\,.
      ```

      The implications

      ```math
      \begin{align}
        n > 0 &\implies a \bmod n \in \{0, 1, \ldots, n -1\}\,,     \nonumber\\
        n < 0 &\implies a \bmod n \in \{0, -1, \ldots, -(n -1)\}\,, \nonumber\\
      \end{align}
      ```

      hold true for all $a \in \Z$ and all $n \in (\Z \setminus \{0\})\,$.
      In particular $n$ and $a \bmod n$ have the same sign for that way
      of defining $\operatorname{mod}\colon\Z \times (\Z\setminus\{0\}) \to \Z$.

  [wiki_modulo]:
  https://en.wikipedia.org/w/index.php?title=Modulo&oldid=1286945142

4. **Casting** As a special case of the C99 Standard, casting an `int` to an
  `unsigned int` is always defined. But casting an `unsigned int ui;` to an
  `int` is guaranteed to work only if the `ui <= INT_MAX` holds true, cf. the
  following extract from `WG14/N1256 Committee Draft — Septermber 7, 2007`
  of `ISO/IEC 9899:TC3`.
  
    ```text
    6.3.1.3 Signed and unsigned integers
    When a value with integer type is converted to another integer type other 
    than _Bool, if the value can be represented by the new type, it is 
    unchanged.
    Otherwise, if the new type is unsigned, the value is converted by repeatedly
    adding or subtracting one more than the maximum value that can be
    represented in the new type until the value is in the range of the new type.
    Otherwise, the new type is signed and the value cannot be represented in it;
    either the result is implementation-defined or an implementation-defined signal
    is raised.
    ```

## Spolsky: Back to Basics

In the Joel Spolsky's
[Article](https://www.joelonsoftware.com/2001/12/11/back-to-basics/)
many interesting topics are mentioned, e.g.

* Strlcat and other string catenation implementations
  are **Shlemiel the Painter**'s algorithms and can hence be slow,
  roughly speeking something like

  ```math
    \mathcal{O}(n^2)
  ```

  time complexity, if `n` times another string of length `n` is attached.

* Why letting **malloc reserving byteblocks** of size

  ```math
    2^l \quad \text{where } l \in \mathbb{N},
  ```

  might be a good idea.

# Collection of open questions

* In term of bytes and bits: How is a pointer set up in memory?
* How do pointers of type signed char differ from those of type unsigned char?
* What happens when a void pointer gets casted in an unsigned char pointer
  or signed char pointer?
* What about pointers of type int or pointers to a struct?
* `ft_strlcpy`:
  * Will the original strlcpy produce an empty string if size == 1?
  * What if size == 0? Will strlcpy then leave dest unchanged?
* What does it mean that memory is *aligned*, cf. manpage of calloc?

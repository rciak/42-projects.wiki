# Learnings and notes - short

## C stuff

* The C Standart does not seem to specify whether strings (including their
  nullterminator) can be larger than `SIZE_MAX` bytes, cf. a
  [conversation](https://groups.google.com/g/comp.std.c/c/NewGPYEXSCE).
* General it seems that at least in practice it is assumed that more
  `SIZE_MAX` bytes for a string (or other objects) are not feasible.

* C strings (including their nullterminator) can be assumed to consist
  of at most `SIZE_MAX` bytes, cf.

## A very good article

In the Joel Spolsky's 
[Article](https://www.joelonsoftware.com/2001/12/11/back-to-basics/)
many interesting topics are mentioned.
[Details.](https://github.com/rciak/42-projects/wiki/Ci0-libft#polsky-back-to-basics)

* Strlcat and other string catenation implementations 
  are ****Shlemiel the Painter**'s algorithms and can hence be slow.
  
* Insights to **malloc** and why allocating in powers of `2` is interesting.

## Signed vs unsigned variables

* `int` is always signed
* `char` in contrast can mean `unsigned char` or `signed char`
  (depending on the implementation / plattform)

**Literature:**
[The anomaly of the char type in c][char_anaomaly]

[char_anaomaly]: https://abstractexpr.com/2023/04/30/the-anomaly-of-the-char-type-in-c/

# Learnings and notes - more detailed

## Spolsky: Back to Basics

In the Joel Spolsky's
[Article](https://www.joelonsoftware.com/2001/12/11/back-to-basics/)
many interesting topics are mentioned, e.g.

* Strlcat and other string catenation implementations 
  are ****Shlemiel the Painter**'s algorithms and can hence be slow, 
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



# Collection of open questions:

* In term of bytes and bits: How is a pointer set up in memory?
* How do pointers of type signed char differ from those of type unsigned char?
* What happens when a void pointer gets casted in an unsigned char pointer
  or signed char pointer?
* What about pointers of type int or pointers to a struct?
* `ft_strlcpy`:
  * Will the original strlcat produce an empty string if size == 1?
  * What if size == 0? Will strlcat then leave dest unchanged?
* What does it mean that memory is *aligned*, cf. manpage of calloc?

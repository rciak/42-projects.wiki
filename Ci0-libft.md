# Learnings and notes - short

## Signed vs unsigned variables

* `int` is always signed
* `char` in contrast can mean `unsigned char` or `signed char`
  (depending on the implementation / plattform)

**Literature:**
[The anomaly of the char type in c][char_anaomaly]

[char_anaomaly]: https://abstractexpr.com/2023/04/30/the-anomaly-of-the-char-type-in-c/

# Learnings and notes - more detailed


# Collection of open questions:

* In term of bytes and bits: How is a pointer set up in memory?
* How do pointers of type signed char differ from those of type unsigned char?
* What happens when a void pointer gets casted in an unsigned char pointer
  or signed char pointer?
* What about pointers of type int or pointers to a struct?
* `ft_strlcpy`: 
  * Will the original strlcat produce an empty string if size == 1?
  * What if size == 0? Will strlcat then leave dest unchanged?
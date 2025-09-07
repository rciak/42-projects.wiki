# ToDo List

1. *Development Steps*  
   The Substeps, cf. [Details](#plan_substeps) in the Appendix,
   of the following main step are done
    * [ ] STEP 1: Setting up basic mlx structure
    * [ ] STEP 2: Create (dummy) graphics
    * [ ] STEP 3: Parsing I (only rough checks for the time being)
    * [ ] STEP 4: Create real graphics (non zooming yet)
    * [ ] STEP 5: Zoom
    * [ ] STEP 6: Translating Image
    * [ ] STEP 7: Color Cycling
    * [ ] STEP 8: Parsing II (with proper finer checking)
3. *Coding: Providing Infrastructure*
    * [ ] Headerfile
        * [ ] #include "mlx.h"
    * [ ] Makefile
        * [X] Include libft building in core Makefile
        * [ ] compile with Minilib flags `-lmlx -lXext -lX11`
        * [ ] compile with Mathflag `-lm`
4. *Coding: Nice to do*
    * [ ] Implement Speedups:
        * [ ] Block zooming in if full window show only points marked as
              belonging to the (computationally approximated) Mandelbrodt set.

5. *Checklist*
    * [ ] Mandatory part as described in exercise pdf
    * [ ] Before submission: Check [general submission checklist](#before_subm_checklist) in the Appendix
    *[ ] Before submission: Check also Benjamins testing ideas on
              https://github.com/poechlauerbe/42_tests
6. *Prepare for evaluation*
    * [ ] Have a look what are the advantages of Wayland over X-Window system

[eval_sheet_checklist]: https://42evals.com/Cursus/fract-ol





# Learnings and notes - short

* `-pg ` Compile flag: For **p**rofiling with **gprof**
  (preinstalled on 42 Vienna machines).

  * Sample built:

    ```zsh
    make GPROF=1 re
    export GMON_OUT_PREFIX=fractol_profile
    ./fractol Mandelbrot
    gprof fractol fractol_profile.3007418
    ```

    Quick to Terminal version:

    ```zsh
    export GMON_OUT_PREFIX=fractol_profile; 
    make GPROF=1 re; sleep 1; ./fractol Mandelbrot; ls -al
    gprof fractol fractol_profile.<ID>
    ```

# Snippets by Perplexity

3. 

# Learnings and notes - more detailed

# By Perplexity

### Please provide a summary table with respect on how many the bits in a double are used to represent the sign, the mantissa, the exponent; provide information regarding precision and range both with respect to base 2 and 10, please.

Here’s a comprehensive summary table for IEEE 754 double-precision (64-bit) floating-point numbers:


| Component | Bits Used | Description | Precision (Approx.) | Range (Base 2) | Range (Base 10) |
| :-- | :-- | :-- | :-- | :-- | :-- |
| Sign | 1 | Indicates positive or negative | – | – | – |
| Exponent | 11 | Encodes the exponent (biased) | – | Exponent: −1022 to +1023 | ~$2.225 \times 10^{-308}$ to $1.798 \times 10^{308}$ |
| Mantissa (Fraction) | 52 | Fractional part of the number | ~15–17 decimal digits | 53 bits (including implicit leading bit) | ~15–17 significant decimal digits |
| **Total** | **64** |  |  |  |  |

#### Details:

- **Precision**: Mantissa enables approximately 15–17 decimal digits of precision.
    - In binary: 53 bits (52 explicit, 1 implicit leading bit for normalized numbers).
- **Exponent Range**: Biased exponent encodes exponents from −1022 to +1023.
    - Smallest positive normal value: $2^{-1022}$
    - Largest finite value: $(2 - 2^{-52}) \times 2^{1023}$
- **Decimal Range**: Smallest normal ≈ $2.225 \times 10^{-308}$; Largest finite ≈ $1.798 \times 10^{308}$.
- **Sign Bit**: 0 for positive, 1 for negative.

This structure is what allows `double` precision floating-point numbers to cover such a broad range with high precision for scientific and mathematical applications.


1.
    *

    *

      ```math
      e^{2\pi i} = 1
      ```

2. No additional details

# Collection of open questions

1. What is the meaning of the `p` in the compiler options `-pg`?
2. What exactly happens in floats?
    * What is exactly precission and what has it likely to do with approximation
      estimations?

# Notes after I evaluated fractol projects of other persons

# <a name="plan_substeps"></a> Plan: Steps and Substeps

**Caution: This is / will be work on progress ;-)**

## STEP 1: Setting up basic mlx structure

### 1.1 Create closable window

1. Program opens a window
2. Clicking on the X closes the window
3. Pressing ESC also closes the window

### 1.2 Create two closable windows

1. Program opens a window
2. Pressing ESC closes both windows

### 1.3 Separate event handler and fractal calulation / drawing

1. Do a simple (printing based) proof of concept:
   Event handler register variables and the loop hook function reacts on their
   change.
2. Do such a separation of event handlers and (dummy) graphics.


### Defone

* 1.1. works without segfaulting and with valgrind being content
* 1.2. works without segfaulting and with valgrind being content
* 

## STEP 2: Create (dummy) graphics

1. Create display / image 
2. Make it have different rgb colors
3. put it to window

### Defone

* Green shows up
* No segfaults and valgrind is content

## STEP 3: Parsing

1. argc >=2 ?
2. argv[1] $\in$ \{ "mandelbrot", "julia", "m7" \}  ?
3. Ensure:
    * "mandelbrot" -> argc == 2
    * "julia"      -> argc == 4  
          && re und im are float variables
    * "m7" -> argc == 2
4. Read in floats if need
5. Call dummy fractal functions

### Defone

* All of the following are *working*
  * dummy function for julia prints also Real and 
    Imaginary Part of the complex number c.
  * Correct input calls the correct fractal,
    * ./fractol mandelbrot
    * ./fractol "mandelbrot"
    * ./fractol m7
    * ./fractol "m7"
    * ./fractol julia 1 2
    * ./fractol "julia" 1 2
    * ./fractol julia -2 3
    * ./fractol julia 0 0  
      Optical inspection--> is it a circle?!

* Similar as before but with floats  
* *Error* is given by the following testcases:
  * ./fractol
  * ./fractol ""
  * ./fractol julia "" 1
        ("" should not be interpretated as 0)
  * ./fractol "julia 1 2"
  * ./fractol "julia " 1 2
* *Error* happens in case like before but with floats

## STEP 4: Create real graphics (non zooming yet)

*To be formulated more precise when arriving at this step*
**Some related questions:**

* How to setup rendering as generic as possible?

## STEP 5: Zoom

1. Zentral point zoom
2. Mouse point zoom

## STEP 6: Translating Image

1. The arrow keys make the image move...

## STEP 7: Color Cycling

* Choose Palette size
* Make Simple Pallete for testing
* Create beautiful pallete
  (or add rule "restore beautiful old colors" in **m**akefile ...)

## Optional: STEP 8: Performance optimization
*


##   Testcases

* Does Program break when zoom reaches min resolution limit?
* Does Program break when zoom approaches the maximum possible?








# APPENDIX: Notes from my first time doing fractol - What has not been put above

## Notes after having finished project:

Cf. also [Things to consider after Project is done](#consider_afterwards)

The following is taken from Free Code Camp, cf. [below](#conventional_commits).

## Learning

### Resources and guides

Worthwile to mention:
* Unfortunately not available for Fractol: A guide in the 42-cursus [gitbook]
* [Beautiful Video][dimension_code_video] on Fractals and their generation by DIMENSION CODE

For me more relevant to the **project**:
* [tutorial] with *Checklist* by Thuggonaut (Thuy Quematon)
* [Blog][leo_gaudin_blog] by Léo Gaudin 
* [Blog][oceano_blog] by oceanO / jalal92
    * [Video MiniLibX Intro][video_oceano_mlx]
* [MiniLibX Library short overview][minilibx_overview] by Olivier Crouzet
* [MiniLibX Library detailed documentation][minilibx_detailed] by Harm Smits  
  *potentially better than the official docu*.
  
[gitbook]: https://42-cursus.gitbook.io
[dimension_code_video]: https://www.youtube.com/watch?v=wUlVFYJIUNA
[tutorial]: https://github.com/Thuggonaut/42IC_Ring02_Fractol
[leo_gaudin_blog]: https://medium.com/@leogaudin/fract-ol-creating-graphically-beautiful-fractals-6664b6b045b5
[oceano_blog]: https://medium.com/@jalal92/fractol-22a21a1ad5bd
[video_oceano_mlx]: https://www.youtube.com/watch?v=bYS93r6U0zg

[minilibx_overview]: https://qst0.github.io/ft_libgfx/man_mlx.html
[minilibx_detailed]: https://harm-smits.github.io/42docs/libs/minilibx.html


## Things to consider in implementation

Probably helpful:
* `mlx.h` as installed in 42 Vienna, cf. [Copy in the Appendix](#mlx.h)
* `#include X11/keysym.h`: A predefined list / map of keysymbols
  * The Names for the keys can be found in `/usr/include/X11/keysymdef.h`
* *Transform rgb Tripel to single integer*  `red << 16 | green << 8 | blue`  
  !Only for one endian! Depends if Endian is *little endian* or *big endian*.

Needs attention during Coding!
* `xvar = (t_xvar)* mlx_init` allocates mem refered to by the following pointers:
  * `xvar->display`
  * `xvar` itself
* *Don’t use* mlx_pixel_put  
  --> use `mlx_put_image_to_window` instead., cf. [Gaudin](#hint_leo_gaudin).


### Notes / Annotations

# OLD Appendix

## <a name="mlx.h"></a> Copy of the mlx.h

The content of  `/usr/include/mlx.h` was the follwing on 28.04.2024:

```
/*
** mlx.h for MinilibX in 
** 
** Made by Charlie Root
** Login   <ol@epitech.net>
** 
** Started on  Mon Jul 31 16:37:50 2000 Charlie Root
** Last update Tue May 15 16:23:28 2007 Olivier Crouzet
*/

/*
**   MinilibX -  Please report bugs
*/


/*
** FR msg - FR msg - FR msg
**
** La MinilibX utilise 2 librairies supplementaires qu'il
**      est necessaire de rajouter a la compilation :
**   -lmlx -lXext -lX11
**
** La MinilibX permet le chargement des images de type Xpm.
** Notez que cette implementation est incomplete.
** Merci de communiquer tout probleme de chargement d'image
** de ce type.
*/


#ifndef MLX_H

#define	MLX_H


void	*mlx_init();
/*
**  needed before everything else.
**  return (void *)0 if failed
*/


/*
** Basic actions
*/	

void	*mlx_new_window(void *mlx_ptr, int size_x, int size_y, char *title);
/*
**  return void *0 if failed
*/
int	mlx_clear_window(void *mlx_ptr, void *win_ptr);
int	mlx_pixel_put(void *mlx_ptr, void *win_ptr, int x, int y, int color);
/*
**  origin for x & y is top left corner of the window
**  y down is positive
**  color is 0x00RRGGBB
*/


/*
** Image stuff
*/

void	*mlx_new_image(void *mlx_ptr,int width,int height);
/*
**  return void *0 if failed
**  obsolete : image2 data is stored using bit planes
**  void	*mlx_new_image2(void *mlx_ptr,int width,int height);
*/
char	*mlx_get_data_addr(void *img_ptr, int *bits_per_pixel,
			   int *size_line, int *endian);
/*
**  endian : 0 = sever X is little endian, 1 = big endian
**  for mlx_new_image2, 2nd arg of mlx_get_data_addr is number_of_planes
*/
int	mlx_put_image_to_window(void *mlx_ptr, void *win_ptr, void *img_ptr,
				int x, int y);
int	mlx_get_color_value(void *mlx_ptr, int color);


/*
** dealing with Events
*/

int	mlx_mouse_hook (void *win_ptr, int (*funct_ptr)(), void *param);
int	mlx_key_hook (void *win_ptr, int (*funct_ptr)(), void *param);
int	mlx_expose_hook (void *win_ptr, int (*funct_ptr)(), void *param);

int	mlx_loop_hook (void *mlx_ptr, int (*funct_ptr)(), void *param);
int	mlx_loop (void *mlx_ptr);
int mlx_loop_end (void *mlx_ptr);

/*
**  hook funct are called as follow :
**
**   expose_hook(void *param);
**   key_hook(int keycode, void *param);
**   mouse_hook(int button, int x,int y, void *param);
**   loop_hook(void *param);
**
*/


/*
**  Usually asked...
*/

int	mlx_string_put(void *mlx_ptr, void *win_ptr, int x, int y, int color,
		       char *string);
void	mlx_set_font(void *mlx_ptr, void *win_ptr, char *name);
void	*mlx_xpm_to_image(void *mlx_ptr, char **xpm_data,
			  int *width, int *height);
void	*mlx_xpm_file_to_image(void *mlx_ptr, char *filename,
			       int *width, int *height);
int	mlx_destroy_window(void *mlx_ptr, void *win_ptr);

int	mlx_destroy_image(void *mlx_ptr, void *img_ptr);

int	mlx_destroy_display(void *mlx_ptr);

/*
**  generic hook system for all events, and minilibX functions that
**    can be hooked. Some macro and defines from X11/X.h are needed here.
*/

int	mlx_hook(void *win_ptr, int x_event, int x_mask,
                 int (*funct)(), void *param);

int	mlx_do_key_autorepeatoff(void *mlx_ptr);
int	mlx_do_key_autorepeaton(void *mlx_ptr);
int	mlx_do_sync(void *mlx_ptr);

int	mlx_mouse_get_pos(void *mlx_ptr, void *win_ptr, int *x, int *y);
int	mlx_mouse_move(void *mlx_ptr, void *win_ptr, int x, int y);
int	mlx_mouse_hide(void *mlx_ptr, void *win_ptr);
int	mlx_mouse_show(void *mlx_ptr, void *win_ptr);

int	mlx_get_screen_size(void *mlx_ptr, int *sizex, int *sizey);

#endif /* MLX_H */
```

## <a name="before_subm_checklist"></a> Copy of the Before-Submission-Checklist

Susequent there is a copy of the [Before-Submission-Checklist][submcheckl] (git version fb87a7e, Commit on Feb 13, 2024) 

[submcheckl]: https://github.com/rciak/Info_Mine/blob/main/lessons_learned/checklist_projectsubmission.txt

```
****************************************************************************
* C h e c k l i s t :  b e f o r e   s u b m i t t i n g  a  p r o j e c t *
****************************************************************************

Point that I'm not sure yet are marked with a  "!U!" which stands for (!U!)nsure

(A++) Make sure that there are evaluations slots!!!

(A) Normconformity
	A.0 Everything Norminetted?
	A.1 42-Header also in Makefile?
	A.2 Are all helper functions defined as static?
	A.3 Are there forbidden functions used?
			(!U!)-->  nm -s  <-- or
			(!U!)-->  nm -us <--

(A*) Request Conformity
	A.4 Are there unneccessary files?
				--> git ls-files <--
				--> git rm .gitignore <--
				--> git rm diagram* <--
4) Makefiles:
	a) Is .Phony rule correct?
	b) Are all targets built correctly?
	   \\\\\\\\\\\\\\\\\\\\\\\\\\\\\
			make 
			make
			make
			make re
			-------
			make all
			--------
			make bonus
			make bonus
			----------
			make
			----
			make <e.g. libft.a> 
			-------------------
			make clean
			make fclean
	        ////////////////////////	
	c) Does the Makefile not relink?
	   \\\\\\\\\\\\\\\\\\\\\\\\\\\\\
			make all
			make all
	   /////////////////////////////
5) Are there memory leaks?
	   Check with ...
			funcheck
			valgrind
```

## <a name="plan_substeps"></a> Plan: Steps and Substeps

**Caution: This is / will be work on progress ;-)**

### STEP 1: Create closable window

1. Program opens a window
2. Clicking on the X closes the window
3. Pressing ESC also closes the window

#### Defone

* Substep 2. works without segfaulting and with valgrind being content
* Substep 3. works without segfaulting and with valgrind being content
* Resizing the window, moving around does not cause segfaults and 
  valgrind is content  
  *Remark*: Resizing was not possible

### STEP 2: Create (dummy) graphics

1. Create display / image 
2. Make it have different rgb colors
3. put it to window

#### Defone

* Green shows up
* No segfaults and valgrind is content

### STEP 3: Parsing

1. argc >=2 ?
2. argv[1] $\in$ \{ "mandelbrot", "julia", "m7" \}  ?
3. Ensure:
    * "mandelbrot" -> argc == 2
    * "julia"      -> argc == 4  
          && re und im are float variables
    * "m7" -> argc == 2
4. Read in floats if need
5. Call dummy fractal functions

#### Defone

* All of the following are *working*
  * dummy function for julia prints also Real and 
    Imaginary Part of the complex number c.
  * Correct input calls the correct fractal,
    * ./fractol mandelbrot
    * ./fractol "mandelbrot"
    * ./fractol m7
    * ./fractol "m7"
    * ./fractol julia 1 2
    * ./fractol "julia" 1 2
    * ./fractol julia -2 3
    * ./fractol julia 0 0  
      Optical inspection--> is it a circle?!

* Similar as before but with floats  
* *Error* is given by the following testcases:
  * ./fractol
  * ./fractol ""
  * ./fractol julia "" 1
        ("" should not be interpretated as 0)
  * ./fractol "julia 1 2"
  * ./fractol "julia " 1 2
* *Error* happens in case like before but with floats

### STEP 4: Create real graphics (non zooming yet)

*To be formulated more precise when arriving at this step*
**Some related questions:**

* How to setup rendering as generic as possible?

**Remark:** Likely both the Mandelbrot set and the (filled) Julia set can be regarded
a sections of one and the same higher dimensional object;
the following is not mathematically fully sound but the idea should be in there:

Let $\Omega_1$ and $\Omega_2$ be nonempty open and connected subsets
of $\mathbb{C}$.
Consider some holomorphic function
$f: \Omega_1 \times \Omega_2 \to \mathbb{C}$ of two complex variables 
and the sequence of holomorphic functions
$f_n: \Omega_1 \times \Omega_2 \to \mathbb{C}$, $n\in \mathbb{N}_0$
obtained by iterating in its first variable:

```math
f_0(z,c) := f(z,c)
```

```math
f_1(z,c) := f\big(f_0(z,c),c\big)
```

```math
f_2(z,c) := f\big(f_1(z,c),c\big),
```

and more general

```math
f_{n+1}(z,c) := f\big(f_n(z,c),c\big)
```

for all $n\in \mathbb{N}_0$ and all $z \in \Omega_1, c \in \Omega_2$. "Defining"

```math
A   := \mathbb{C} \setminus \text{Mandelbrot}
       \approx \{c \in \mathbb{C}: f_n(0,c) \to \infty \}
```

```math
B_c := \mathbb{C} \setminus \text{filled} J_c
       \approx \{z \in \mathbb{C}: f_n(z,c) \to \infty \}
```

```math
S                := \{(z,c) \in \mathbb{C}^2: f_n(z,c) \to \infty \}
```

we can see

```math
\{0\} \times A   =  S \cap  \big( \{0\} \times  \mathbb{C} \big),
```

```math
B_c \times \{c\} =  S \cap  \big(  \mathbb{C}  \times \{c\} \big)\,.
```

This states that both $A$  and $B_c$ are (complex) 1d sections of the (complex)
2d set $S$, i.e. they are (real) 2d sections of the same (real) 4d set.

### STEP 5: Zoom

1. Zentral point zoom
2. Mouse point zoom

### STEP 6: Translating Image

1. The arrow keys make the image work...

### STEP 7: Color Cycling

* Choose Palette size
* Make Simple Pallete for testing
* Create beautiful pallete
  (or add rule "restore beautiful old colors" in **m**akefile ...)

###   Testcases

* Does Program break when zoom reaches min resolution limit?
* Does Program break when zoom approaches the maximum possible?

## <a name="conventional_commits"></a> Conventional Commits

**Preliminary remark:** The following is taken from [Free Code Camp][git_log_messages] and is intended to be closer looked at only in the next circle.
See also: https://www.conventionalcommits.org/en/v1.0.0/
    
[git_log_messages]: https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages/#:~:text=feat%20%E2%80%93%20a%20new%20feature%20is,bug%20nor%20adds%20a%20feature

[...] Conventional Commit is a formatting convention that provides a set of rules to formulate a consistent commit message structure like so:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```
The commit type can include the following:

```
feat     – a new feature is introduced with the changes
fix      – a bug fix has occurred
chore    – changes that do not relate to a fix or feature and  
           don't modify src or test files (for example updating dependencies)
refactor – refactored code that neither fixes a bug nor adds a feature
docs     – updates to documentation such as a the README or other markdown files
style    – changes that do not affect the meaning of the code, likely related to
           code formatting such as white-space, missing semi-colons, and so on.
test     – including new or correcting previous tests
perf     – performance improvements
ci       – continuous integration related
build    – changes that affect the build system or external dependencies
revert   – reverts a previous commit
```
* The commit type subject line should be all lowercase with a character limit to encourage succinct descriptions.
* The optional commit body should be used to
  * provide further detail that cannot fit within the character limitations of the subject line description.
  * It is also a good location to utilize BREAKING CHANGE: <description> to note the reason for a breaking change within the commit.

The footer is also optional. We use the footer to link the JIRA story that would be closed with these changes for example: Closes D2IQ-<JIRA #> .

**Full Conventional Commit Example**
```
fix: fix foo to enable bar

This fixes the broken behavior of the component by doing xyz. 

BREAKING CHANGE
Before this fix foo wasn't enabled at all, behavior changes from <old> to <new>

Closes D2IQ-12345
```

## Some details

### <a name="hint_leo_gaudin"></a> Hint from Léo Gaudin

* Draw pixels on an image  
  💡 Don’t use mlx_pixel_put like I did at first.  
  It’s slow and you can’t re-render the canvas.  
  Use **mlx_put_image_to_window** instead.

## <a name="consider_afterwards"></a> Stuff to consider after project is evaluated

- [ ] Tell Léo Gaudin of an error:
          
Every complex number put into the suite will either:
* converge to a finite number
* diverge to infinity

--> The suite can also show periodic or somewhat chaotic behaviour, e.g. in the case c = 0, $z_0 = \exp(i 2/3\pi)$, $z_0 = \exp(i \sqrt{2}\pi)$.

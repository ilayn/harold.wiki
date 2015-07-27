# `harold` Wiki pages

## Introduction
`harold` is a control systems library written in pure Python3. The purpose of this library is to disclose the development of control algorithms in an open-source (MIT licensed) fashion. `harold` fully supports the mantra of *reproducible research* and thus aims to provide the means of accessible and transparent computational development tools. 

----

For control engineers and academicians, the day-to-day requirements of an individual can be classified roughly as number crunching and data visualizations. Given the ridiculous discrepancy between the academia and the industry, both sides require certain kind of special tools for their needs. 

Especially, the very-often used calculations such as model representation conversion from Transfer Functions to State Space representations and vice versa, zero and pole locations, damping, stability margin information and so on are either built-in or used with closed code in the commercial software that dominate the control field, say matlab, scilab, mathematica etc. 

Another source for these algorithms is the celebrated [SLICOT](http://slicot.org) collection that holds the FORTRAN implementations of the essentials of a control system library. Some commercial software such as [matlab](http://www.mathworks.com/search/site_search.html?c[]=entire_site_en&q=SLICOT) also use this library via wrapping the FORTRAN-compiled code inside their own system. However, regardless of how outstanding this library is, it has two fundamental problems. 

First one is an inherent problem and partially solvable. It is written in FORTRAN and uses FORTRAN 77 flavor. This is a major drawback for the contemporary users as it is quite difficult to decipher its syntax let alone creating something new. Moreover, it is highly optimized for performance. Thus, even the simplest operations are put into speed-up form that is almost always far more cumbersome than its naive way of implementation. Therefore, it practically becomes inaccessible again. An alternative route to fix this problem is to wrap the whole library in a high level format (see for example: [Slycot](https://github.com/jgoppert/Slycot) that partially accomplishes this). But involves the user-intervention with compilers and many other things that should not be expected from a regular control toolbox user. We should note that actually that's what the Scientific stack of Python; namely SciPy and NumPy precisely do this around the well-known BLAS and LAPACK libraries but manage to automate everything without any additional software requirements on the user. 

Second problem is the [license of SLICOT](http://slicot.org/obtaining-slicot). This type of licensing is fundamentally incompatible with *reproducible research* and also cannot be used in a commercial context. This is completely avoided in [MIT-licensed tools](https://tldrlegal.com/license/mit-license). 

Long story short, The fundamental tools of our supposedly-mathematically-driven field is virtually impossible to modify or replace. Changing this fact is the goal of `harold`. 

A secondary objective is to get rid of aesthetically ugly and clunky user interfaces out of the way and let users choose their favorite way of working ranging from the über-nerdy `emacs` and `vim` terminal lovers to 
visually-satisfied ones via the amazing (and again open-source) [Jupyter/IPython](https://jupyter.org/) framework. 



## Contribute!

`harold` appreciates all kinds of contributions. The development code is located on [this Github repository](https://github.com/ilayn/harold). The development tries to follow the extremely basic guidelines:

  - The tool should be modular such that others can replace a part of the algorithm with their favorite.

  - The tool should favor the user not the code. If something is amenable to automation it shouldn't ask it from the user (under the common definition of reason). 

  - The tool should be as clean as possible hopefully free from temporary computations in redundant variables ala matlab coding style. 

  - The tool should be documented properly at least at the conceptual level and preferrably compatible with Sphinx format. 

## Contact

Currently, `harold` is developed by Ilhan Polat. You can use 

  - the [Github repository issues page](https://github.com/ilayn/harold/issues)
  - send an email to `harold.of.python` username for a Gmail address 
  + drop a line in the Gitter chat room : [![Join the chat at https://gitter.im/ilayn/harold](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/ilayn/harold?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

for suggestions/corrections/questions.  
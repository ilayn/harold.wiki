`harold` defines two main objects. A `State()` object and a `Transfer()` object. These are the only *classes* of the library. Everything else is basically a *function* or a *method*. 

To demonstrate some examples, you create a state space or transfer function representation via the following syntax:

    G = State([[0,1],[-2,-1]],[[0],[1]],[[1,0]],0)
    H = Transfer(1,[1,2,1])

As you can see there is no `;` needed for suppressing the output. If we type `G` we get

     Continous-time state represantation
     1 input(s) and 1 output(s)
     
      Poles(real)    Poles(imag)    Zeros(real)    Zeros(imag)
    -------------  -------------  -------------  -------------
               -1              0
               -1              0

This will be better represented in the future versions. Important to note is the matrix syntax of NumPy is a little awkward and we don't have much to change that now. However, in turn, `harold` tries to be as forgiving as possible expecting the least formal representation of arrays. 

For example, for MIMO Transfer representations you can simply give a common numerator or denominator and it will be completed internally to a matching size, e.g.,

    G = Transfer(1,[ [ [1,1],[1,2,1] ],[ [2,3],[1,3,3,1] ] ])

Notice how we had to increase the nesting of the bracket level to make it contain arrays for a 2x2 system. This is, say in matlab, is done via curly braces but for Python, brackets are natural for a list syntax. 
***
### Note!
Before we proceed, it is probably the place to emphasize the obvious fact, we are now working with a full fledged programming language but not a customized and specific software. Thus, it is indeed required that one needs to know basic Python to proceed with this library. However, once you get comfortable with it, you would know a programming language not a special domain-specific software. In any case it is a win-win situation should you bother to get acquainted with Python.  
***

## What can I do with `harold`? 

If the development plan goes accordingly, pretty much everything that is related to control systems number-crunching. The testing phase is coming to an end, however, certain functionality is seemingly in place

  - State, Transfer representations
  - Pole/zero computations
  - Minimal realizations
  - Controllabe/Observable Hessenberg Forms
  - Pole/Zero cancellation distance computations
  - Discretizations/Undiscretizations
  - Frequency Response calculations
  - LTI Algebra (add,mul,sub,feedback)
  - Polynomial Operations

The coded-but-not-tested parts are the essential synthesis techniques
  - Pole placement
  - LQR/LQG
  - Ackermann pole placement
and so on. 

Another point-of-interest is the interactive plots that is not ready yet however quite promising. That would hopefully minimize the right-click mania that follows almost every plotting command in the commercial software for Bode, Nyquist, Sensitivity, Coherence and others.

There are also a lot of helper functions that either designed for a purpose or makes things a bit easier. As an example, if you have a matrix and you would like to create a State representation out of it, you can simply do 

    A = np.array([[-1,1,0,0],[0,0,1,0],[-1,-3,-3,1],[1,0,0,0]])
    G = State(*ssslice(A,3))

and it will slice the matrices and thanks to Python argument syntax it will provide it as separate arguments. The reverse is also true that if you have a State system, you can basically get the whole system matrix concatenated via 

    B = ssconcat(G)
    B
gives back 

    array([[-1.,  1.,  0.,  0.],
           [ 0.,  0.,  1.,  0.],
           [-1., -3., -3.,  1.],
           [ 1.,  0.,  0.,  0.]])

For example, you would like to have a row compressed, observable Hessenberg form such that the rows of C matrix is compressed on the right end (you don't need to but you can via optional arguments, first selecting the observable form and then instructing to compress it on the opposite side)

    >>>> M = np.array([[-6.5,  0.5,  6.5, -6.5,  0. ,  1. ,  0. ],
                       [-0.5, -5.5, -5.5,  5.5,  2. ,  1. ,  2. ],
                       [-0.5,  0.5,  0.5, -6.5,  3. ,  4. ,  3. ],
                       [-0.5,  0.5, -5.5, -0.5,  3. ,  2. ,  3. ],
                       [ 1. ,  1. ,  0. ,  0. ,  0. ,  0. ,  0. ]])
    >>>> G = State(*ssslice(M,4)
    >>>> A , B , C , D = G.matrices 
    >>>> a,b,c,k = staircase(A,B,C,form='o',invert=True)

    >>>> a
    array([[ 0.        , -6.        , -7.48528137,  0.        ],
           [-6.        ,  0.        ,  9.48528137,  0.        ],
           [ 0.        ,  0.        , -6.        ,  0.        ],
           [ 0.        ,  0.        ,  1.41421356, -6.        ]])

    >>>> b
    array([[ 3.        ,  2.        ,  3.        ],
           [ 3.        ,  4.        ,  3.        ],
           [ 1.41421356,  0.        ,  1.41421356],
           [ 1.41421356,  1.41421356,  1.41421356]])

    >>>> c
    array([[ 0.        ,  0.        ,  0.        ,  1.41421356]])

    >>>> k
    array([ 1.,  1.])

Here `k` is the size of the block that is identified at each step of the staircase. We can deduce that two of the modes are already unobservable since the upper left 2x2 block does not interact with the lower right two modes (A21 block is identically zero). Let's check the minimality indeed:

    >>>> a,b,c = minimalrealization(A,B,C)

    >>>> a
    array([[-6.        ,  0.        ],
           [ 1.41421356, -6.        ]])

    >>>> b
    array([[ 1.41421356,  0.        ,  1.41421356],
           [ 1.41421356,  1.41421356,  1.41421356]])
    
    >>>> c
    array([[ 0.        ,  1.41421356]])

which gives a 2x2 system as we have expected (hoping that there is no uncontrollable mode). 


Suppose you have some polynomials and would like to compute the LCM/GCD. Then you can go about 

    a , b = haroldlcm([1,3,0,-4],[1,-4,-3,18],[1,-4,3],[1,-2,-8])

which returns 

    >>>> a 
        (array([   1.,   -7.,    3.,   59.,  -68., -132.,  144.])

    >>>> b
        [array([  1., -10.,  33., -36.]),
         array([  1.,  -3.,  -6.,   8.]),
         array([  1.,  -3., -12.,  20.,  48.]),
         array([  1.,  -5.,   1.,  21., -18.])]

Here `a` is the least common multiple and `b` is the array of polynomials that are needed to be multiplied by the original polynomials (in the order of appearance) to obtain the LCM. 



***
Until the proper documentation is ready, this might give you a hint of what is meant by a different front-end to the typical day-to-day control engineering tasks. 


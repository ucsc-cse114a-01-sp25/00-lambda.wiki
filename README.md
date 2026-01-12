# Assignment 0: Lambda Calculus (145 points)

## Getting started

### GitHub Classroom

Assignments will be distributed through GitHub Classroom. You will receive an invite link for `00-lambda` on the course Zulip. Once you accept the invitation, a private repository for your assignment will be created automatically. The repository name typically follows
the format `<assignment-name>-<github-name>` (for example, `00-lambda-kmill`). You can always find the link to your private repository by clicking on the GitHub Classroom link again.

### Environment

In this course, the centerpiece of your Haskell development environment will be a tool called *Stack*. Stack is a command-line tool for building Haskell software projects and managing their dependencies.  All of the assignments in CSE114A are structured as Stack projects, and you need Stack so that you can compile, run, and test your code.

Your TAs will help you during discussion sections to get your development environments set up.

#### Local installation

Install Stack by one of the following methods. Note that there are directions for Linux, MacOS, and Windows; make sure you follow the correct ones.

- *(Recommended)* Install GHCup. This program manages your Haskell toolchain for you (similar to `rustup` for Rust). During installation it asks you a number of questions; you can safely accept the default options. You may need to explicitly install `stack`, which you can do interactively using `ghcup tui`. https://www.haskell.org/ghcup/
- Or: Install Stack directly: https://tinyurl.com/stackinstall
- Or: Use the CSE 114A Dev Container if you run into trouble (uses VS Code and Docker):
  https://github.com/UCSC-CSE-114A/cs114a-devcontainer/wiki/README

Try running `stack --version` at the command line. If you see a version number, then you have a basic setup.

Next, at the top level of your cloned assignment repository, run `stack build` at the command line. Running `stack build` for the first time **will take several minutes** and will download, compile, and install a bunch of stuff. When `stack build` is done, it will show a message that starts with `Installing executable hw0`. Once you see this, you know everything is working.

#### Codespaces

You can use Github Codespaces as your development environment. If you do, please create a Codespace **from your private repository** and push your code changes there as you work. **DO NOT** create a Codespace from the public assignment repository.

To create Codespaces: 1. Go to your private repository’s GitHub page. 2. Click Code -> Codespaces -> Create codespace on main.

You can open the Codespaces terminal and and run the `stack build` command like above to test your environment.

## Submission Instructions

You must include at the top level of your assignment repository a file called `INTEGRITY.md` that gives credit to all sources you used while working on the assignment. So that you have an idea of the level of detail that is expected, we have provided an [example `INTEGRITY.md` file](https://ucsc-cse-114a.github.io/spring25/static_files/INTEGRITY.example.md). Thorough citation is the way to avoid running afoul of accusations of misconduct.

Make sure all of your files are pushed to your GitHub repository before submitting.

To make a submission, go to the assignment on Gradescope and use GitHub as a submission method. This will run an autograder within a few minutes and give feedback. You may re-submit an unlimited number of times before the submission deadline.

*Note:* You can run `stack test` locally to see autograder results before submission.

## Overview

The objective of this assignment is for you to understand
the **lambda calculus** and the notion of computation-by-substitution.

You will write programs directly in the lambda calculus,
and test them using an interpreter called [Elsa](https://github.com/ucsd-progsys/elsa).
The [Elsa overview](https://github.com/ucsd-progsys/elsa#overview) is a useful reference
for the kinds of things you can do with Elsa, which mostly break down into "define named lambda terms" (using `let`)
and "verify lambda reductions" (using sequences of terms separated by arrows like `=b>`).

(**Elsa version note:** We are using Elsa 0.2.2.0 instead of the newer 0.3.0.0. Features like `conf` are not available. The [online demo](https://elsa.goto.ucsd.edu/index.html) also uses 0.2.2.0.)

The assignment is in the files:

1. `tests/01_bool.lc`
2. `tests/02_plus.lc`
3. `tests/03_minus.lc`

You can edit these files and then run them in one of two ways:

* **(RECOMMENDED)** by running `stack exec elsa <path>` at the command line in the hw0 repository, where `<path>` is the path to the relevant file listed above (e.g., `stack exec elsa tests/01_bool.lc` if you are at the top level of the assignment directory).
* by copying them into the [`elsa` online playground](https://elsa.goto.ucsd.edu/index.html) and editing them there.

If you want to use Elsa locally, you will need to have first run `stack build` in the assignment directory to force Elsa to be installed on your system.

If you want to use Elsa online, be sure to **copy back the result**
into the corresponding local file before submitting.

## Assignment Testing and Evaluation

Your functions/programs **must** compile and run with `stack`.

All the points will be awarded automatically, by
**evaluating your functions against a given test suite**.

When you run

```shell
$ stack test
```

The output of `stack test` should include

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test.
You are encouraged to try to understand the testing code,
but you will not be graded on this.

**REMARK**: For problems 1 and 2, when using `=d>`, you don't need to unfold
every definition. It is often easier to keep some definitions folded until
their code is needed.

## Problem 1: `01_bool.lc`  

**NOTE: DO NOT** use the `=*>` or `=~>` operators
anywhere in your solution for this problem, or you
will get 0 points for the assignment.

**NOTE: YOU MAY** replace `=d>` with `=b>` in the
last line.


### Part (a) (5 points)

Complete a sequence of `=b>` (beta-substitution) and `=d>` (expand one or more definitions) steps needed to reduce `NOT FALSE` to `TRUE`.  You may also use renaming steps (`=a>`) if that makes things easier for you.

### Part (b) (5 points)

Complete a sequence of `=b>` (beta-substitution) and `=d>` (expand one or more definitions) steps needed to reduce `AND FALSE TRUE` to `FALSE`.  You may also use renaming steps (`=a>`) if that makes things easier for you.

### Part (c) (5 points)

Complete a sequence of `=b>` (beta-substitution) and `=d>` (expand one or more definitions) steps needed to reduce `OR TRUE FALSE` to `TRUE`.  You may also use renaming steps (`=a>`) if that makes things easier for you.

## Problem 2: `02_plus.lc`  

**NOTE: DO NOT** use the `=*>` or `=~>` operators
anywhere in your solution for this problem, or you
will get 0 points for the assignment.

**NOTE: YOU MAY** replace `=d>` with `=b>` in the
last line.


### Part (a) (10 points)

Complete a sequence of `=b>` (beta-substitution) and `=d>` (expand one or more definitions) steps needed to reduce `INCR ONE` to `TWO`.  You may also use renaming steps (`=a>`) if that makes things easier for you.

### Part (b) (10 points)

Complete a sequence of `=b>` (beta-substitution) and `=d>` (expand one or more definitions) steps needed to reduce `ADD ONE ZERO` to `ONE`.  You may also use renaming steps (`=a>`) if that makes things easier for you.

### Part (c) (10 points)

Complete a sequence of `=b>` (beta-substitution) and `=d>` (expand one or more definitions) steps needed to reduce `ADD ONE TWO` to `THREE`.  You may also use renaming steps (`=a>`) if that makes things easier for you.

## Problem 3: `03_minus.lc`

In this section, you will switch from evaluating lambda calculus expressions to *programming* in the lambda calculus.  You'll write five lambda calculus functions: `SKIP1`, `DECR`, `SUB`, `ISZ`, and `EQL`.

**NOTE:** You only need to write lambda calculus
definitions for `SKIP1`, `DECR`, `SUB`, `ISZ`, and `EQL`.
If you modify **any other** part of the file
you will get 0 points for the assignment.

**PRO TIP:** To test your definitions incrementally, replace `undefined` in the
definitions of `SKIP1`, `DECR`, `SUB`, `ISZ`, and `EQL` with any syntactically valid lambda calculus expression. This 
should allow Elsa to parse the file so you can get results for the cases you are working on.

### Part (a) (30 points)

The `SKIP1` function takes a function `f` and a pair `p` where the left-hand item in `p` indicates whether an application of `f` has been "skipped" yet, and the right-hand item in `p` is some lambda calculus expression `expr`.

`SKIP1` returns a pair `p'`, with the following characteristics:
  * If the left-hand item of the original pair `p` is `TRUE`, indicating that an application of `f` has already been "skipped", the right-hand side of `p'` should be `f` applied to the expression `expr`.
  * If the left-hand item of the original pair `p` is `FALSE`, indicating that an application of `f` has *not* yet been "skipped", then the right-hand side of `p'` should just be `expr` -- in other words, you will *skip* the application of `f` to `expr`.
  * The left-hand item of `p'` indicates whether an application of `f` has ever been "skipped", either on this call to `SKIP1` or on a previous call to `SKIP1`.

<details>
  <summary>Hint</summary>

  The left-hand item of the pair returned by `SKIP1` is actually always going to be the same thing, regardless of what the arguments to `SKIP1` are.  (Think about why this is the case.)
</details>

Replace the definition of `SKIP1` with a suitable
lambda calculus expression (i.e., replace `undefined` with a suitable
term) so that the below reductions are valid.
 
```haskell
eval skip1_false :
  SKIP1 INCR (PAIR FALSE ZERO)
  =~> (\b -> b TRUE ZERO)         --  PAIR TRUE ZERO :: No skip yet, so skip application here.

eval skip1_true_zero :
  SKIP1 INCR (PAIR TRUE ZERO)
  =~> (\b -> b TRUE ONE)          -- PAIR TRUE ONE :: Skip happened already, so apply INCR to ZERO

eval skip1_true_one :
  SKIP1 INCR (PAIR TRUE ONE)
  =~> (\b -> b TRUE TWO)          -- PAIR TRUE TWO :: Skip happened already, so apply INCR to ONE
```

### Part (b) (15 points)

The `DECR` function decrements a number by one.  It takes a natural number *n* (encoded as a Church numeral) and returns the natural number *n-1* (encoded as a Church numeral).  If its argument is `ZERO`, however, it just returns `ZERO`.

Replace the definition of `DECR`
with a suitable lambda calculus expression (i.e., replace `undefined`
with a suitable term) so that the following reductions
are valid:

<details>
  <summary>Hint</summary>

  There are (at least) two standard ways of writing <code>DECR</code>.
  One uses <code>SKIP1</code>, and one does not. If you get stuck figuring out one of them,
  try to figure out the other, instead.

  You only need to find one of them for this assignment.
</details>

```haskell
eval decr_zero :
  DECR ZERO
  =~> ZERO

eval decr_one :
  DECR ONE
  =~> ZERO

eval decr_two :
  DECR TWO
  =~> ONE
```

### Part (c) (20 points)

The `SUB` function implements subtraction on natural numbers.  It takes two arguments, natural numbers *n* and *m*, encoded as Church numerals, and returns the number *n-m* as a Church numeral.  If *n-m* would be less than 0, then `SUB` just returns `ZERO`.

Replace the definition of `SUB` (subtract) with a
suitable lambda calculus expression (i.e., replace `undefined`
with a suitable term) so that the following
reductions are valid:

```haskell
eval sub_two_zero :
  SUB TWO ZERO
  =~> TWO

eval sub_two_one :
  SUB TWO ONE
  =~> ONE

eval sub_two_two :
  SUB TWO TWO
  =~> ZERO

eval sub_two_three :
  SUB ONE TWO
  =~> ZERO
```

### Part (d) (10 points)

The `ISZ` function takes a lambda calculus expression *expr* as its argument, and returns `TRUE` if *expr* evaluates to `ZERO` and `FALSE` otherwise.

Replace the definition of `ISZ` (is-equal-to-zero)
with a suitable lambda calculus expression (i.e., replace `undefined`
with a suitable term) so that the following
reductions are valid:

```haskell
eval isz_zero :
  ISZ ZERO
  =~> TRUE

eval isz_one :
  ISZ ONE
  =~> FALSE
```

### Part (e) (25 points)

The `EQL` function takes two natural numbers *n* and *m* encoded as Church numerals, and returns `TRUE` if *n = m* and `FALSE` otherwise.

Replace the definition of `EQL` (is-equal)
with a suitable lambda-term (i.e., replace
`undefined` with a suitable term) so that
the following reductions are valid:

<details>
  <summary>Hint 1</summary>
  If you try to implement this recursively,
  you'll run into a wall -- <code>EQL</code> cannot refer to itself.
  Try to find another way to compare two numbers.
</details>

<details>
  <summary>Hint 2</summary>
  Can you use <code>SUB</code> in a clever way?
</details>

```haskell
eval eq_zero_zero :
  EQL ZERO ZERO
  =~> TRUE

eval eq_zero_one :
  EQL ZERO ONE
  =~> FALSE

eval eq_one_two :
  EQL ONE TWO
  =~> FALSE

eval eq_two_two :
  EQL TWO TWO
  =~> TRUE

eval eq_two_one :
  EQL TWO ONE
  =~> FALSE
```

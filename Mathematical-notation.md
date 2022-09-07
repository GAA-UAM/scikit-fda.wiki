Notation to follow in scikit-fda documentation and related publications, if possible:

# Naming

The name used to denote a particular variable usually depends on its type:

- Scalars: in lowercase, like $x$.
  - A exception is made for quantities that are used as limits for counters, which are in uppercase (e.g. $N$)
- Vectors: in bold and lowercase, like $\mathbb{x}$.
- Matrices: in bold and uppercase, like $\mathbb{X}$.
- Functions: in lowercase, like $x$.
- Random variables, random vectors, stochastic processes: in uppercase, like $X$.

There are cases in which special rules apply, as we will now explain.

## Iteration counters

For variables representing iteration counters, usually we use the lowercase name of the counter limit (which in this case would be uppercase). For example:
$$\sum_{n=1}^N x_n$$.

## List of useful predefined notations

We then give a list of some symbols that we always use for some quantities, in order to be consistent:

- The main object of study is usually a random process/field denoted as $X$, belonging to the space of functions $\mathcal{X}$ (usually $L^2([0, 1]) $). We will take a set of $N$ observations denoted as $\\{x_n\\}_n^N$.
- If there is a target for the problem (for example in regression or classification problems), the target associated with $x_n$ will be denoted as $y_n$.
- The domain of the functions will be denoted as $\mathcal{T}$.
- In the case that the functions are vector-valued or not univariate, $P$ will denote the domain dimension and $Q$ the codomain dimension. Thus we could write $x_n: \mathcal{T} \subset \mathbb{R}^P \to \mathbb{R}^Q$. If there is no need of mentioning these cases, omit them for simplicity.
- If the observations are discretized on the same grid points, the number of grid points for each dimension will be denoted as $\\{M_p\\}_{p=1}^P$. If there is only one domain dimension, we should use just $M$ for simplicity.
- For classification problems, the number of classes will be denoted as $K$. The classes themselves will be referred as by number for simplicity. Thus $y_n \in \\{1, \ldots, K\\}$.
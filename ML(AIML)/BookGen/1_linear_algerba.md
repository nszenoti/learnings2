
# Part I — Mathematical & ML Foundations

> **The Blueprint:** To build an engine that processes human language, we must first translate the messy, fluid world of words into something a computer can manipulate. Computers do not understand nuance, poetry, or context; they understand numbers, arrays, and geometric transformations. This first part builds your mathematical toolset. We are not doing homework here—every vector, derivative, and probability distribution we introduce is a literal building block for a Transformer.

## Chapter 1 — Linear Algebra for ML

### The Analogy: The Dial Dashboard of Meaning

Imagine you are building a system to profile the flavor of different coffees. You could use three dials: **Bitterness**, **Sweetness**, and **Fruitiness**.

If you turn the Bitterness dial to $+8$, Sweetness to $+2$, and Fruitiness to $+1$, you have a specific point in your flavor space—a dark espresso. If you have another coffee with dials set to $+2$, $+7$, and $+8$, you have a fruity light roast.

```
   Bitterness
       ^
       |   .(8, 2, 1) [Dark Espresso]
       |
       |       .(2, 7, 8) [Fruity Light Roast]
       +-------------------> Sweetness
      /
     /
    v
Fruitiness
```

Linear algebra is simply the language of managing these dashboards of dials. When an LLM processes a word, it assigns it a massive dashboard of thousands of dials (called dimensions). Instead of tracking flavor, these dials track abstract concepts like "tense," "royalty," or "animacy."

### Scalars, Vectors, and Matrices

Let's formalize these dashboards.

- **Scalar:** A single number representing magnitude. In our analogy, this is the reading on just one dial (e.g., Bitterness $= 8$). We write it as a lowercase letter: $x = 8$.
    
- **Vector:** An ordered list of numbers. This is the entire setting of your dashboard, pointing to a specific spot in space. We write it as a bold lowercase letter: $\mathbf{x} = [8, 2, 1]$.
    
- **Matrix:** A grid of numbers. Imagine stacking multiple dashboards on top of each other to compare different coffees simultaneously. We write it as a bold uppercase letter: $\mathbf{M}$.
    

Here is how we visualize a matrix containing the dial profiles of three different coffee blends:

```
                [ Bitterness  Sweetness  Fruitiness ]
Blond Roast     [     2           7          8      ]
Espresso Blend  [     8           2          1      ] = Matrix M (3 x 3)
House Blend     [     5           5          4      ]
```

In an LLM, a single token (like the word "king") is represented as a **vector**. An entire sentence is represented as a **matrix**, where each row is a vector for a different word.

### The Dot Product: Measuring Similarity

What if we want to know how similar two coffee blends are? This is where the dot product comes in.

To find the dot product of two vectors, you multiply their corresponding dials together and sum the results.

The sentence below describes the calculation mathematically:

The dot product computes the sum of the products of corresponding elements in two sequences of numbers.

It exists because we need a concrete way to measure geometric similarity; if two vectors point in the exact same direction, their dot product is maximized.

$$\mathbf{a} \cdot \mathbf{b} = \sum_{i=1}^{n} a_i b_i$$

Let's calculate the similarity between our Blond Roast $\mathbf{a} = [2, 7, 8]$ and Espresso $\mathbf{b} = [8, 2, 1]$:

$$\mathbf{a} \cdot \mathbf{b} = (2 \times 8) + (7 \times 2) + (8 \times 1) = 16 + 14 + 8 = 38$$

#### The Geometric Intuition

If two vectors point in the same direction, their corresponding dials are both large positive or both large negative numbers, yielding a massive dot product. If they are perpendicular ($90^\circ$ apart), their dot product is exactly $0$, meaning they share zero contextual similarity.

> **Why this matters for LLMs:** This is the foundational mechanic of **Attention**. When a model asks, "Which words in this sentence relate to the word _bank_?", it computes the dot product between the vector for _bank_ and the vectors for every other word in the sentence. The highest scores win the model's attention.

### Matrix Multiplication: Transforming Space

If a vector is a point in space, multiplying a vector by a matrix is like picking up that space, stretching it, rotating it, and slamming it back down.

Imagine you want to convert our flavor profiles (Bitterness, Sweetness, Fruitiness) into consumer reactions: **Intensity** and **Refreshment**. You can construct a transformation matrix $\mathbf{W}$ that maps the 3 flavor inputs to the 2 emotional outputs.

```
                  Transformation Matrix W
                 [ Intensity  Refreshment ]
   Bitterness    [    0.9        -0.4     ]
   Sweetness     [    0.1         0.6     ]
   Fruitiness    [   -0.2         0.8     ]

Input Vector x (Blond Roast): [2, 7, 8]

Output Vector y = x * W
y[Intensity]   = (2 * 0.9) + (7 * 0.1) + (8 * -0.2) =  1.8 + 0.7 - 1.6 = 0.9
y[Refreshment] = (2 * -0.4) + (7 * 0.6) + (8 * 0.8) = -0.8 + 4.2 + 6.4 = 9.8

Output Vector y: [0.9, 9.8] (Low intensity, highly refreshing!)
```

The sentence below describes the calculation mathematically:

Matrix multiplication computes the dot products of the rows of the first matrix with the columns of the second matrix.

It exists because neural networks are essentially layers of these transformations, shifting data from input spaces (raw pixels or words) into abstract semantic spaces.

$$\mathbf{C}_{ij} = \sum_{k} \mathbf{A}_{ik} \mathbf{B}_{kj}$$

### Transpose, Identity, and Inverse

To navigate these transformations safely, we need a few specialized operators:

- **Transpose ($\mathbf{M}^\top$):** Flipping a matrix over its diagonal, turning its rows into columns. If $\mathbf{M}$ is a $(3 \times 2)$ matrix, $\mathbf{M}^\top$ becomes a $(2 \times 3)$ matrix. This is used constantly to align shapes before a dot product.
    
- **Identity Matrix ($\mathbf{I}$):** The matrix equivalent of the number $1$. It is a square matrix with $1$s on the diagonal and $0$s everywhere else. Multiplying any matrix by $\mathbf{I}$ leaves it completely unchanged.
    
- **Inverse ($\mathbf{M}^{-1}$):** The undo button. If matrix $\mathbf{M}$ rotates space $45^\circ$ clockwise, multiplying by $\mathbf{M}^{-1}$ rotates it $45^\circ$ counter-clockwise, returning everything to its original state ($\mathbf{M}\mathbf{M}^{-1} = \mathbf{I}$).
    

```
Identity Matrix (I)         Transpose (M^T)             Inverse (M^-1)
   [ 1  0  0 ]               If M = [ 1  2 ]             Transforms space back 
   [ 0  1  0 ]                      [ 3  4 ]             to its original state.
   [ 0  0  1 ]               M^T  = [ 1  3 ]             M * M^-1 = I
                                    [ 2  4 ]
```

### Eigenvalues and Eigenvectors: The Axis of Change

When a matrix transforms space, it twists and stretches almost every vector in sight. However, there are always a few special, stubborn vectors that _do not change their direction_ during the transformation—they only scale up or down.

These special directions are **Eigenvectors**, and the factor by which they stretch or shrink is the **Eigenvalue** ($\lambda$).

The sentence below describes the relationship mathematically:

This equation computes the scalar scaling of a specific vector when transformed by a matrix.

It exists to find the invariant linear pathways of a transformation, allowing us to decompose complex spatial warps into simpler, independent stretching actions.

$$\mathbf{M}\mathbf{v} = \lambda\mathbf{v}$$

Think of a spinning globe. Every point on the surface is moving in circles, changing direction constantly. But the North and South poles stay exactly where they are—they form the axis of rotation. Eigenvectors are the structural axes of a matrix's transformation space.

### Concrete PyTorch Implementation

Let's look at how we initialize word vectors and compute their semantic similarity using raw PyTorch.

Python

```
import torch

# 1. Define vectors for words: [Bitterness, Sweetness, Fruitiness]
# shape: (3,) representing a 3-dimensional vector space
espresso = torch.tensor([8.0, 2.0, 1.0])
blond = torch.tensor([2.0, 7.0, 8.0])
dark_roast = torch.tensor([9.0, 1.0, 1.0])

# 2. Compute similarity via dot product (scalar output)
sim_espresso_blond = torch.dot(espresso, blond)
sim_espresso_dark = torch.dot(espresso, dark_roast)

print(f"Similarity (Espresso <-> Blond): {sim_espresso_blond.item()}") # Output: 38.0
print(f"Similarity (Espresso <-> Dark):   {sim_espresso_dark.item()}")   # Output: 75.0

# 3. Batch processing using Matrix Multiplication
# Stack sentences/words into a matrix of shape (3, 3)
coffee_matrix = torch.stack([espresso, blond, dark_roast]) 

# Compute all pairwise similarities at once by multiplying the matrix by its transpose
# shape: (3, 3) x (3, 3) -> (3, 3)
pairwise_similarities = torch.matmul(coffee_matrix, coffee_matrix.T)
print("\nAll Pairwise Similarities Matrix:\n", pairwise_similarities)
```

### Mental Model Check

1. If two word vectors have a dot product of zero, what does that imply about their geometric relationship and their contextual meaning to an LLM?
    
2. Why can we represent a sentence as a matrix and a single word as a vector? What do the rows and columns represent?
    
3. When passing an embedding through a linear layer in a model, what is physically happening to that word's representation in space?
    

> **The Next Step:** We can now represent words as vectors and measure their similarity. However, language is highly uncertain and context-dependent. The word _bank_ could mean a river edge or a financial institution. To handle this ambiguity, we must upgrade our static vectors with the language of chance. This leaves us with our next challenge: **Probability & Statistics**.
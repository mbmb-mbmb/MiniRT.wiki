# Overview

This is a collection of the maths we think we might need for this project. We are following _The Ray Tracer Challenge by Jamis Buck_

# Vector

### Vector Addition: 

$$
\mathbf{a} + \mathbf{b} = 
\begin{pmatrix}
a_x + b_x \\
a_y + b_y \\
a_z + b_z
\end{pmatrix}
$$

`vec_a + vec_b = (a.x + b.x, a.y + ...)`

### Vector Negative: 
`-x, -y, -z, -w`

### Vector Magnitude (length):

$$
|\mathbf{v}| = \sqrt{v_x^2 + v_y^2 + v_z^2}
$$


`sqrt(x^2 + y^2 + z^2)`

### Vector Normalisation:
_"Normalising makes your vector exactly one unit long — same direction, fixed length"_

$$
\hat{\mathbf{v}} = \frac{\mathbf{v}}{|\mathbf{v}|} = 
\begin{pmatrix}
\dfrac{v_x}{|\mathbf{v}|} \\
\dfrac{v_y}{|\mathbf{v}|} \\
\dfrac{v_z}{|\mathbf{v}|}
\end{pmatrix}
$$

`(v.x / magnitude(v), v.y / magnitude(v) ... )`

### Vector Dot product:
_"Where are the vectors pointing in relation to each other"_

$$
\mathbf{a} \cdot \mathbf{b} = a_x b_x + a_y b_y + a_z b_z
$$

`(a.x * b.x + a.y * b.y + ...)` 

with normalised vectors

`dot_p == 1` identical vectors

`dot_p == -1` vectors pointing to opposite directions

`dot_p = 0` perpendicular vectors

### Vector cross product:

_"a new vector perpendicular to the originals"_

$$
\mathbf{a} \times \mathbf{b} =
\begin{pmatrix}
a_y b_z - a_z b_y \\
a_z b_x - a_x b_z \\
a_x b_y - a_y b_x
\end{pmatrix}
$$

```
(a.y * b.z - a.z * b.y, 
 a.z * b.x - a.x * b.z,
 a.x * b.y - a.y * b.x)
```



# Matrix

In this project we expect to work with square matrixes (nrows = ncols) most of the time. That means all the examples here apply to that kind of matrix if not noted otherwise.

### Generating a matrix: 
`<type> matrix[nrows][ncols]`

### Do something to a matrix:
```
while(row < nrows)
{
   col = 0;
   while(col < ncols)
   {
      M[row][col] = do_something_here;
      col++;
   }
   row++;
}
```

### Matrix multiplication:

_"a grid of dot products"_

$$
M_{ij} = \sum_k A_{ik} B_{kj}
$$

```
while(row < nrows)
{
   col = 0;
   while(col < ncols)
   {
       M[row][col] = dot_product(A_row[row], B_col[col]);
       col++;
   }
   row++;
}
```
### Identity Matrix:

_"ones on the diagonal. Zeros everywhere else"_

$$
\begin{bmatrix}
1 & 0 & 0 & \cdots & 0 \\
0 & 1 & 0 & \cdots & 0 \\
0 & 0 & 1 & \cdots & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots \\
0 & 0 & 0 & \cdots & 1
\end{bmatrix}
$$

```
while(row < nrows)
{
   col = 0;
   while(col < ncols)
   {
      if (row == col)
          M[row][col] = 1;
      else
          M[row][col] = 0;
      col++;
   }
   row++;
}
```

### Matrix Transpose:

_"Rows to columns, columns to rows"_

$$
(A^T)_{ij} = A_{ji}
$$

```
while(row < nrows)
{
   col = 0;
   while(col < ncols)
   {
      temp = M[row][col];
      M[row][col] = M[col][row];
      M[col][row] = temp; 
      col++;
   }
   row++;
}
```
## Matrix inversion

we start to build up to matrix inversion from here. 

[A clear explanation for determinant of a matrix](https://www.mathsisfun.com/algebra/matrix-determinant.html)

### determinant of 2x2 matrix

$$
\begin{bmatrix}
a & b \\
c & d \\ 
\end{bmatrix}
\mathbf = {ad} - {bc} 
$$

```
M[0][0] * M[1][1] - M[0][1] * M[1][0]
```

### submatrix

_"a matrix minus one row and one column"_

5x5->4x4, 4x4->3x3 ...

```
submatrix(M_in, row, col)
{
    M.remove_row(row);
    M.remove_col(col);
}
``` 

### Minor of a 3x3 matrix

_"Determinant of a submatrix"_

```
minor(A, row, col)
{
    B = submatrix(A, row, col);
    return determinant(B);
}
```

### Matrix cofactor

```
cofactor(M, row, col)
{
    
}
```

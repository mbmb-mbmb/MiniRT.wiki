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
`-x, -y, -z`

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

In this project we expect to work with square matrices (nrows = ncols) most of the time. That means all the examples here apply to that kind of matrix if not noted otherwise.

### Generating a matrix: 
`<type> matrix[nrows][ncols]`

### Do something to a matrix:
```
while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
      M[i][j] = do_something_here;
      j++;
   }
   i++;
}
```

### Matrix multiplication:

_"a grid of dot products"_

$$
M_{ij} = \sum_k A_{ik} B_{kj}
$$

```
while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
       M[i][j] = dot_product(A_row[i], B_col[j]);
       j++;
   }
   i++;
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
while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
      if (i == j)
          M[i][j] = 1;
      else
          M[i][j] = 0;
      j++;
   }
   i++;
}
```

### Matrix Transpose:

_"Rows to columns, columns to rows"_

$$
(A^T)_{ij} = A_{ji}
$$

```
while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
      temp = M[i][j];
      M[i][j] = M[j][i];
      M[j][i] = temp; 
      j++;
   }
   i++;
}
```
## Matrix inversion

we start to build up to matrix inversion from here. 

[A clear explanation for determinant of a matrix](https://www.mathsisfun.com/algebra/matrix-determinant.html)

### determinant of 2x2 matrix:

$$
\begin{bmatrix}
a & b \\
c & d \\ 
\end{bmatrix}
\mathbf = {ad} - {bc} 
$$

```
determinant2x2(M) = M[0][0] * M[1][1] - M[0][1] * M[1][0]
```

### submatrix:

_"a matrix minus one row and one column. 5x5->4x4, 4x4->3x3 ..."_

```
submatrix(M, i, j)
{
    M.remove_row(i);
    M.remove_col(j);
}
``` 

### Minor of a 3x3 matrix:

_"Determinant of a submatrix"_

```
minor(A, i, j)
{
    B = submatrix(A, i, j);
    return determinant2x2(B);
}
```

### Matrix cofactor:

_"A number obtained when the minor M_ij of the element a_ij is multiplied by the (-1)^i+j."_

_"Now we can compute the determinant of a larger matrix. And adjugate and inverse."_

$$
\mathbf{C_ij} = (-1)^{i+j} \times det(M_{ij})
$$

```
single_cofactor(M, i, j)
{
    M_sub = submatrix(M. i, j):
    minor = determinant2x2(M_sub);
    sign = if (i + j % 2 == 0) true +1 false -1;
    C = minor * sign;
}
```
### cofactor matrix:
```
while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
       M_out[i][j] = single_cofactor(M, i, j);
       j++;
   }
   i++;
}
```

### determinant of any dimension:

_"we go from larger dimensions to 2x2 matrix and solve determinant of that. Repeat to all cells."_

```
determinant(M, dim)
{
    if dim == 1
        return M[0][0];
    if dim == 2
        return M[0][0] * M[1][1] - M[0][1] * M[1][0];

    while (j < dim)
    {
        M_sub = submatrix(M, i, j);
        minor = determinant(M_sub, dim - 1);
        sign = if ((i + j) % 2 == 0) true +1 false -1;
        det += sign * M[i][j] * minor;
        j++;
    }
    return det;
}

```

### is matrix invertible:
```
if (determinant(M) != 0) then M is invertible;
```

### matrix inversion:

steps:

is_invertible(M_in);

C = cofactor_matrix(M_in);

T = transpose(C);

D = determinant(M_in);

M_out = T / D;

```

if (determinant(M) == 0) fail;

while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
      c = cofactor(M_in, i, j);
      M_out[j][i] = c / determinant(M_in);
      j++;
   }
   i++;
}
```
_“if you multiply some matrix A by another matrix B, producing C, you can multiply C by the inverse of B to get A again.”_

# Matrix Transformations

### Translation:

$$
\begin{bmatrix}
1 & 0 & 0 & x \\
0 & 1 & 0 & y \\
0 & 0 & 1 & z \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

```
translation(x, y, z)
{
    M = identity_matrix(4);
    M[0][3] = x;
    M[1][3] = y;
    M[2][3] = z;
    return M;
}
```

### Scaling:

$$
\begin{bmatrix}
x & 0 & 0 & 0 \\
0 & y & 0 & 0 \\
0 & 0 & z & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

```
scaling(x, y, z)
{
    M = identity_matrix(4);
    M[0][0] = x;
    M[1][1] = y;
    M[2][2] = z;
    return M;   
}
```

### Rotation:


One rotation is $$360^\circ\$$ or $$2\pi\$$ radians.

$$\{radians}(deg) = \frac{deg}{180} \pi$$

And we need one matrix per dimension. And the multiplications are NOT commutative.


$$
R_x(r) = 
\begin{bmatrix}
1 & 0 & 0 & 0 \\
0 & cos r & -sin r & 0 \\
0 & sin r & cos r & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_y(r) = 
\begin{bmatrix}
cos r & 0 & sin r & 0 \\
0 & 1 & 0 & 0 \\
-sin r & 0 & cos r & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R_z(r) = 
\begin{bmatrix}
cos r & -sin r & 0 & 0 \\
sin r & cos r & 0 & 0 \\
0 & 0 & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

$$
R = Rz * Ry * Rx;
$$

```
rotate(M_in, x, y, z)
{
    Mx = identity_matrix(4);
    Mx[1][1] = cos(x);
    Mx[2][1] = -sin(x);
    Mx[1][2] = sin(x);    
    Mx[2][2] = cos(x);

    My = identity_matrix(4);
    My[0][0] = cos(y);
    My[0][2] = sin(y);
    My[2][0] = -sin(y);    
    My[2][2] = cos(y);

    Mz = identity_matrix(4);
    Mz[0][0] = cos(z);
    Mz[0][1] = -sin(z);
    Mz[1][0] = sin(z);    
    Mz[1][1] = cos(z);

    M_xyz = matrix_mult(Mz, matrix_mult(My, Mx));
    M_out = matrix_mult(M_in, M_xyz)
}
```

### Skew (shearing)

_"Changing a value of a component in relation to other values"_

$$
Skew(x_y, x_z, u_x, y_z, z_x, z_y) = 
\begin{bmatrix}
1  & x_y & x_z & 0 \\
y_x & 1 & y_z & 0 \\
z_x & z_y & 1 & 0 \\
0 & 0 & 0 & 1 \\
\end{bmatrix}
$$

```
skew(M, xy, xz, yx, yz, zx, zy)
{
    S = identity_matrix(4);
    S[0][1] = xy;
    S[0][2] = xz;
    S[1][0] = yx;
    S[1][2] = yz;
    S[2][0] = zx;
    S[2][1] = zy;
    return matrix_mult(M, S);   
}
```

# Ray and sphere intersection

```
ray = origin(point_xyz), direction(vector_xyz);
```

_“Move along the ray by a chosen distance.”_

```
position(ray, dist)
{
    vector_add(origin, direction) * dist;
}
```
### Discriminant:

_“A collision detector for rays and objects.”_

```
ray_sphere_discriminant(ray, sphere)
{
    offset = ray.origin - sphere.center;
    a = dot(ray.direction, ray.direction);
    b = 2 * dot(ray.direction, offset);
    c = dot(offset, offset) - sphere.radius^2;
    return b^2 - 4 * a * c;
}

if (ray_sphere_discriminant < 0) no intersections;
if (ray_sphere_discriminant == 0) tangent;
```
Intersections (points on the ray-vector) in increasing order, first non-negative being a 'hit' - pretty much the one we are interested in:
```
intesections[0] = (-b - sqrt(ray_sphere_discriminant)) / (2 * a), object.SPHERE;
intesections[1] = (-b + sqrt(ray_sphere_discriminant)) / (2 * a), object.SPHERE;
```

### transforming rays and spheres 

_“Transform both origin and direction — origin gets translation, direction doesn’t. One gets moved, one rotated.”_

```
transform(ray, M)
{
    ray_out.origin = mult_matrix(M, ray.origin);
    ray_out.direction = mult_matrix(M, ray.direction);
    return (ray_out);
}
```
# Overview

This is a collection of the maths we think we might need for this project. We are following _The Ray Tracer Challenge by Jamis Buck_

# Vector

### Vector Addition

$$
\mathbf{a} + \mathbf{b} = 
\begin{pmatrix}
a_x + b_x \\
a_y + b_y \\
a_z + b_z
\end{pmatrix}
$$

`vec_a + vec_b = (a.x + b.x, a.y + ...)`

### Vector Negative
`-v.x, -v.y, -v.z`

### Vector Magnitude (length)

$$
|\mathbf{v}| = \sqrt{v_x^2 + v_y^2 + v_z^2}
$$


`sqrt(v.x^2 + v.y^2 + v.z^2)`

### Vector Normalisation
_"Normalising makes your vector exactly one unit long — same direction, fixed length"_\

_When we are only interested in the directions of vectors ex. normals. If we do not normalize normals, massive surfaces would be brighter after doing the ray casting math for colors_

$$
\hat{\mathbf{v}} = \frac{\mathbf{v}}{|\mathbf{v}|} = 
\begin{pmatrix}
\dfrac{v_x}{|\mathbf{v}|} \\
\dfrac{v_y}{|\mathbf{v}|} \\
\dfrac{v_z}{|\mathbf{v}|}
\end{pmatrix}
$$

`(v.x / magnitude(v), v.y / magnitude(v) ... )`

### Vector Dot product
_"Where are the vectors pointing in relation to each other"_

_Imagine a ray has been cast from the camera to a surface point. That point is now the reference to a specific single pixel on the screen. To get the brightness of that point, we need to calculate the relationship/alignment/directional similarity of the normal of the surface that the point belongs to, and the light sources light vector. This is where we use dot product(with normalized normal and light source ray, because we only care about the angles, not magnitudes)_

$$
\mathbf{a} \cdot \mathbf{b} = a_x b_x + a_y b_y + a_z b_z
$$

`(a.x * b.x + a.y * b.y + ...)` 

with normalised vectors

`dot_p == 1` identical vectors

`dot_p == -1` vectors pointing to opposite directions

`dot_p = 0` perpendicular vectors

### Vector cross product

_"a new vector perpendicular to the originals"_

_Imagine a surface. That surface needs a normal vector for all the other ray casting math we do. That is the cross product after it has been normalized_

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

In this project we expect to work with square matrices (nrows = ncols) most of the time. That means all the examples here apply to that kind of matrix.

### Generating a matrix
`<type> matrix[nrows][ncols]`

### Do something to a matrix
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

### Matrix multiplication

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
### Identity Matrix

_"Ones on the diagonal. Zeros everywhere else."_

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

### Matrix Transpose

_"Rows to columns, columns to rows."_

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

### determinant of 2x2 matrix

[A clear explanation for determinant of a matrix](https://www.mathsisfun.com/algebra/matrix-determinant.html)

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

### submatrix

_"a matrix minus one row and one column. 5x5->4x4, 4x4->3x3 ..."_

```
submatrix(M, i, j)
{
    M.remove_row(i);
    M.remove_col(j);
}
``` 

### Minor of a 3x3 matrix

_"Determinant of a submatrix"_

```
minor(A, i, j)
{
    B = submatrix(A, i, j);
    return determinant2x2(B);
}
```

### Matrix cofactor

_"A number obtained when the minor_ $M_{ij}$ _of the element_ $a_{ij}$ _is multiplied by_ $(-1)^{i+j}$ _."_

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
### cofactor matrix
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

### determinant of any dimension

_"we go from larger dimensions to 2x2 matrix and solve determinant of that. Repeat to all cells."_

```
determinant(M, dim)
{
    if dim == 1
        return M[0][0];
    if dim == 2
        return M[0][0] * M[1][1] - M[0][1] * M[1][0];

    while (col < dim)
    {
        M_sub = submatrix(M, 0, col, dim - 1);
        sign = if ((0 + col) % 2 == 0) true +1 false -1;
        det_temp = determinant(M_sub, din - 1);
        det += sign * M[0][col] * det_temp;
        col++;
    }
    return det;
}

```

### is matrix invertible
```
if (determinant(M) != 0) then M is invertible;
```

### matrix inversion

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

### Translation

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

### Scaling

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

### Rotation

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
### Discriminant

_“A collision detector for rays and objects.”_

$$
\Delta = b^2 -4ac
$$

```
ray_sphere_discriminant(ray, sphere)
{
    oc = ray.origin - sphere.center;
    a = dot(ray.direction, ray.direction);
    b = 2 * dot(ray.direction, oc);
    c = dot(oc, oc) - sphere.radius^2;
    return b^2 - 4 * a * c;
}
if (ray_sphere_discriminant < 0) no intersections;
if (ray_sphere_discriminant == 0) tangent;
```

### intersect

_"Intersections (points on the ray-vector) in increasing order."_

First line in the pseudocode transforms from _world space (scene)_ to _object space (local space)_. From here we stay in the object space.

```
intersect(shape, ray)
{
    ray_local = transform(ray, shape.inverse);
    disc = ray_sphere_discriminant(ray_local, shape.canonical);
    oc = subtract_tuple(ray_local.origin, shape.canonical.center);
    a = dot_product(ray_local.direction, ray_local.direction);
    b = 2 * dot_product(ray_local.direction, oc);
    
    intersections[0] = (-b - sqrt(disc)) / (2 * a);
    intersections[1] = (-b + sqrt(disc)) / (2 * a);
    
    return intersections;
}

```

### hit

_"The first non-negative intersection is the 'hit' - pretty much the one we are interested in most cases."_ 

```
hit(intersections)
{
    while (intersections[i])
    {
        if (intersections[i] > 0)
            hit = intersection[i];
    }
}
```


### A Note About Coordinate Spaces

In this project, we operate in three distinct coordinate spaces:
* **Object space** – each 3D object’s local coordinate system
* **World space** – the global scene where all objects are placed relative to each other
* **Canvas space** – the 2D projection plane (e.g., the rendered image or viewport)
* **View plane space** – 2D continuous plane in world space where rays intersect before intersecting objects

**Placing Objects in the Scene**

Imagine a scene containing a sphere on the left and a cone on the right. To position them in world space, we apply transformations:
* for the sphere apply a translation of (-5, 0, 0) to move it 5 units left of the world origin _"from object space to world space"_.
* for cone apply a translation of (5, 0, 0) to move it 5 units right of the world origin.

In **object space**, each object is still centered around their respective origins (0, 0, 0). We can perform operations like scaling or rotation there before applying transformations to move them into world space.

**Projecting the Scene to the Canvas**

To render the scene, we cast rays from the camera through each pixel on the canvas and test for intersections with objects. We do parts of that operation in all four domains. The process can be broken down into three main steps:


**0. Generate rays from canvas pixels through the view plane**
* Start with discrete pixel coordinates on the canvas.
* Map each pixel to a continuous point on the view plane in world space. The view plane is a 2D plane positioned at a fixed distance in front of the camera.
* Compute the direction vector of the ray originating at the camera position and passing through the mapped point on the view plane. Normalize this direction.

**1. Transform the ray into object space**
* The ray is defined in world space (from the camera through a canvas pixel).
* Each object has a transformation matrix (translation, rotation, scaling) that places it in world space.
* Apply the inverse of that matrix to transform the ray into the object’s local coordinate system. _"Instead of transforming the object, we transform the ray."_

**2. Perform the intersection test in object space**
* Intersection math is simpler when objects are in their _canonical form_ (the simplest standard form. Usually 0, 0, 0).
* Compute the intersection of the transformed ray with the local geometry.
* This yields intersection distances (t values) in object space.

**3. Transform intersection points back to world space (if needed)**
* If world-space positions are required (for lighting, shadows, or shading), use the object’s transformation matrix to map intersection points back to world space.
* If you only need the t values (e.g., to find the closest hit), you can skip this step.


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

### Projecting a sphere to a rectangular canvas

_"We use the wall to aim the rays and map the result to canvas."_

For each canvas (the output image) pixel (x, y)
* Compute corresponding point on the wall in world space
* Cast ray from camera through that wall point
* If ray hits objects assign color
* Write color to canvas pixel (x, y)

```
pixel_size = wall_size / canvas_pixels;
half = wall_size / 2;
canvas_y = 0;

while (canvas_y < canvas_size)
{
    world_y = half - pixel_size * canvas_y;
    canvas_x = 0;
    while (canvas_x < canvas_size)
    {
        world_x = -half + pixel_size * canvas_x;
        point_on_wall = point(world_x, world_y, dist_cam_wall);
        ray_dir = normalize(subtract_tuple(point_on_wall, camera.location));
        intersections = intersect(shape, ray(camera.location, ray_dir));
        if (hit(intersections))
            write_pixel(canvas_x, canvas_y, red);
        else
            write_pixel(canvas_x, canvas_y, black);
        canvas_x++;
    }
    canvas_y++;
}
```



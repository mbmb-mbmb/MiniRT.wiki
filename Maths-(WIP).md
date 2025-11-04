This is a collection of the maths we think we might need for this project.

### Vector

**Addition:** `vec_a + vec_b = (x.a + x.b, y.a + y.b, z.a + z.b, w.a + w.b)`

**Negative:** `-x, -y, -z, -w`

**Magnitude:** `sqrt(x^2, y^2, z^2)`

**Normalisation:** `(v.x / magnitude(v), v.y / magnitude(v) ... )`

**Dot product:**

_"Where are the vectors pointing in relation to each other"_

`(a.x * b.x + a.y * b.y + ...)` 

with normalised vectors

`dot_p == 1` identical vectors

`dot_p == -1` vectors pointing to opposite directions

`dot_p = 0` perpendicular vectors

**cross product:** 

_"a new vector perpendicular to the originals"_
```
(a.y * b.z - a.z * b.y, 
 a.z * b.x - a.x * b.z,
 a.x * b.y - a.y * b.x)
```



### Matrix

**Generating a matrix:** `<type> mat[nrows][ncols]`

**Do something to a matrix:**
```
while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
      M[i][j] = do_something_here;
      ++j;
   }
   i++;
}
```

**Matrix multiplication:**

_"a grid of dot products"_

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
**identity matrix:**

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
      ++j;
   }
   i++;
}
```

**Transposing matrices:**

_"Rows to columns, columns to rows"_

```
while(i < nrows)
{
   j = 0;
   while(j < ncols)
   {
      temp = M[i][j];
      M[i][j] = M[j][i];
      M[j][i] = temp; 
      ++j;
   }
   i++;
}
```

***Inverting Matrices***

## Main Program (main.c)
- `void print_matrix` - Debug function to print matrices
- `void print_tuple` - Debug function to print tuples
- `void resize_callback` - Window resize callback handler
- `int main` - Program entry point

## Camera Functions (camera.c)
- `t_mat build_orientation_from_view` - Build camera orientation matrix from view parameters
- `t_mat view_transform` - Create view transformation matrix
- `t_tuple compute_pixel_on_canvas` - Compute pixel position on canvas
- `t_ray ray_for_pixel` - Generate ray for a specific pixel

## Color Functions (color.c)
- `uint32_t pack_rgba` - Pack RGBA values into uint32
- `uint32_t tuple_to_rgba` - Convert tuple to RGBA format
- `t_tuple create_color` - Create color tuple from RGB values

## Intersection Functions

### intersect_plane.c
- `t_intersection_list intersect_plane` - Calculate ray-plane intersections

### intersect_sphere.c
- `t_intersection_list intersect_sphere` - Calculate ray-sphere intersections

### intersect_world.c
- `void append_intersections` - Append intersection lists
- `void tag_intersections` - Tag intersections with object references
- `t_intersection_list intersect_world` - Calculate all world intersections
- `t_intersection *hit` - Find the closest valid hit

## Lighting Functions

### lighting.c
- `t_tuple reflect` - Calculate reflection vector
- `t_shader_computations prepare_shading_computitions` - Prepare shading computation data
- `t_tuple lighting` - Main lighting calculation function

### lighting_components.c
- `t_tuple calculate_ambient` - Calculate ambient lighting component
- `bool is_light_behind_surface` - Check if light is behind surface
- `t_tuple calculate_diffuse` - Calculate diffuse lighting component
- `t_tuple calculate_specular` - Calculate specular lighting component
- `t_tuple calc_light_direction` - Calculate light direction vector


## Matrix Functions

### mat_core.c
- `int get_matrix_dim` - Get matrix dimensions
- `t_tuple row` - Extract matrix row as tuple
- `t_tuple col` - Extract matrix column as tuple
- `t_mat create_identity_matrix` - Create identity matrix

### mat_creation.c
- `bool matrices_are_equal` - Compare two matrices for equality
- `t_mat create_matrix_2` - Create 2x2 matrix
- `t_mat create_matrix_3` - Create 3x3 matrix

### mat_inverse.c
- `t_mat submatrix` - Extract submatrix (used for determinant calculation)
- `float determinant` - Calculate matrix determinant
- `float cofactor_one_cell` - Calculate cofactor for single matrix cell
- `t_mat invert_matrix` - Calculate matrix inverse

### mat_operations.c
- `t_mat multiply_matrices` - Multiply two matrices
- `t_tuple multiply_matrix_and_tuple` - Multiply matrix by tuple
- `t_mat transpose_matrix` - Transpose matrix
- `void set_matrix_dim` - Set matrix dimension type

## Math Utilities (math_utils.c)
- `float degrees_to_radians` - Convert degrees to radians
- `float radians_to_degrees` - Convert radians to degrees

## Normal Functions (normal.c)
- `t_tuple normal_at` - Calculate normal at point on sphere
- `t_tuple normal_at_plane` - Calculate normal vector for plane

## Parser Functions

### parser_helpers.c
- `int skip_spaces` - Skip whitespace characters
- `int skip_commas` - Skip to next comma
- `int skip_float` - Skip float number in string
- `int skip_to_end` - Skip to end of line
- `int check_extension` - Validate .rt file extension

### parser_utils.c
- `void error_parser` - Handle parser errors
- `int parse_int` - Parse integer with range validation
- `int parse_float` - Parse float with range validation
- `int parse_rgb` - Parse RGB color values (0-255)
- `int parse_xyz` - Parse XYZ coordinate values

### rt_parser.c
- `void rt_parser` - Main scene file parser

## Point/Vector Functions (point_basic.c)
- `t_tuple create_point` - Create point tuple (w=1)
- `t_tuple create_vector` - Create vector tuple (w=0)

## Ray Functions (ray.c)
- `t_ray ray_make` - Create ray from origin and direction
- `t_tuple ray_position` - Calculate position along ray at distance t
- `t_ray ray_transform` - Transform ray by matrix
- `t_ray ray_to_object_space` - Transform ray to object space

## Rendering Functions (render.c)
- `t_tuple color_at` - Calculate color at ray intersection
- `void render` - Main rendering loop

## System Initialization (system_init.c)
- `void init_system` - Initialize system state
- `void camera_transform` - Set up camera transformation
- `void setup_sphere_transform` - Set up sphere transformations
- `void transform_plane` - Set up plane transformations
- `void prepare_scene` - Prepare complete scene for rendering

## Transformation Functions

### transform_basic.c
- `t_mat translation` - Create translation matrix
- `t_mat scaling` - Create scaling matrix
- `t_mat rotation_from_tuple` - Create rotation matrix from euler angles
- `t_mat skew` - Create shearing/skew matrix
- `void set_transform` - Apply transformation to object

### transform_rotate.c
- `t_mat rotate_x` - Create X-axis rotation matrix
- `t_mat rotate_y` - Create Y-axis rotation matrix
- `t_mat rotate_z` - Create Z-axis rotation matrix

## Tuple Utilities (tuple_utils.c)
- `int classify_w` - Classify tuple type by w component
- `int canonical_w` - Get canonical w value for type
- `int add_kind` - Determine result type for addition
- `int sub_kind` - Determine result type for subtraction

## Vector Functions

### vec_arithmetic.c
- `t_tuple add_tuple` - Add two tuples
- `t_tuple subtract_tuple` - Subtract two tuples
- `t_tuple negate_tuple` - Negate tuple
- `t_tuple multiply_tuple` - Multiply tuple by scalar
- `t_tuple divide_tuple` - Divide tuple by scalar

### vec_basic.c
- `bool is_float_zero` - Check if float is approximately zero
- `bool is_float_equal` - Check if two floats are approximately equal
- `bool is_tuple_equal` - Check if two tuples are equal

### vec_operations.c
- `t_tuple normalize_vector` - Normalize vector to unit length
- `float dot_product_tuple` - Calculate dot product (vector only)
- `float dot_product_tuple_naive` - Calculate dot product (all 4 components)
- `t_tuple cross_product_tuple` - Calculate cross product

### vec_scaling.c
- `t_tuple multiply_tuple_w_tuple` - Component-wise tuple multiplication
- `t_tuple clamp_tuple` - Clamp tuple components to range
- `float magnitude_vector` - Calculate vector magnitude/length

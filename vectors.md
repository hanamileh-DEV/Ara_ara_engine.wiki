# Vectors
This engine comes with a library of three-dimensional vectors. You can add, multiply, subtract and perform other arithmetic operations like with numbers, you can also perform various actions on them, for example, getting length or normalization, as well as multiply them by matrices.

Here is an example of usage:
```lua
-- to create vectors, use function vec3(<x>, <y>, <z>)

-- calling without arguments creates a null vector
local a1 = vec3()
print(a1) -- [0.0; 0.0; 0.0]

-- If only one argument is specified, all three coordinates are equal to the given argument
local a2 = vec3(5)
print(a2) -- [5.0; 5.0; 5.0]

-- If specifying three arguments, the behavior is pretty obvious
local a3 = vec3(4, 3, 0)
print(a3) -- [4.0; 3.0; 0.0]

-- basic arithmetic with vectors:
print(a2 + a3) -- [9.0; 8.0; 5.0]

print(a2 * a3) -- [20.0; 15.0; 0.0]

-- it is also possible to use vectors in functions instead of numbers
print(lerp(a2, a3, 0.5)) -- [4.5; 4.0; 2.5]

-- Vector methods:
print(a3:length()) -- 5.0
print(a3:normalize()) -- [0.8; 0.6; 0.0]
```
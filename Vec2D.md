*** Name	
Vec2D
*** Examples
```ruby
Vec2D v1, v2;

def setup
  noLoop;
  v1 = Vec2D.new(40, 20)
  v2 = Vec2D.new(25, 50) 
end

def draw
  ellipse(v1.x, v1.y, 12, 12)
  ellipse(v2.x, v2.y, 12, 12)
  v2.add(v1)
  ellipse(v2.x, v2.y, 24, 24)
end
```
*** Description	
A class to describe a two or three dimensional vector, specifically a Euclidean (also known as geometric) vector. A vector is an entity that has both magnitude and direction. The datatype, however, stores the components of the vector (x,y for 2D, and x,y,z for 3D). The magnitude and direction can be accessed via the methods mag and heading.

In many of the JRubyArt examples, you will see Vec2D used to describe a position, velocity, or acceleration. For example, if you consider a rectangle moving across the screen, at any given instant it has a position (a vector that points from the origin to its location), a velocity (the rate at which the object's position changes per time unit, expressed as a vector), and acceleration (the rate at which the object's velocity changes per time unit, expressed as a vector). Since vectors represent groupings of values, we cannot simply use traditional addition/multiplication/etc. Instead, we'll need to do some "vector" math, which is made easy by the methods inside the Vec2D class.
*** Fields	
x	The x component of the vector
y	The y component of the vector

*** Methods	
set	Set the components of the vector
random2D	Make a new 2D unit vector with a random direction.
random3D	Make a new 3D unit vector with a random direction.
fromAngle	Make a new 2D unit vector from an angle
get	Get a copy of the vector
mag	Calculate the magnitude of the vector
magSq	Calculate the magnitude of the vector, squared
add	Adds x, y, and z components to a vector, one vector to another, or two independent vectors
sub	Subtract x, y, and z components from a vector, one vector from another, or two independent vectors
mult	Multiply a vector by a scalar
div	Divide a vector by a scalar
dist	Calculate the distance between two points
dot	Calculate the dot product of two vectors
cross	Calculate and return the cross product
normalize	Normalize the vector to a length of 1
limit	Limit the magnitude of the vector
setMag	Set the magnitude of the vector
heading	Calculate the angle of rotation for this vector
rotate	Rotate the vector by an angle 
lerp	Linear interpolate the vector to another vector
angle_between	Calculate and return the angle between two vectors
to_a	Returns a representation of the vector as an array of Float
*** Constructor	

def initialize(x = 0, y = 0)
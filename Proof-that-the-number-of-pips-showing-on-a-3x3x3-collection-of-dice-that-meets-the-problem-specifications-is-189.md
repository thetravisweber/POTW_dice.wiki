TODO: rewrite this to be a decent proof


Consider a "row" or "column" (3x1x1) of dice that meets the problem specifications. That is, that each pair of touching faces has an equal number of pips.

![frame-000648](https://user-images.githubusercontent.com/30611278/140562888-9f59b5f1-24c3-45ee-b0eb-ae9ae2682c26.png)

Consider the middle die in this row. Since the 2 sides of this middle die that are touching the other 2 die are on opposite sides, then their sum must be 7, and they must not be the same. If we call one of these sides side A and the other side B, then we can say the following:

**A + B = 7**
**A ≠ B**

Consider the die that is touching side A. The side of this die that is touching side A will also have A number of pips. Since opposite sides of a die always add up to 7, the opposite side of this die will always have **7 - A** pips. This is the face that will be shown on the end of the row.\
Consider the die that is touching side B. The side of this die that is touching side B will also have B number of pips. Since opposite sides of a die always add up to 7, the opposite side of this die will always have **7 - B** pips. This is the face that will be shown on the end of the row.\

Thus our total number of pips shown at the ends of each row that meet the problem specifications will be:

**7 - B + 7 - A**

substituting in B = 7 - A we get:

**7 - (7 - A) + 7 - A**
**= 7 - 7 + 7 + A - A**
**= 7**

Thus, we can guarantee that all opposite ends of rows or columns of a 3 by 3 by 3 cube that meet the problem specifications add up to 7. Thus the number of pips on the outside is:

**surface area / 2 * 7**

for a 3x3x3 cube, the surface area is 3x3x6 = **54**, so we get:

**54 / 2 * 7 = 189**

This same logic can allow us to predict the number of pips on the surface of all "odd" dimensioned dice collections (ie 5x5x5, 7x7x7) if they exist. Just use the formula `surface area / 2 * 7`. However, I do not have proof that there can be a configuration of 5x5x5 or 7x7x7 etc that will meet the problem specifications. 
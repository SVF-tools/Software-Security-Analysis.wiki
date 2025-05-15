### launch.json
You can open `Lab2.ipynb` as shown in the image below. For more details, see [Configuration & Debugging](Lab-Exercise-1-Python#configuration--debugging).

[[https://github.com/MingxiuWang/Software-Security-Analysis/blob/slides/images/Jupyter-Lab2.png|width=800px]]

##  Debugging
If you try to check the value of z3Expr, you can use `str()` to see the value. For example,

```
z3_mgr = Z3Mgr(1000)
x = z3_mgr.get_z3_expr('x')
y = z3_mgr.get_z3_expr('y')
formula = x > y
str(formula)

```
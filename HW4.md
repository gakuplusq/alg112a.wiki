# 求解方程式 x^2 - 3x + 1 = 0
使用chatGPT協助編寫 看懂並做小修正
### 暴力解
```py
def solve_quadratic(a, b, c):
    solutions = []
    
    for x in range(-1000, 1001):  # 假設 x 在 -1000 到 1000 之間
        if a*x**2 + b*x + c == 0:
            solutions.append(x)
    
    return solutions

# 方程式的係數
a = 1
b = -3
c = 1

# 解方程式
result = solve_quadratic(a, b, c)

# 輸出結果
print("方程式的解:", result)
```
### 迭代法
* 二分法迭代式
```py
def f(x):
    return x**2 - 3*x + 1

def bisection_method(a, b, tolerance=1e-6, max_iterations=100):
    if f(a) * f(b) > 0:
        print("The bisection method cannot guarantee convergence with the given initial interval.")
        return None
    
    iterations = 0
    
    while (b - a) / 2 > tolerance and iterations < max_iterations:
        c = (a + b) / 2
        if f(c) == 0:
            return c
        elif f(c) * f(a) < 0:
            b = c
        else:
            a = c
        iterations += 1
    
    return (a + b) / 2

# 初始猜測區間
a = 0.0
b = 2.0

# 使用二分法解方程
result = bisection_method(a, b)

# 輸出結果
if result is not None:
    print("方程式的解:", result)

```
* 牛頓迭代法
```py
def f(x):
    return x**2 - 3*x + 1

def df(x):
    return 2*x - 3

def newton_method(initial_guess, tolerance=1e-6, max_iterations=100):
    x = initial_guess
    iterations = 0
    
    while abs(f(x)) > tolerance and iterations < max_iterations:
        x = x - f(x) / df(x)
        iterations += 1
    
    if abs(f(x)) <= tolerance:
        return x
    else:
        print("Newton's method did not converge within the specified iterations.")
        return None

# 初始猜測值
initial_guess = 1.0

# 使用牛頓法解方程
result = newton_method(initial_guess)

# 輸出結果
if result is not None:
    print("方程式的解:", result)
```
* 定點迭代法迭代式
```py
def f(x):
    return x**2 - 3*x + 1

def g(x):
    # 選擇適當的 g(x)，例如 g(x) = x - f(x)
    return x - f(x)

def fixed_point_iteration(initial_guess, tolerance=1e-6, max_iterations=100):
    x = initial_guess
    iterations = 0
    
    while abs(f(x)) > tolerance and iterations < max_iterations:
        x = g(x)
        iterations += 1
    
    if abs(f(x)) <= tolerance:
        return x
    else:
        print("Fixed-point iteration did not converge within the specified iterations.")
        return None

# 初始猜測值
initial_guess = 1.0

# 使用定點迭代法解方程
result = fixed_point_iteration(initial_guess)

# 輸出結果
if result is not None:
    print("方程式的解:", result)
```
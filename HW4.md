# 求解方程式 x^2 - 3x + 1 = 0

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
* 牛頓迭代法
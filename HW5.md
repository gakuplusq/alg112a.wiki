# 請寫一個爬山演算法程式可以找任何向量函數的山頂 
 使用chatGPT協助編寫 看懂並做小修正
* 爬山演算法（Hill Climbing Algorithm）是一種優化算法，它試圖找到一個局部最大值（或最小值）的解。
```py
import numpy as np

def objective_function(x):
    # 這是一個示例的目標函數，你可以替換成你的函數
    return -np.sum(x**2)

def hill_climbing(initial_solution, step_size, num_iterations):
    current_solution = initial_solution.copy()
    
    for i in range(num_iterations):
        # 計算當前解的目標值
        current_value = objective_function(current_solution)
        
        # 生成新的解
        new_solution = current_solution + np.random.uniform(-step_size, step_size, size=len(initial_solution))
        
        # 計算新解的目標值
        new_value = objective_function(new_solution)
        
        # 比較新解和當前解的目標值，選擇較好的作為下一步的解
        if new_value > current_value:
            current_solution = new_solution
    
    return current_solution, objective_function(current_solution)

# 初始解
initial_solution = np.random.uniform(-10, 10, size=3)

# 設定步長和迭代次數
step_size = 0.1
num_iterations = 1000

# 使用爬山演算法找到山頂
final_solution, max_value = hill_climbing(initial_solution, step_size, num_iterations)

print("最終解:", final_solution)
print("最大值:", max_value)
```

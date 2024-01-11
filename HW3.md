# 請寫出可以列舉所有排列的程式 
使用chatGPT協助編寫 看懂並做小修正
* _permutations
```py
def permutations(arr):
    result = []
    _permutations(arr, 0, len(arr) - 1, result)
    return result

def _permutations(arr, start, end, result):
    if start == end:
        result.append(arr.copy())
    else:
        for i in range(start, end + 1):
            arr[start], arr[i] = arr[i], arr[start]
            _permutations(arr, start + 1, end, result)
            arr[start], arr[i] = arr[i], arr[start]  # 回復原始狀態

# 測試
input_array = [1, 2, 3]
result_permutations = permutations(input_array)
print(result_permutations)
```
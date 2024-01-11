# 使用深度優先搜尋法，來解決八皇后問題
* 此程式碼是由chatGPT生成，看懂了但沒有更改
```py
def is_safe(board, row, col, n):
    # 檢查同一列是否有皇后
    for i in range(row):
        if board[i][col] == 1:
            return False

    # 檢查左上到右下的對角線是否有皇后
    for i, j in zip(range(row, -1, -1), range(col, -1, -1)):
        if board[i][j] == 1:
            return False

    # 檢查左下到右上的對角線是否有皇后
    for i, j in zip(range(row, -1, -1), range(col, n)):
        if board[i][j] == 1:
            return False

    return True

def solve_n_queens_util(board, row, n):
    if row == n:
        # 打印或存儲結果
        print(board)
        return True

    for col in range(n):
        if is_safe(board, row, col, n):
            # 放置皇后
            board[row][col] = 1

            # 遞歸解決下一行
            if solve_n_queens_util(board, row + 1, n):
                return True

            # 如果在下一行找不到合適的位置，回溯
            board[row][col] = 0

    return False

def solve_n_queens(n):
    board = [[0 for _ in range(n)] for _ in range(n)]
    if not solve_n_queens_util(board, 0, n):
        print("No solution exists.")

# 調用解決函數
solve_n_queens(8)

```
這個程式碼使用深度優先搜索來嘗試在每一行放置一個皇后，同時檢查是否滿足八皇后問題的規則。如果找到解，則會打印出結果。
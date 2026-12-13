**规则**

CubeMX 重新生成代码时，只保留 `USER CODE BEGIN` 和 `USER CODE END` 成对注释之间的内容，其他位置全部重写。

`while` 循环里有两个安全的位置：

```
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    你的代码写在这里           // 安全位置 1

    /* USER CODE END WHILE */

    你的代码不能写在这里       // 不受保护，重新生成后会消失

    /* USER CODE BEGIN 3 */
    你的代码也可以写在这里     // 安全位置 2
  }
  /* USER CODE END 3 */
```
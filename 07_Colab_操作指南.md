# Google Colab 操作指南（考试实用版）

这份指南只讲考试时真正需要操作的内容。Colab 是浏览器中的 Notebook 环境，代码在 Google 云端运行，不是在实验室电脑本地运行。

## 1. Notebook、Cell、文件分别是什么？

- **Notebook（笔记本）**：整个作业文件，扩展名通常是 `.ipynb`。可以理解为一份包含代码、文字和运行结果的实验记录。
- **Code Cell（代码单元格）**：Notebook 里的一块 Python 代码。点击左侧 ▶ 运行。
- **Text Cell（文字单元格）**：用于标题、说明、公式和实验结论，不执行 Python。
- **运行时（Runtime）**：真正执行代码的云端 Python 环境。变量、已导入的库和临时文件都存在于当前运行时中。

所以：**你不是在提交某一个 Cell，而是在提交整个 Notebook。**

## 2. 常用界面操作

| 操作 | 怎么做 |
|---|---|
| 新增代码 Cell | 点击顶部「+ 代码」 |
| 新增文字 Cell | 点击顶部「+ 文本」 |
| 运行当前 Cell | 点击左侧 ▶，或按 Ctrl+Enter |
| 运行并跳到下一个 Cell | Shift+Enter |
| 运行全部 Cell | 点击「全部运行」 |
| 移动 Cell | 选中后用工具栏上移/下移 |
| 删除 Cell | 选中 Cell，点击更多选项中的删除 |
| 修改代码 | 点击代码区域直接编辑 |

建议把 Notebook 按顺序组织为：标题与任务说明 → 导入库 → 读取数据 → 数据检查/预处理 → 划分数据 → 训练模型 → 评价与绘图 → 结论。

## 3. 上传 CSV 文件

考试时最简单的方式是从电脑上传文件到当前 Colab 运行时：

在一个 Code Cell 中运行：

```python
from google.colab import files
uploaded = files.upload()
```

点击弹出的文件选择框，选择 CSV。上传后，文件通常位于当前运行时的 `/content/` 目录。

读取 CSV：

```python
import pandas as pd

df = pd.read_csv('/content/your_file.csv')
print(df.head())
print(df.shape)
print(df.info())
print(df.isnull().sum())
```

把 `your_file.csv` 改成实际文件名。也可以用下面的代码查看文件名：

```python
import os
print(os.listdir('/content'))
```

**重要：** `/content/` 是临时运行环境，不是 Google Drive。运行时断开或重置后，上传的文件可能消失；Notebook 保存了，不代表 CSV 也自动保存了。考试时如文件不在，重新上传即可。

## 4. Notebook 保存在哪里？

Colab Notebook 通常保存在你的 Google Drive 中。顶部显示文件名；可以点击文件名重命名。

- 创建的新 Notebook 通常会保存到 Google Drive 的 Colab Notebooks 文件夹。
- 等待顶部保存状态完成；也可以使用「文件 → 保存」。
- 「文件 → 在云端硬盘中保存副本」可创建自己的副本。
- 需要本地备份时，使用「文件 → 下载 → 下载 .ipynb」。

注意区分：
- **Notebook 文件**：保存代码、文字和已保存的输出。
- **运行时文件**：例如 `/content/data.csv`，属于临时环境。
- **Google Drive 文件**：持久存储的文件；若需要在运行时访问，可以选择挂载 Drive，但考试不必为了简单的 CSV 上传而增加这一步。

## 5. CPU / GPU 怎么选？

考试题目如果是普通表格数据、Linear Regression、Random Forest 或小型 MLP，通常先用 CPU 就够了。只有当模型和数据确实需要 GPU 时，再考虑切换。

切换位置通常是「运行时 → 更改运行时类型 → 硬件加速器」。GPU 选项受账号额度、资源可用性和排队情况影响，不保证每次都有。

检查当前设备：

```python
import torch

device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
print('Device:', device)
```

如果输出 `cpu`，代码仍然可以运行，只是训练速度可能不同。使用 PyTorch 时，模型和输入数据都要放到同一个 device 上。

## 6. 为什么有时变量突然不存在？

每个 Cell 的运行结果会保留在当前运行时里，但运行顺序很重要。

例如：
- Cell 1 定义 `df`
- Cell 2 使用 `df`

必须先运行 Cell 1，再运行 Cell 2。如果先运行 Cell 2，可能出现 `NameError`。

如果运行时断开、重启或重置，内存中的变量会清空。此时应从上到下重新运行所有 Cell。考试前可以使用「运行时 → 重新启动会话」，再点「全部运行」，检查 Notebook 是否能从头执行。

## 7. 分享和提交 Notebook

1. 等待 Notebook 保存完成。
2. 点击右上角「共享」。
3. 按老师要求设置访问权限。若老师需要直接查看，确保老师拥有相应访问权限；不要默认私人文件链接对老师可见。
4. 复制 Notebook 链接。
5. 按考试要求同时提交官方 AI 对话分享链接。

**不要只提交某个 Cell 的截图或代码片段。提交的是整个 Notebook 链接。** 老师打开后应能看到完整代码和运行结果。若数据文件不随 Notebook 共享，确保 Notebook 中有清楚的重新上传步骤。

## 8. 考试时最常见的坑

- 上传 CSV 后却用错文件名或路径：先运行 `os.listdir('/content')`。
- 只运行中间 Cell：先确认前面依赖的 Cell 已经运行。
- 运行时重置后变量消失：从上到下重新运行。
- 以为保存 Notebook 就等于保存上传文件：两者不是一回事。
- GPU 不可用就卡住：确认代码支持 CPU，不要把 GPU 当成必需条件。
- 把代码复制到多个 Cell 时漏掉导入或变量定义：按顺序运行并检查。
- 只复制链接但老师打不开：检查分享权限。
- 报告中的数字与 Notebook 输出不一致：以真实运行结果为准。

## 9. 考试前 5 分钟自检

- [ ] 我知道 Notebook 是整个文件，Cell 是其中的一个单元。
- [ ] 我会新增、运行、删除 Code Cell 和 Text Cell。
- [ ] 我会上传 CSV，并用 pandas 读取。
- [ ] 我知道 `/content/` 是临时目录。
- [ ] 我知道运行时重启后需要重新运行代码并可能重新上传文件。
- [ ] 我能检查 CPU/GPU，并接受 CPU 运行。
- [ ] 我会保存 Notebook、设置分享权限并复制链接。
- [ ] 我能从头运行 Notebook，确认代码和输出完整。

## 10. 官方 Colab 参考

- [Colab 欢迎与入门](https://colab.research.google.com/notebooks/welcome.ipynb?hl=zh_cn)
- [Colab 功能概览（Cell、快捷键、保存与共享）](https://colab.research.google.com/notebooks/basic_features_overview.ipynb)
- [官方数据导入与导出示例（上传文件、Drive）](https://colab.research.google.com/notebooks/io.ipynb)

考试期间仍须遵守老师的规定：仅在 Google Colab 编写和运行代码；AI 聊天只使用老师允许的 DeepSeek 或 Doubao；不使用 VPN、AI harness 或远程访问个人电脑。

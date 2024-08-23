## Project Architecture

## Deployment

> **Using [vcpkg](https://github.com/microsoft/vcpkg) for package management is Recommended**
> 
> 部署本项目依赖带有 `FFMPEG` 编译的 `OpenCV`。位于仓库根目录的 [vcpkg.json](https://github.com/deemoe404/rmcv/blob/master/vcpkg.json) 文件指明了所有编译本项目所需的依赖，具体实践可参考微软官方提供的详细说明：[vcpkg with CMake](https://learn.microsoft.com/vcpkg/get_started/get-started)。

## Contribution

> 我们对所有有意愿提供帮助的你表示感谢！但目前由于人手不足，我们仅接受来自项目合作者的代码提交或来自外部的 `issues`。

若您为合作者之一，请在提交修改时遵守以下规范：

1. 由于同时对项目做出修改的合作者数量可能不止一位，通过创建分支来将您的修改与其他合作者隔离开来永远不会显得多余。此外，对于每个新创建的分支，请尽可能保证它们的命名唯一。本仓库推荐的命名方式为 **"branch_type/description"**，例如：

    - 新增功能：**\`feature/end-to-end-model\`**
    - 漏洞修复：**\`fix/#1145\`**
    - 文档调整：**\`docs/short-description\`**

2. 新的分支应该从 `development` 创建，而非 `master`。

在您准备好提交你的代码更改后，一个可供参考的步骤如下：

### `git` Bash

1. Clone the Repository

```bash
git clone https://github.com/deemoe404/rmcv.git
```

2. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

3. Commit & Push Your Changes

```bash
git add .
git commit -m "Add feature to allow ..."

git push origin feature/your-feature-name
```

4. Create a Pull Request (PR) on GitHub

### VS Code

1. Clone the Repository
    - 使用快捷键 **\`Ctrl + Shift + P\`** 打开 command palette（在 macOS 上为 **\`Cmd + Shift + P\`**）
    - 输入命令 `Git: Clone` 并粘贴本仓库的地址 `https://github.com/deemoe404/rmcv.git`

2. Create a Branch
    - 使用快捷键 **\`Ctrl + Shift + G\`** 或在vscode左边活动栏中找到源代码管理
    - 导航至栏源代码管理储存库，选择其中的 **\`master\`** 
    - 选择 **\`Create new branch\`**
    - 输入分支名称，如 `feature/your-feature-name`，然后创建分支。

3. Commit & Push Your Changes
    - 打开源代码管理，导航至更改
    - 选择需要暂存更改的文件
    - 输入提交信息，例如 "Add feature to allow ..."
    - 点击 **`提交`** 旁边的更多操作，选择 **`提交和推送`** 完成上传。

4. Create a Pull Request (PR) on GitHub

### Clion

1. Clone the Repository
    - 在 CLion 窗口中，导航至 **`File`** > **`New Project from Version Control`**。
    - 在新打开的窗口中选择 **`Git`** 并粘贴本仓库的地址 `https://github.com/deemoe404/rmcv.git`。

2. Create a Branch
   - 在 CLion 中，导航至 **`Git`** > **`Branches`**。
   - 点击 **`New Branch`**。
   - 输入分支名称，如 `feature/your-feature-name`，然后创建分支。

3. Commit & Push Your Changes
   - 导航至 **`Git`** > **`Commit...`**。
   - 选择你要提交的更改。
   - 输入提交信息，例如 "Add feature to allow ..."。
   - 点击 **`Commit`** 按钮完成提交。
   - 导航至 **`Git`** > **`Push`**。
   - 确认推送的分支，然后点击 **`Push`** 按钮将更改推送到远程仓库。

4. Create a Pull Request (PR) on GitHub

> 关于在 Visual Studio Code 和 CLion 中的 `git` 集成的详细说明，请参阅它们相对应的官方文档：
> - [Introduction to Git in VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview)
> - [clion/using-git-integration](https://www.jetbrains.com/help/clion/using-git-integration.html)
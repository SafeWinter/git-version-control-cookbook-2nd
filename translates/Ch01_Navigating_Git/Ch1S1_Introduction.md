# Navigating Git <br/>第一章：Git 入门指南



> [!tip]
>
> In this chapter, we will cover the following topics:
> 本章将涵盖以下主题：
>
> - Git's objects 
>   Git 对象
> - The three stages 
>   三个阶段
> - Viewing the DAG 
>   有向无环图（DAG）的查看
> - Extracting fixed issues 
>   提炼已修复事项
> - Getting a list of the changed files
>   获取变更文件的列表
> - Viewing the history with gitk
>   使用 gitk 查看提交历史
> - Finding commits in the history
>   在历史记录中查找提交版本
> - Searching through the history code
>   在历史代码中检索信息



## 1.1 Introduction 引言

In this chapter, we will take a look at Git's data model. We will learn how Git references its objects and how the history is recorded. We will learn how to navigate the history, from finding certain text snippets in commit messages, to the introducing a particular string in the code.
在本章中，我们将深入探讨 `Git` 的数据模型。我们将学习 `Git` 如何引用其对象，以及历史记录是如何被记录的。我们将掌握历史记录中的导航方法——从在提交信息中查找特定文本片段，到追溯某个字符串在代码中的首次出现。

The data model of Git is different from other common **version control systems** (**VCSs**) in the way Git handles its data. Traditionally, a VCS will store its data as an initial file, followed by a list of patches for each new version of the file:
`Git` 的数据模型在处理数据的方式上与其他常见的  **版本控制系统（VCS）** 不同。传统上，`VCS` 会将数据存储为初始文件，随后为该文件的每个新版本添加补丁列表：

![Commits over time via traditional VCSs](../../assets/translates/1.1.png)

Git is different: Instead of the regular file and patches list, Git records a snapshot of all the files tracked by Git and their paths relative to the repository root—that is, the files tracked by Git in the filesystem tree. Each commit in Git records the full tree state. If a file does not change between commits, Git will not store the file again. Instead, Git stores a link to the file. This is shown in the diagram below where you see how the files will be after every commit/version.
`Git` 则不同：它不记录常规的文件和补丁列表，而是记录所有被 `Git` 跟踪的文件及其相对路径（相对于仓库根目录）——即文件系统树中被 `Git` 跟踪的文件。 `Git` 中的每次提交都记录着完整的树形结构的状态。若文件在两次提交间未发生变更，`Git` 不会重复存储该文件，而是存储指向该文件的 **链接**（link）。下图展示了每次提交（或版本）更新后文件的存储方式：

![Commits over time via Git](../../assets/translates/1.2.png)

This is what makes Git different from most other VCSs, and, in the following chapters, we will explore some of the benefits of this powerful model.
这正是 `Git` 区别于大多数其他版本控制系统的关键所在；后续章节我们将深入探讨这类强大的模型所带来的诸多优势。

The way Git references files and directories is directly built into the data model. In short, the Git data model can be summarized as shown in the following diagram:
`Git` 将文件和目录的引用方式直接构建到了它的数据模型中。简而言之，`Git` 的数据模型可概括为如下图所示：

![Git data model in short](../../assets/translates/1.3.png)

The `commit` object points to the root tree. The root tree points to subtrees and files.
其中，`commit` 对象指向 **根级树（root tree）**；根级树指向子树和文件。

Branches and tags point to a `commit` object and the `HEAD` object points to the **branch** that is currently checked out. So, for every commit, the full tree state and snapshot are identified by the root tree.
分支（`branch`）和标签（`tag`）则指向某个 `commit` 对象；而 `HEAD` 对象指向当前检出的 **分支**。因此，对于每次提交，完整的树状态和快照都由根级树标识。


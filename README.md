# Numerical Optimization Graduate Course Notes

这是研究生《数值优化》课程讲义的公开副本。仓库包含主讲义的 LaTeX 源码、必要图片、BibTeX 文献库、项目维护说明和一份已编译 PDF。

## 直接阅读

主讲义 PDF：

- [`Numerical_Optimization_Graduate_Course_Notes.pdf`](Numerical_Optimization_Graduate_Course_Notes.pdf)

## 本地编译

推荐使用 TeX Live / MacTeX，并确保可用 `xelatex`、`latexmk` 和 `biber`。

```bash
latexmk -xelatex -interaction=nonstopmode -file-line-error -outdir=out main.tex
```

编译结果会生成在：

```text
out/main.pdf
```

本项目使用 `ctexart`，因此请使用 XeLaTeX，不要使用 pdfLaTeX。

## 目录结构

```text
.
├── main.tex
├── frontmatter/        # 封面
├── sections/           # Lecture 1--13 与 coverage report
├── preamble/           # 宏包、定理环境和常用宏
├── backmatter/         # 后记、教材列表和 bibliography
├── refs/               # BibTeX 文献库
├── figures/            # 主讲义实际引用的图片
├── SKILL.md            # 项目维护说明
└── Numerical_Optimization_Graduate_Course_Notes.pdf
```

## 内容范围

本公开副本只包含主讲义相关内容：

- Lecture 1--13 的中文课程笔记；
- 主讲义所需的图片资源；
- 主讲义引用的 BibTeX 文件；
- 封面、后记、教材列表和 bibliography；
- 已编译的主讲义 PDF。

本仓库不包含：

- 原始 PPT/slide 转写目录；
- 参考书转写稿；
- 期末复习题集；
- 作业和上机作业；
- LaTeX 构建中间文件；
- 本地过程性文件和缓存。

## 说明

讲义按课程 PPT 顺序整理，并参考 Nocedal--Wright、Boyd--Vandenberghe、Beck 等教材补充证明、例子和复习说明。部分图片来自课程材料或教材图示整理，仅用于课程学习与复习；公开传播前请自行确认相应材料的授权和使用边界。

## 维护约定

- 主讲义入口为 `main.tex`。
- 新增章节应放在 `sections/`，并在 `main.tex` 中显式接入。
- 新增图片应放在 `figures/` 下的语义目录中。
- 构建产物应保留在 `out/` 或本地工作区中，不提交到 git。
- 若修改覆盖范围、讲义结构或手工检查结果，请同步更新 `sections/99-coverage-report.tex`。

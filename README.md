# kzllyy LaTeX Template

这是《控制理论与应用》LaTeX 模板的 UTF-8 / XeLaTeX 版本。

## 文件说明

- `kzllyy_template.tex`: 主文件，从这里编译。
- `kzllyyhead.tex`: 模板头文件，包含文档类、字体、宏包和版式设置。
- `kzllyy.cls`: 期刊模板类文件。
- `Figure/`: 图片目录，EPS 源图放在这里。
- `build/`: 编译输出目录，成功生成的 PDF 在这里。
- `comparison/`: 原始 PDF 对照文件目录。

## 编译方式

推荐使用 VS Code + LaTeX Workshop。

快捷键：

- 编译：`Ctrl + Alt + B`
- 查看 PDF：`Ctrl + Alt + V`

项目已配置默认 recipe：先将 `Figure/*.eps` 转换为 PDF，再使用 XeLaTeX 编译。

也可以在命令行运行：

```powershell
latexmk -xelatex -synctex=1 -interaction=nonstopmode -file-line-error -outdir=build kzllyy_template.tex
```

编译成功后，PDF 输出为：

```text
build/kzllyy_template.pdf
```

## 注意事项

- 不要使用 `PDFLaTeX` recipe，本模板使用 `xeCJK`，需要 XeLaTeX。
- 不需要单独运行 `BibTeX`，参考文献写在 `thebibliography` 环境中。
- 如果修改主文件名，需要同步修改 `kzllyyhead.tex` 顶部的 `% !TEX root = ...`。
- `Figure/*-eps-converted-to.pdf` 是编译辅助文件，会被 `.gitignore` 忽略。

Welcome to the nudtpaper wiki!

# 编译方法

## 使用texstudio编译

### 在使用biber选项时：设置默认文献工具为biber




## 使用命令行编译

注意编译命令：

### 在使用biber选项时：三步命令

xelatex thesis.tex

biber thesis

xelatex thesis.tex

（注意biber命令后面的文件名不需要加扩展名，如果要加也是要加bcf而不是tex，比如biber thesis.bcf）


### 不使用biber选项时：四步命令

xelatex thesis.tex

bibtex thesis

xelatex thesis.tex

xelatex thesis.tex

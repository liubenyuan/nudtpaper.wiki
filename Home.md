Welcome to the nudtpaper wiki!

# 1.编译方法

## 1.1 使用texstudio

### 1.1.1 文档类使用biber选项时即`\documentclass[doctor,twoside,biber]{nudtpaper}`：设置默认文献工具为biber

![图片](https://user-images.githubusercontent.com/20421795/116955528-6a7c5500-acc5-11eb-8540-f562fc510376.png)

设置完毕后点击构建并查看按钮 ![图片](https://user-images.githubusercontent.com/20421795/116955729-f3938c00-acc5-11eb-9f1d-403e87957e49.png) ，即可完成自动编译。


### 1.1.2 文档类不使用biber选项时即`\documentclass[doctor,twoside]{nudtpaper}`：设置默认文献工具为bibtex

![图片](https://user-images.githubusercontent.com/20421795/116955598-94ce1280-acc5-11eb-9a7e-9a1f8822aa66.png)


## 1.2 使用命令行

注意编译命令：

### 1.2.1 在使用biber选项时：三步命令

xelatex thesis.tex

biber thesis

xelatex thesis.tex

（注意biber命令后面的文件名不需要加扩展名，如果要加也是要加bcf而不是tex，比如biber thesis.bcf）


### 1.2.2 不使用biber选项时：四步命令

xelatex thesis.tex

bibtex thesis

xelatex thesis.tex

xelatex thesis.tex

# 字体



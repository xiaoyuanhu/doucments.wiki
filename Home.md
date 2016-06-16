mac os terminal

**建立新目录**
mkdir 目录名 
例：在驱动目录下建一个备份目录 backup 
mkdir /System/Library/Extensions/backup

**拷贝文件**
cp 参数 源文件 目标文件 
例：想把桌面的Natit.kext 拷贝到驱动目录中 
cp -R /User/用户名/Desktop/Natit.kext /System/Library/Extensions 
参数R表示对目录进行递归操作，kext在图形界面下看起来是个文件，实际上是个文件夹。 
把驱动目录下的所有文件备份到桌面backup 
cp -R /System/Library/Extensions/* /User/用户名/Desktop/backup 
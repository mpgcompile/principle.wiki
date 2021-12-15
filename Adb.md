1、打开activity
   adb shell  am start +包名/.Activity (要启动的Activity) 

2、查看当前进程
  adb shell ps

3、查看内存
  adb shell dumpsys meminfo 包名

4、查看当前文件夹内存占用情况
  进去adb shell
  cd到对应文件夹
  adb du -m

5、rm 删除文件 rm -r 删除文件夹
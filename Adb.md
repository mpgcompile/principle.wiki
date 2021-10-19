1、打开activity
   adb shell  am start +包名/.Activity (要启动的Activity) 

2、查看当前进程
  adb shell ps

3、查看内存
  adb shell dumpsys meminfo 包名
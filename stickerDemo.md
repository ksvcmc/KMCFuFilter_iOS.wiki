# 工程配置

## 工程目录common的Config.h文件，宏定义isCustomPath  

1. 当isCustomPath为NO
  ```
     兼容1.5.0以前版本，读取的资源是从服务器下载。
  ```
2. 当isCustomPath为YES
  ```
     兼容1.5.0（包含1.5.0）以后版本，读取的资源是从本地读取。TestBundlePath文件夹下fuFilter.json是配置本地资源的配置文件,可以自行修改资源进行测试。
  ```
3. 贴纸路径的切换

  ```
    切换自定义路径：

     [[FilterManager instance].kmcFitler setCustomloadBundlePath:path]; //先设置路径 path 贴纸路径 如 a/b/c.bundle 路径，bundlePath 请输入a/b/即可。
     [[FilterManager instance].kmcFitler setCustomBundlePathMode:BundlePathMode_Custom];//并且设置自定义路径模式
       
  ```
  ```
    切换默认路径：

    1.如果不使用自定路径，不需要做修改代码。

    2.如果从自定义路径切换到默认路径，请使用一下代码
  
     [[FilterManager instance].kmcFitler setCustomBundlePathMode:BundlePathMode_Default];
  ```
4 具体的使用方式，请参考demo。
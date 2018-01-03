* spring+mybatis 配置文件占位符不能解析的问题
    * 解决方法：把关于mybatis的map的配置写到另外一个文件中，然后把新文件的beans的default-autowire="byName"属性干掉，就解决这个问题了。
    * 转自：http://blog.csdn.net/yiluoak_47/article/details/72523292
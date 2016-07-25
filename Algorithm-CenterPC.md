## Description
CenterPC is a algotitm allowed to translate a point cloud at the origin of the scene.

## Example:
```java
String pathfile = "table.txt";<br/>
 //read the point cloud.
 ReadPCfromTXT reader = new ReadPCfromTXT(pathfile);
reader.run();
//center the point cloud.
CenterPC center = new CenterPC(reader.getCloud());
center.run();
```
### Before the exectution of CenterPC algorithm:![Before](https://github.com/JJponciano/JavaPointCloud/blob/master/resources/BeforeCenter.png)
### After the exectution of CenterPC algorithm:![After](https://github.com/JJponciano/JavaPointCloud/blob/master/resources/AfterCenter.png)
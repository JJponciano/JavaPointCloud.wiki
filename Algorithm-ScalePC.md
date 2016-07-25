## Description
ScalePC is an algorithm allowing for scaling a point cloud.
## Example:
```java
String pathfile = "table.txt";
//read the point cloud.
ReadPCfromTXT reader = new ReadPCfromTXT(pathfile);
reader.run();
//center the point cloud.
ScalePC scale = new ScalePC(reader.getCloud(),0.1f,2,1);
scale.run();
```
### Before the exectution of ScalePCalgorithm:![Before](https://github.com/JJponciano/JavaPointCloud/blob/master/resources/BeforeScale.png)
### After the exectution of ScalePCalgorithm:![After](https://github.com/JJponciano/JavaPointCloud/blob/master/resources/AfterScale.png)
# 前言

欢迎来到"基于SSM的二手房中介系统"项目。本项目旨在为用户提供便捷、高效的二手房交易服务。在此，我们为您提供了一个开源的二手房中介系统，希望对您的学习或项目开发有所帮助。

# 内容介绍

本项目基于Java语言，使用Spring、SpringMVC和MyBatis框架进行开发，前端技术包括JS、Vue和CSS3。系统具有房源管理、用户管理、预约看房、在线咨询等功能。通过本项目，您可以快速搭建一个功能完善的二手房中介平台。

# 技术介绍

- 语言：Java
- 使用框架：Spring、SpringMVC、MyBatis
- 前端技术：JS、Vue、CSS3
- 开发工具：IDEA/Eclipse
- 数据库：MySQL 5.7/8.0
- 数据库管理工具：phpstudy/Navicat
- JDK版本：jdk1.8
- Maven: apache-maven 3.8.1-bin
- 前端环境：Node.Js 12\14\16

# 核心代码

以下是项目中的一部分核心代码，展示了房源管理的增删改查操作：

```java
//房源管理Controller层
@RestController
@RequestMapping("/house")
public class HouseController {

    @Autowired
    private HouseService houseService;

    //查询房源
    @GetMapping("/list")
    public List<House> list() {
        return houseService.list();
    }

    //添加房源
    @PostMapping("/add")
    public boolean add(@RequestBody House house) {
        return houseService.add(house);
    }

    //修改房源
    @PostMapping("/update")
    public boolean update(@RequestBody House house) {
        return houseService.update(house);
    }

    //删除房源
    @GetMapping("/delete")
    public boolean delete(@RequestParam("id") int id) {
        return houseService.delete(id);
    }
}
```

# 免费源码获取

```
5000套系统成品在线演示视频，复制到流浪器： 
```
```
https://www.yuque.com/yuqueyonghux32e1j/kxdc9g/ad8oz3bamkxmay0e#Cxun
```
![下载](https://img12.360buyimg.com/ddimg/jfs/t1/339687/11/1349/28408/68ad865fF412d7877/adaa650483a100f2.jpg)

# 项目截图

![封面图片](https://img12.360buyimg.com/ddimg/jfs/t1/330818/9/8258/107439/68b736d1F50e7eaae/1fbedb33d1391c96.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/324172/11/15002/44822/68b736a9F2066b87e/367c006d28f7e269.jpg)

![介绍图片](https://img11.360buyimg.com/ddimg/jfs/t1/338491/21/5311/59177/68b736a9Fd8bed214/5f3b927888d15c24.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/335973/9/5560/40291/68b736aaF17847ebc/9934dc92992ddfbd.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/340860/29/5772/40618/68b736abF5eae4362/4140cbc9644801a6.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/329995/29/8119/37131/68b736abFa8cbbd7d/d5c85773d26e9c17.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/340328/13/5680/37540/68b736abF8ed6c940/c138079028e83ec1.jpg)

![介绍图片](https://img12.360buyimg.com/ddimg/jfs/t1/340711/26/5790/56647/68b736acFd38f2ff4/024b44650565225c.jpg)

![介绍图片](https://img13.360buyimg.com/ddimg/jfs/t1/323807/11/15066/38946/68b736adF4bbbc961/4960c8ac95061bdb.jpg)

![介绍图片](https://img10.360buyimg.com/ddimg/jfs/t1/327094/1/15008/51665/68b736adFe96add47/af7502cc750ea8d4.jpg)

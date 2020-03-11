# servlet
### tạo server dùng apache tomcat trên eclipse
### tạo project sử dụng maven
sau khi tạo xong cấu hình cho project sử dụng dc java 8
 -trong file pom.xml
 [chi tiết tham khảo thêm](https://mkyong.com/maven/how-to-tell-maven-to-use-java-8/)
 `<properties>`
        `<maven.compiler.target>1.8</maven.compiler.target>`
        `<maven.compiler.source>1.8</maven.compiler.source>`
  `</properties>`
- thêm 1 đoạn này nữa

` <build>`
      `<plugins>`
           `<plugin>`
               `<groupId>org.apache.maven.plugins</groupId>`
               `<artifactId>maven-compiler-plugin</artifactId>`
               `<version>3.6.1</version>`
               `<configuration>`
                   `<source>1.8</source>`
                   `<target>1.8</target>`
               `</configuration>`
           `</plugin>`
       `</plugins>`
   `</build>`

có 2 đoạn trên thì elipse biên dịch sẽ chạy dc trên jdk 1.8
xây dựng project theo MVC
- trong thư mục **webapp** tạo 1 thư mục **WEB-INF** trong thư mục **WEB-INF** tạo 1 file **web.xml**



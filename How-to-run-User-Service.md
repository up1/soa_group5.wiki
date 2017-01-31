#Setup MySQL
![login to mysql server](https://github.com/up1/soa_group5/blob/master/WikiImage/MySQL/login%20to%20mysql.PNG)
![check database](https://github.com/up1/soa_group5/blob/master/WikiImage/MySQL/show%20database.PNG)
![if database "demo" doesn't exist , create it](https://github.com/up1/soa_group5/blob/master/WikiImage/MySQL/create%20database.PNG)
![check again](https://github.com/up1/soa_group5/blob/master/WikiImage/MySQL/check%20again.PNG)



#Building and Running Service
*    Clone or Download .ZIP files from [source](https://github.com/up1/soa_group5)
*    Open command line (Make sure the current position in command line is in the downloaded source)
*    Type "cd assignment 2" and enter
*    Type "mvn clean package" and enter
*    Type "java -jar ./target/user-service.jar" and enter
*    Access service via browser at http://localhost:9001/users or add some parameter     
     such as http://localhost:9001/users?page=1&userperpage=10     
     (default value of parameters 'page' and 'userperpage' are 1 and 10 by order)
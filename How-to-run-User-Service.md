#Setup MySQL





#Building and Running Service
*    Clone or Download .ZIP files from [source](https://github.com/up1/soa_group5)
*    Open command line (Make sure the current position in command line is in the downloaded source)
*    Type "cd assignment 2" and enter
*    Type "mvn clean package" and enter
*    Type "java -jar ./target/user-service.jar" and enter
*    Access service via browser at http://localhost:9001/users or add some parameter     
     such as http://localhost:9001/users?page=1&userperpage=10     
     (default value of parameters 'page' and 'userperpage' are 1 and 10 by order)
# Prometheus
1. Copy code ข้างล่างนี้ไปใส่ในไฟล์ pom.xml    
>```xml
><dependency>      
>    <groupId>org.springframework.boot</groupId>           
>    <artifactId>spring-boot-starter-actuator</artifactId>           
></dependency>
>```  
2. เพิ่มข้อมูลเหล่านี้ลงไปในไฟล์ application.properties  
>```java
>info.app.name=Spring Sample Application       
>info.app.description=This is my first spring boot application       
>info.app.version=1.0.0  
>```   
3. รันโปรเจค แล้วเข้าไปดูที่ localhost:9001/health จะได้ผลลัพธ์แบบนี้     
```
{
  "status": "UP",
  "diskSpace": {
    "status": "UP",
    "total": 53694857216,
    "free": 23107522560,
    "threshold": 10485760
  },
  "db": {
    "status": "UP",
  "database": "MySQL",
  "hello": 1
  }
}   
```    

4. สามารถดูข้อมูลแอพได้ที่ localhost:9001/info จะได้ผลลัพธ์แบบนี้  
```
{
  "app": {
       "description": "This is my first spring boot application",
       "name": "Spring Sample Application",
       "version": "1.0.0"
  }
}  
```         
5. สามารถเข้าดูสถิติตัววัดการประสิทธิภาพการทำงาน และการใช้ทรัพยากรของระบบที่ localhost:9001/metrics จะได้ผลลัพธ์แบบนี้   
```   
{
  "mem": 307474,
  "mem.free": 212726,
  "processors": 4,
  "instance.uptime": 110628,
  "uptime": 119541,
  "systemload.average": -1,
  "heap.committed": 255488,
  "heap.init": 65536,
  "heap.used": 42761,
  "heap": 910336,
  "nonheap.committed": 53184,
  "nonheap.init": 2496,
  "nonheap.used": 51987,
  "nonheap": 0,
  "threads.peak": 18,
  "threads.daemon": 16,
  "threads.totalStarted": 22,
  "threads": 18,
  "classes": 6388,
  "classes.loaded": 6388,
  "classes.unloaded": 0,
  "gc.ps_scavenge.count": 11,
  "gc.ps_scavenge.time": 200,
  "gc.ps_marksweep.count": 1,
  "gc.ps_marksweep.time": 68,
  "httpsessions.max": -1,
  "httpsessions.active": 0,
  "datasource.primary.active": 0,
  "datasource.primary.usage": 0,
  "gauge.response.info": 153,
  "gauge.response.star-star.favicon.ico": 17,
  "counter.status.200.info": 1,
  "counter.status.200.star-star.favicon.ico": 1
}
```       
6. สามารถเข้าดูข้อมูลการเรียก หรือการส่ง Request มาหา service ดังกล่าวได้ที่ localhost:9001/trace จะได้ผลลัพธ์แบบนี้
```
[
  {
    "timestamp": 1492089552082,
    "info": {
    "method": "GET",
    "path": "/metrics",
    "headers": {
      "request": {
        "host": "localhost:9003",
        "connection": "keep-alive",
        "upgrade-insecure-requests": "1",
        "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/57.0.2987.133 Safari/537.36",
        "accept": "text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8",
        "accept-encoding": "gzip, deflate, sdch, br",
        "accept-language": "th-TH,th;q=0.8,en;q=0.6",
        "cookie": "Idea-5803e0b9=95777656-b063-4ed5-b5a6-227dfdf025b4; grafana_user=admin; grafana_remember=4434297672a1d4434f19f9664f7518e8af3111ab8179a392"
      },
      "response": {
        "X-Application-Context": "application:9003",
        "Content-Type": "application/json;charset=UTF-8",
        "Transfer-Encoding": "chunked",
        "Date": "Thu, 13 Apr 2017 13:19:12 GMT",
        "status": "200"
        }
      }
    }
  },
  {
    "timestamp": 1492089446515,
    "info": {
      "method": "GET",
      "path": "/favicon.ico",
      "headers": {
        "request": {
          "host": "localhost:9003",
          "connection": "keep-alive",
          "pragma": "no-cache",
          "cache-control": "no-cache",
          "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/57.0.2987.133 Safari/537.36",
          "accept": "image/webp,image/*,*/*;q=0.8",
          "referer": "http://localhost:9003/info",
          "accept-encoding": "gzip, deflate, sdch, br",
          "accept-language": "th-TH,th;q=0.8,en;q=0.6",
          "cookie": "Idea-5803e0b9=95777656-b063-4ed5-b5a6-227dfdf025b4; grafana_user=admin; grafana_remember=4434297672a1d4434f19f9664f7518e8af3111ab8179a392"
        },
        "response": {
          "X-Application-Context": "application:9003",
          "Last-Modified": "Fri, 10 Mar 2017 12:51:11 GMT",
          "Accept-Ranges": "bytes",
          "Content-Type": "application/octet-stream",
          "Content-Length": "946",
          "Date": "Thu, 13 Apr 2017 13:17:26 GMT",
          "status": "200"
        }
      }
    }
  }
]   
```


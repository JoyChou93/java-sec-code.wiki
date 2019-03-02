
## 说明

- jolokia造成的RCE，访问`http://localhost:8080/jolokia`，有response并不代表存在漏洞。代码中需要设置logback.xml。
- Eureka造成的RCE，`http://artsploit.com/n/xstream`
## Reference

- [Exploiting Spring Boot Actuators
](https://www.veracode.com/blog/research/exploiting-spring-boot-actuators)
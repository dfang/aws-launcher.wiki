# AWS 服务的命名规则

通常如果一个服务的名字是 name, 那么这个服务的地址有如下规律
服务的主页 homeURL 应该是 aws.amazon.com/name
服务的控制台页面 consoleURL 应该是 console.aws.amazon.com/name
但是也有少数例外

## 1. homeName 跟 consoleName 一样

大部分

## 2. homeName 跟 consoleName 不一样

homeName 比 consoleName多一横 这一类icons命名为xx-xx

比如 
homeURL -> aws.amazon.com/app-mesh  
consoleURL -> console.aws.amazon.com/appmesh  

homeURL -> aws.amazon.com/managed-services  
consoleURL -> console.aws.amazon.com/managedservices  

## 3. homeName 跟 consoleName 完全不一样

StepFunctions
homeURL -> aws.amazon.com/step-functions  
consoleURL ->  console.aws.amazon.com/states  

homeURL -> aws.amazon.com/server-migration-service  
consoleURL -> console.aws.amazon.com/servermigration  

homeURL -> aws.amazon.com/certificate-manager
consoleURL -> console.aws.amazon.com/acm

## 4. 只有服务介绍页面，没有特定console页面

https://aws.amazon.com/elasticloadbalancing/  
https://aws.amazon.com/autoscaling/  
https://aws.amazon.com/global-accelerator/  
https://aws.amazon.com/ebs/  



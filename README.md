# Hi, I'm Elvis Lin 👋

Go Backend Developer Intern @ bilibili · Distributed Systems · AI Infrastructure

目前在哔哩哔哩大会员业务担任 Go 后端开发实习生。东华大学软件工程本科在读（2028 届），关注高并发后端、分布式一致性、缓存治理与 AI 长会话。

## About Me

- 🎓 Software Engineering undergraduate at Donghua University
- 💼 **目前在职：哔哩哔哩大会员业务 Go 后端开发实习生**
- 🚀 参与广告投放、会员权益与 AI 应用核心链路建设
- 🔭 目前持续完善 [AI-Meeting](https://github.com/ElvisLin101/ai-meeting)
- 🌱 深入学习 Go Runtime、MySQL、Redis 与分布式系统
- 📫 [2478829768@qq.com](mailto:2478829768@qq.com)

## Tech Stack

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

`Go` · `Gin` · `Kratos` · `Go-Zero` · `GORM` · `MySQL` · `Redis` · `MongoDB` · `Kafka`

## Featured Project

### [AI-Meeting](https://github.com/ElvisLin101/ai-meeting)

面向 AI 长耗时调用与长会话场景的 Go 后端基础设施项目。

- 设计 Redis 在线态、MongoDB 热冷快照与轮次归档，实现缓存丢失后的长会话恢复
- 通过幂等键、CAS 条件回滚和异步补偿，降低重复评分与并发进度覆盖风险
- 基于 Redis SET NX、Pub/Sub 与流式心跳实现跨实例 SingleFlight，支持故障换主和本地降级
- 多进程压测中，3 个实例的 150 个同 key 并发请求合并为 1 次底层调用

## GitHub Stats

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=ElvisLin101&show_icons=true&hide_border=true&rank_icon=github" alt="Elvis's GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ElvisLin101&layout=compact&hide_border=true" alt="Top languages" />
</p>

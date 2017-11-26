项目简介
===

- 刚开始对接微信支付那会，官方还没有提供SDK，期间问题不断，例如 签名问题、编码问题、P12文件问题、JAR包冲突等，一一解决后打算重写一套微信支付依赖库并开源出来，由于之前有遇到JAR包冲突问题（Apache HttpClient），本打算完全基于JDK API实现，不添加任何依赖，后来发现有些功能第三方的库实现的非常好，没有必要为了无依赖做重复的事情，那么直接就用了,隆重介绍下 [http://www.hutool.cn/](http://www.hutool.cn/) ，绝对精品国产，payment-wechat 着重使用了 网络请求 和 日志模块功能。

- PAYMENT-WECHAT 基于Java实现微信支付依赖库,全部封装微信官方支付接口，所有接口传入参数对象，依赖库自动处理并返回结果对象，项目极少依赖，接口简单清晰，日志详细且输出格式友好，大大降低微信支付接入门槛，项目全部开源，欢迎各位童鞋研究。


阅读对象
---

本文适用有一定Java程序开发基础的童鞋阅读且本文不针对微信企业账户或微信支付开通做任何说明，若有这方面的需求请直接至微信官方查看手册 [https://pay.weixin.qq.com/guide/index.shtml](https://pay.weixin.qq.com/guide/index.shtml) ，本文内容仅包含 刷卡支付、扫码支付、公众号支付 相关内容。

项目源码
---

_ gitee & github 会同时push,两个都会是最新 _
- https://gitee.com/thlws/payment-wechat
- https://github.com/thlws/payment-wechat

项目依赖
---

- [http://www.hutool.cn](http://www.hutool.cn)
- [http://x-stream.github.io](http://x-stream.github.io)
- [https://github.com/google/gson](https://github.com/google/gson)

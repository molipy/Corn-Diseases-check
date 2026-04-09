# Corn-Diseases-check
基于深度学习的【玉米病害识别】系统~2026原创+计算机毕设

## 一、介绍
玉米病害识别系统是一个集病害智能识别、用户管理与信息服务于一体的农业辅助诊断平台。系统以前后端分离方式构建，前端基于 Vue3 与 Element Plus 实现页面交互和结果展示，后端基于 Flask 搭建 RESTful 接口，并通过 SQLAlchemy 完成用户、识别历史与公告信息的持久化管理。在业务流程上，用户注册登录后可上传玉米叶片图像，后端首先完成图片格式与大小校验，再将图像保存至本地媒体目录，随后调用 TensorFlow 加载的 ResNet50 病害识别模型进行推理，输出最高置信度类别及各类别概率分布。

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/029f561498b04379badd549c201ea7d3.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/e6809c82d5f04dda83ba485c0ad59cc7.png)

![图片](https://oa-project-storage.oss-cn-hangzhou.aliyuncs.com/d2305512c2984191b7423dbe9965a3eb.png)

## 演示视频 and 完整代码 and 安装
地址：https://www.yuque.com/ziwu/qkqzd2/iyscza9hpkku30h1

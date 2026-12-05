---
date: 2026-10-12
notion_title: "Oct 12"
source: https://app.notion.com/p/3f7f609fc8b680e4abbac95b1f4a3add
tags: [meeting]
---

matmul

element wise; activation

layer wise; layernorm

为什么慢的比例不是1/10，假设只有1/10个SM；

每一个SM每一个读取的带宽是多少；

计算量和数据挪动的量？

unlock 这边的锁，这边process里面

这边为什么会有这个lock

triton和cuda编译结束了之后，是怎么执行的，

[利用Python pickle实现任意代码执行-阿里云开发者社区](https://developer.aliyun.com/article/519631)

整个机器同时跑多个memory bound和compute bound

能不能在GPU层面首先提供的api call告诉他完整的SM数量，然后切割simulate来实现是linear下降；

同时，能不能通过读取[[ptx]]来知道可以归类到哪一个类型的kernel

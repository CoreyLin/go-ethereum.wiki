# 一个下一代智能合约和去中心化应用平台
[![Documentation chat](https://img.shields.io/badge/gitter-Docs%20chat-4AB495.svg)](https://gitter.im/ethereum/documentation)

2009年中本聪发明的比特币经常被誉为金钱和货币的激进发展，作为数字资产的第一个例子，它同时没有人支持或者[内在价值](http://bitcoinmagazine.com/8640/an-exploration-of-intrinsic-value-what-it-is-why-bitcoin-doesnt-have-it-and-why-bitcoin-does-have-it/)，也没有中心化的发行人或控制人。然而，可以说更重要的比特币实验的另一部分是作为分布式共识工具的底层区块链技术，并且人们的注意力正在迅速开始转向比特币的这个方面。区块链技术的常用可供选择的应用包括使用区块链数字资产来表示自定义货币和金融工具（[彩色硬币](https://docs.google.com/a/buterin.com/document/d/1AnkP_cVZTCMLIzw4DvsW6M8Q2JC0lIzrTLuoWu2z1BE/edit)），底层物理设备的所有权（[智能财产](https://en.bitcoin.it/wiki/Smart_Property)），不可替代的资产，如域名（[域名币](http://namecoin.org)），以及更复杂的应用程序，涉及让数字资产由实现任意规则的代码（[智能合约](http://www.fon.hum.uva.nl/rob/Courses/InformationInSpeech/CDROM/Literature/LOTwinterschool2006/szabo.best.vwh.net/idea.html)）或甚至基于区块链的[去中心化自治组织](http://bitcoinmagazine.com/7050/bootstrapping-a-decentralized-autonomous-corporation-part-i/)（DAO）直接控制。以太坊打算提供的是一个内置完全成熟的图灵完整编程语言的区块链，可用于创建“合约”，“合约”可用于编码任意状态转换函数，允许用户创建上面提到的任何系统，以及我们还没有想到的许多其他东西，只需通过在几行代码中编写逻辑。

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**内容**

- [比特币和现有概念的介绍](#比特币和现有概念的介绍)
  - [历史](#历史)
  - [作为一种状态转移系统的比特币](#作为一种状态转移系统的比特币)
  - [挖矿](#挖矿)
  - [Merkle树](#Merkle树)
  - [替代的区块链应用程序](#替代的区块链应用程序)
  - [脚本](#脚本)
- [以太坊](#以太坊)
  - [哲学](#哲学)
  - [以太坊账户](#以太坊账户)
  - [消息和交易](#消息和交易)
  - [消息](#消息)
  - [以太坊状态转换函数](#以太坊状态转换函数)
  - [代码执行](#代码执行)
  - [区块链和挖矿](#区块链和挖矿)
- [应用](#应用)
  - [通证系统](#通证系统)
  - [金融衍生品和稳定价值货币](#金融衍生品和稳定价值货币)
  - [身份和声誉系统](#身份和声誉系统)
  - [去中心化文件存储](#去中心化文件存储)
  - [去中心化自治组织](#去中心化自治组织)
  - [其他应用](#其他应用)
- [杂项和担忧](#杂项和担忧)
  - [修改的GHOST实现](#修改的GHOST实现)
  - [费用](#费用)
  - [计算和图灵完备性](#计算和图灵完备性)
  - [货币和发行](#货币和发行)
  - [挖矿中心化](#挖矿中心化)
  - [可扩展性](#可扩展性)
- [结论](#结论)
- [备注和延伸阅读](#备注和延伸阅读)
  - [延伸阅读](#延伸阅读)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 比特币和现有概念的介绍

## 历史

去中心化数字货币以及财产登记等替代应用程序的概念已存在数十年。20世纪80年代和90年代的匿名电子现金协议，主要依赖于称为Chaumian blinding的加密原语，提供了一种具有高度隐私的货币，但协议基本上未能获得欢迎，因为它们依赖于中心化的中介。1998年，Wei Dai的[b-money](http://www.weidai.com/bmoney.txt)成为第一个通过解决计算难题和去中心化共识来引入创造货币的想法的提案，但该提案很少有关于如何实际实现去中心化的共识的细节。2005年，Hal Finney介绍了一个[可重复使用的工作量证明](http://nakamotoinstitute.org/finney/rpow/)的概念，这个系统使用来自b-money的想法和Adam Back的计算难度很大的Hashcash谜题来创建加密货币的概念，但再次由于依赖于作为后端的可信计算而达不到理想的效果。2009年，中本聪首次在实践中实现了去中心化货币，将通过公钥密码学管理所有权的既定原语与用于跟踪谁拥有币的共识算法相结合，称为“工作量证明”。

工作量证明背后的机制是这个领域的突破，因为它同时解决了两个问题。首先，它提供了一种简单且适度有效的共识算法，允许网络中的节点集体就比特币分类账状态的一组规范更新达成一致。其次，它提供了一种机制，允许自由进入共识过程，解决决定谁影响共识的政治问题，同时防止sybil攻击。它通过把参与的正式障碍，例如要求在特定清单上注册为唯一实体，替换为经济障碍-共识投票过程中单个节点的权重与节点具有的计算能力成正比。从那时起，一种替代方法被提出了，称为股权证明，计算节点的权重与其货币持有量成正比，而不是计算资源;关于这两种方法的相对优点的讨论超出了本文的范围，但应该注意的是，这两种方法都可以用作加密货币的支柱。

这是一篇来自以太坊创始人Vitalik Buterin的博客文章，[Ethereum pre-history](https://vitalik.ca/2017-09-15-prehistory.html)。[这](https://blog.ethereum.org/2016/02/09/cut-and-try-building-a-dream/)是另一篇讲述了更多历史的博客文章。

## 作为一种状态转移系统的比特币

![statetransition.png](https://raw.githubusercontent.com/ethereumbuilders/GitBook/master/en/vitalik-diagrams/statetransition.png)


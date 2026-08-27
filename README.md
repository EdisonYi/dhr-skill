# dhr · DHR 产品领域知识库（WorkBuddy Skill）

基于 15,924 条运维/实施工作记录（`xsl1.xlsx` + `xsl2.xlsx`，eHR/OA/DHR/智多薪 HR SaaS）蒸馏压缩而成的**可对话知识库**。

## 能力

- 以自然语言回答 DHR 产品相关问题（模块现象→根因→处置、集成对接、部署运维、FAQ）
- 覆盖：考勤、招聘、智多薪、eHR 薪酬、OA 表单、报表、IM 对接（钉钉/企微/微信/飞书）、SSO、私有化部署、证书/网络、PG+Mongo 脚本、性能参数
- 知识均蒸馏自有据可查的真实记录，不编造

## 仓库结构

```
dhr/
  SKILL.md                 对话式问答主体
  references/
    dhr-knowledge.md       结构化知识集合（底层事实库）
```

## 安装

### 方式一：一键安装（推荐）

在 WorkBuddy 对话中执行：

```
/install-github-skill EdisonYi/dhr-skill
```

### 方式二：离线安装

1. 下载本仓库（或离线 zip），解压得到 `dhr/` 文件夹；
2. 放到 `C:\Users\<用户名>\.workbuddy\skills\dhr\`；
3. 重启 WorkBuddy，之后对话里直接问 "dhr, …" 即可调用。

## 使用示例

- "dhr，工资表引用考勤迟到时长翻倍怎么查？"
- "dhr，企业微信单点报 60020 什么原因？"
- "dhr，软加密有哪些限制？"

## 边界说明

本知识库只做知识检索与问答，不执行真实系统变更；涉及责任归属须回原始记录核对。

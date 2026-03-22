# 项目记录

## futurx.cc 联系表单提交

**时间**: 2026-03-20
**操作人**: 大Joe（刘正阳）
**目标**: 以合作方身份联系 FuturX AI
**填写内容**:
- 姓名: 刘正阳（大Joe）
- 公司: FuturX AI
- 电话: 186666666666
- 邮箱: elttilz@qq.com
- 咨询类型: 商务合作
- 留言: 希望与贵公司建立合作关系

**结果**: 提交成功，页面显示"提交成功！我们会尽快与您联系。"

---

## 记忆系统重构

**时间**: 2026-03-20
**背景**: 大Joe 提出单一 MEMORY.md 会随信息增长而膨胀，需要分层管理
**方案**: 从单一 MEMORY.md 迁移到 core_memory/ 目录结构
**新建文件**:
- core_memory/index.md - 入口索引
- core_memory/persons.md - 人物关系
- core_memory/companies.md - 公司关系
- core_memory/lessons.md - 经验教训
- core_memory/projects.md - 项目记录

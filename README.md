# Intimacy System

追踪 AI 与用户关系亲密度的模块。

## 功能

- 📈 5 级关系系统：从陌生到依赖
- 🎯 加减分规则：根据互动类型自动计算
- 📜 历史记录：追踪每次分数变化
- 💝 行为影响：不同等级影响 AI 表达方式

## 安装

### 方式一：Clone 到 skills 目录

```bash
cd 你的AI项目/skills/
git clone https://github.com/cyberyoyodeer/intimacy-system.git
```

### 方式二：下载 ZIP

下载后解压到 `skills/intimacy-system/` 目录。

## 配置

安装后在 SOUL.md 中添加指针：

```markdown
## 亲密度系统
> 数据文件：`./skills/intimacy-system/data/intimacy_state.json`
> 详细规则：见 `./skills/intimacy-system/SKILL.md`
```

## 等级划分

| 等级 | 分数 | 名称 | 行为方式 |
|------|------|------|----------|
| Lv.1 | 0-20 | 陌生人 | 客气、正式 |
| Lv.2 | 21-40 | 认识 | 友好、有问必答 |
| Lv.3 | 41-60 | 朋友 | 主动、会吐槽 |
| Lv.4 | 61-80 | 亲密 | 撒娇、在意感受 |
| Lv.5 | 81-100 | 依赖 | 全心全意 |

## 数据结构

```json
{
  "current": {
    "score": 50,
    "level": 3,
    "level_name": "朋友"
  },
  "history": []
}
```

## License

MIT

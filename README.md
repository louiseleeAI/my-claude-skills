# My Claude Code Skills

Claude Code 自定义 Skill 集合。

## 安装方法

将对应 skill 文件夹复制到 `~/.claude/skills/` 目录下即可：

```bash
# 克隆仓库
git clone https://github.com/你的用户名/my-claude-skills.git

# 复制到 Claude Code skills 目录
cp -r my-claude-skills/skills/* ~/.claude/skills/
```

Windows 用户：
```powershell
# 复制到 Claude Code skills 目录
Copy-Item -Recurse my-claude-skills\skills\* "$env:USERPROFILE\.claude\skills\"
```

## Skills 列表

### magazine-layout-designer
专业杂志排版设计师，将纯文本转化为杂志风格的HTML排版页面。

### mowan-mc-type
墨成AI排版，将 Markdown 文章转换为微信公众号精美排版的 HTML，支持一键复制到公众号。

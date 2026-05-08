# Git 工作流详情

本文档详细说明项目开发过程中的 Git 管理规范，包括提交规范、分支策略、检查点管理和敏感信息处理。

---

## 一、Git 初始化

### 1.1 仓库初始化时机

在 P0（需求分析）阶段即执行 `git init`，贯彻"Git 从 day one 管理"的原则。P0 提交需求文档，P1 提交选型文档，P2 提交设计文档，P3 提交项目脚手架代码。每个阶段都有对应的 Git 提交，确保完整的变更历史。

### 1.2 初始配置

```bash
git init
git config user.name "project-builder"
git config user.email "builder@project.local"
```

### 1.3 .gitignore 模板

根据项目类型，选择对应的 .gitignore 配置。以下是通用模板：

```gitignore
# === 依赖目录 ===
node_modules/
vendor/
__pycache__/
.venv/
env/

# === 构建产物 ===
dist/
build/
out/
target/
*.pyc
*.pyo
*.class
*.o
*.so

# === 环境变量与密钥 ===
.env
.env.local
.env.production
*.key
*.pem
*.p12

# === IDE 配置 ===
.vscode/
.idea/
*.swp
*.swo
*~

# === 操作系统 ===
.DS_Store
Thumbs.db
desktop.ini

# === 日志 ===
logs/
*.log

# === 测试覆盖率 ===
coverage/
.nyc_output/

# === 临时文件 ===
tmp/
temp/
*.tmp
```

### 1.4 初始提交

```bash
git add .gitignore
git commit -m "chore: initialize git repository with .gitignore"
```

---

## 二、提交规范

### 2.1 Conventional Commits 格式

```
<type>(<scope>): <subject>

[可选的 body 说明]

[可选的 footer]
```

### 2.2 Type 定义

| Type | 用途 | 示例 |
|------|------|------|
| `feat` | 新功能 | `feat(stage-1): implement user authentication` |
| `fix` | Bug 修复 | `fix(stage-2): correct user role validation` |
| `docs` | 文档变更 | `docs: update API spec for stage-3` |
| `refactor` | 重构（不改变功能） | `refactor(stage-1): extract auth middleware` |
| `test` | 测试相关 | `test(stage-2): add integration tests for orders` |
| `chore` | 构建/工具链变更 | `chore: update dependencies` |
| `revert` | 回退操作 | `revert: Level 2 rollback to checkpoint/stage-2` |
| `perf` | 性能优化 | `perf(stage-3): optimize database query` |

### 2.3 Scope 定义

| Scope | 用途 |
|-------|------|
| `init` | 项目初始化 |
| `mvp` | MVP 验证阶段 |
| `stage-N` | 第 N 个开发阶段 |
| `integration` | 集成测试阶段 |
| `delivery` | 交付阶段 |

### 2.4 提交消息要求

- **subject**：不超过 72 个字符，使用祈使句（如 "add" 而非 "added"）
- **body**：可选，用于说明修改原因和影响范围
- **footer**：可选，用于记录回退信息、关联 issue 等

### 2.5 提交粒度

- 每个逻辑变更一次提交（不混入不相关的变更）
- 不提交无法编译/运行的代码
- 不提交未通过测试的代码（临时调试代码除外，但应及时清理）

---

## 三、检查点管理

### 3.1 检查点 Tag 命名

| 检查点 | Tag 命名 | 创建时机 |
|--------|---------|---------|
| 项目初始化 | `checkpoint/init` | P3 完成后 |
| MVP 验证 | `checkpoint/mvp` | P4 完成后 |
| Stage 1 | `checkpoint/stage-1` | Stage 1 门禁通过后 |
| Stage N | `checkpoint/stage-N` | Stage N 门禁通过后 |
| 集成测试 | `checkpoint/integration` | P6 完成后 |
| 正式发布 | `v1.0.0` | P7 完成后 |

### 3.2 创建 Tag

```bash
# 轻量标签（用于检查点）
git tag checkpoint/stage-1

# 附注标签（用于正式发布）
git tag -a v1.0.0 -m "Release v1.0.0

Features:
- User authentication
- Order management
- Dashboard

Bug fixes:
- Fixed login redirect issue"
```

### 3.3 查看 Tag

```bash
# 列出所有 tag
git tag -l

# 列出检查点 tag
git tag -l "checkpoint/*"

# 查看 tag 详情
git show checkpoint/stage-1
```

### 3.4 删除 Tag

仅在回退后需要重建检查点时使用：

```bash
# 删除本地 tag
git tag -d checkpoint/stage-1

# 重新创建
git tag checkpoint/stage-1
```

---

## 四、回退操作的 Git 命令

### 4.1 查看历史（回退前必做）

```bash
# 查看完整提交历史
git log --oneline --graph

# 查看某个文件的历史
git log --follow -- path/to/file

# 查看某个 tag 时的状态
git show checkpoint/stage-2 --stat
```

### 4.2 Level 2 回退：回退到上一检查点

```bash
# 方式A：使用 git revert（保留历史，推荐）
# 找到需要回退的 commit 范围
git log checkpoint/stage-N-1..HEAD --oneline
# 逐个 revert（从最新开始）
git revert <commit-hash>

# 方式B：使用 git reset（删除历史，仅在没有远程仓库或确认安全时使用）
git reset --hard checkpoint/stage-N-1
```

### 4.3 Level 3 回退：回退到上一阶段

```bash
# 硬回退到上一阶段结束时的 tag
git reset --hard checkpoint/stage-N-1

# 此时代码回退到上一阶段的状态
# 修改文档后提交
git add docs/
git commit -m "docs: revise design after rollback from stage-N"

# 重新开发
# ...

# 完成后重新打 tag
git tag -f checkpoint/stage-N
```

### 4.4 Level 4 回退：全局重启

```bash
# 删除所有代码文件（保留 docs/、.git/、.gitignore）
# 注意：具体文件列表根据项目结构调整

git rm -rf src/ tests/ [其他代码目录]
git commit -m "chore: clear code for global restart"

# 重新开始开发
# ...

# 删除旧检查点 tag（因为它们已经不适用）
git tag -l "checkpoint/*" | xargs git tag -d

# 重新建立检查点
git tag checkpoint/init
```

---

## 五、敏感信息管理

### 5.1 绝对不能提交的内容

- 密码、API Key、Secret Token
- 数据库连接字符串（含密码）
- SSL 私钥
- 任何包含真实用户数据的文件

### 5.2 环境变量管理

使用 `.env.example` 文件模板，提交模板但不提交实际值：

```bash
# .env.example（提交到 Git）
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
API_KEY=your-api-key-here
JWT_SECRET=your-jwt-secret-here
```

```bash
# .env（不提交，在 .gitignore 中排除）
DATABASE_URL=postgresql://admin:realpassword@localhost:5432/mydb
API_KEY=sk-xxxxxxxxxxxx
JWT_SECRET=my-real-secret-key
```

### 5.3 密钥泄露处理

如果不小心提交了敏感信息：

1. **立即撤销泄露的密钥**（这是最重要的步骤）
2. 从 Git 历史中删除敏感文件：
   ```bash
   git filter-branch --force --index-filter \
     "git rm --cached --ignore-unmatch path/to/sensitive-file" \
     --prune-empty --tag-name-filter cat -- --all
   ```
3. 强制推送到远程（如果有）
4. 更新所有相关密钥

---

## 六、分支策略

### 6.1 单开发者模式（默认）

对于大多数由 agent 独立开发的项目，直接在 `main` 分支上开发：

```
main: ──init──docs──stage1──stage2──stage3──...
```

每个检查点就是 main 上的一个稳定节点。

### 6.2 复杂项目模式

当项目复杂度较高时，可以使用开发分支：

```
main:    ──init───────────────merge──merge──...
              \               /      /
dev:      ────stage1──stage2─┘      /
                \                    /
feature-x:    ────implement─────────┘
```

- `main`：稳定版本，只在检查点通过后合并
- `dev`：日常开发
- `feature-*`：特定功能的开发（可选）

### 6.3 分支操作

```bash
# 创建开发分支
git checkout -b dev

# 在 dev 上开发完成后，合并到 main
git checkout main
git merge dev

# 删除已合并的分支
git branch -d feature-x
```

---

## 七、Git 历史作为项目日志

Git 历史不仅是代码版本记录，也是项目的决策日志。通过规范的 commit message，可以追溯每个决策的原因：

### 7.1 重要决策记录

当做出重要技术决策时，在 commit message 的 body 中记录原因：

```
feat(stage-2): use Redis for session storage

Decision: Switched from in-memory session to Redis
Reason: Need session persistence across server restarts
Alternative considered: Database-backed sessions (too slow)
Impact: Adds Redis as a dependency, requires REDIS_URL env var
```

### 7.2 回退记录

每次回退必须在 commit message 中记录：

```
revert: Level 3 rollback to stage-1 (attempt 1/2)

Reason: Database schema doesn't support required query pattern
Original design: Normalized 3NF schema
Revised design: Denormalized with materialized view
Impact: Requires updating data-model.md and stage-1 code
```

### 7.3 文档变更记录

修改文档时，说明修改原因：

```
docs: update API spec - add pagination to user list endpoint

Reason: Frontend needs paginated data for large user lists
Change: Added page and page_size parameters to GET /api/v1/users
Impact: Stage-3 code needs to implement pagination logic
```

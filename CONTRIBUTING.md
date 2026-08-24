# Contributing to Cognition

感谢你对Cognition的贡献兴趣！

## 如何贡献

### 报告问题

1. 在GitHub Issues中搜索是否已有类似问题
2. 如果没有，创建一个新的Issue
3. 描述清楚问题、复现步骤、期望行为

### 提交代码

1. Fork本仓库
2. 创建你的特性分支：`git checkout -b feature/amazing-feature`
3. 提交你的修改：`git commit -m 'Add amazing feature'`
4. 推送到分支：`git push origin feature/amazing-feature`
5. 创建一个Pull Request

### 开发规范

- 代码风格遵循项目现有风格
- 新功能需要添加测试
- 确保所有测试通过
- 更新相关文档

## 开发环境

```bash
# 克隆仓库
git clone git@github.com:zqshi/Cognition.git
cd Cognition

# 安装依赖
pip install -e ".[dev]"

# 运行测试
pytest

# 代码检查
ruff check .
```

## 项目结构

```
cognition/
├── src/cognition/
│   ├── domain/          # 领域层
│   ├── application/     # 应用层
│   ├── infrastructure/  # 基础设施层
│   └── interfaces/      # 接口层
├── tests/               # 测试
└── docs/                # 文档
```

## 提交规范

使用Conventional Commits：

- `feat:` 新功能
- `fix:` 修复bug
- `docs:` 文档更新
- `style:` 代码格式调整
- `refactor:` 重构
- `test:` 测试相关
- `chore:` 构建/工具相关

## 问题反馈

如有任何问题，请通过以下方式联系：

- GitHub Issues: https://github.com/zqshi/Cognition/issues

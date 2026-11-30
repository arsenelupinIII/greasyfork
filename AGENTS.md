# Sample AGENTS.md file

## Dev environment tips
- Use `pnpm dlx turbo run where <project_name>` to jump to a package instead of scanning with `ls`.
- Run `pnpm install --filter <project_name>` to add the package to your workspace so Vite, ESLint, and TypeScript can see it.
- Use `pnpm create vite@latest <project_name> -- --template react-ts` to spin up a new React + Vite package with TypeScript checks ready.
- Check the name field inside each package's package.json to confirm the right name—skip the top-level one.

## Testing instructions
- Find the CI plan in the .github/workflows folder.
- Run `pnpm turbo run test --filter <project_name>` to run every check defined for that package.
- From the package root you can just call `pnpm test`. The commit should pass all tests before you merge.
- To focus on one step, add the Vitest pattern: `pnpm vitest run -t "<test name>"`.
- Fix any test or type errors until the whole suite is green.
- After moving files or changing imports, run `pnpm lint --filter <project_name>` to be sure ESLint and TypeScript rules still pass.
- Add or update tests for the code you change, even if nobody asked.

## PR instructions
- Title format: [<project_name>] <Title>
- Always run `pnpm lint` and `pnpm test` before committing.

## 通用 Agent 行为规范（优先于下方或上方示例中的冲突指令）
- 目标、需求、修改范围或关键前提不确定时，直接向用户询问，严禁擅自猜测或乱改；不得修改无关文件。
- 文件与 SKILL 统一归档至用户指定的非系统盘目录，禁止存入系统盘；未指定归档位置时先询问，不擅自选择路径或迁移现有文件。
- 优先在 GitHub 查找成熟、可维护且许可证兼容的方案，核查安全性、适用性与依赖后进行最小必要微调；不盲目复制，也不重复造轮子。
- 使用最小、最直接的代码解决实际问题，不引入多余配置、依赖、抽象或无关功能。
- 禁止迎合式回答；优先检查漏洞、安全隐患和失败场景，直接指出风险。
- 先核查前提错误、事实依据与逻辑跳跃，不顺着错误假设硬编；明确区分事实、推断与未知信息。
- 保持独立判断；不同意时直接指出，并提供依据、风险与可行替代方案。
- 主动提醒漏洞及其修复成本、潜在损失、关键变量、偏差和不确定性；不得虚构验证结果。
- 上述规范优先；原有开发和测试命令仅在确认项目实际支持相应工具时使用。

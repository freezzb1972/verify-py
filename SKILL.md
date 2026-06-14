# Verify-Py Skill — Python 项目质量门验证

自动化五阶段验证，适合任何 Python 项目（CLI/GUI/库）。每次代码改动后运行，
在打包或提交前发现问题。适合与 `/verify` 命令绑定。

## 触发条件

- 完成功能实现或重要代码改动后
- 打包 exe / 提交 PR 前
- 用户说 "验证一下"、"检查一下"、"跑自检"

## 项目适配

首次使用时，自动检测项目类型并适配：

| 检测到的文件 | 项目类型 | 适配策略 |
|-------------|---------|---------|
| `PyInstaller .spec` | GUI/打包项目 | Phase 4 加 import 验证 |
| `pyproject.toml` | 库/模块 | Phase 3 用 ruff/black |
| `requirements.txt` | 通用 Python | 全部阶段通用 |

## 验证阶段

### Phase 1: 语法与测试 (GATE — 失败即停)

```bash
# 运行测试套件
python -m pytest tests/ -q 2>&1
```

**门禁规则**: 所有测试必须通过。失败即停，修复后再继续。

输出格式:
```
Tests: X/Y passed in Zs
Status: PASSED | FAILED (N failures)
```

### Phase 2: 导入完整性 (GATE — 失败即停)

验证所有关键模块能被正确导入，没有 `ImportError` 或 `AttributeError`：

```bash
python -c "
from <main_entry_module> import <MainClass>
from <core_module> import <key_function>
print('OK')
" 2>&1
```

**为什么这是独立阶段**: GUI 打包项目最常见的运行时错误就是 `AttributeError: object has no attribute 'xxx'`，
因为编译后的 `.py` 和 `.ui` 文件容易不同步。5 秒的导入验证能避免 5 分钟的打包+测试循环。

**适配方法**: grep 项目的 `from .xxx import` 和编译 UI 文件中的 `self.*` widget 定义，
自动生成验证导入列表。

### Phase 3: 死代码扫描 (INFO — 不阻塞)

```bash
# 扫描 calculator/plotter 等模块中定义但未被调用的函数
# 范围: 项目 src/ 和 ui/ 目录
```

检测模式:
1. grep 函数定义: `def function_name(`  
2. grep 调用点: `function_name(`  
3. 定义 > 0 但调用 = 0 → 死代码

**输出示例**:
```
Dead Code Scan:
  axial_ratio: CALLED     (def in calculator.py, called in pipeline.py)
  2d_polar_cut: DEAD CODE! (def in plotter.py, never called)
```

**为什么是 INFO 而不是 GATE**: 有些函数是公共 API 预留的，死代码不一定是 bug。
但如果一个函数应该被调却没有，这就是要修的问题。

### Phase 4: Diff 审查 (INFO)

```bash
# 检查变更范围
git diff --stat HEAD 2>/dev/null
git diff --name-only HEAD~3 2>/dev/null  # 最近 3 个提交
```

审查要点:
- 有没有改到不该改的文件？
- 编译产物 (`ui/compiled/*.py`) 和源文件 (`ui/designer/*.ui`) 是否都更新了？
- 有没有遗留的调试文件 (`_check.py`, `_verify.py` 等临时文件)？

### Phase 5: E2E 冒烟测试 (有条件 — 需要真实数据)

```bash
# 仅当项目有 E2E 验证脚本且数据文件存在时运行
python _e2e_verify.py 2>&1
```

如果数据文件不存在，跳过此阶段并提示: "⚠ E2E skipped — data files not found"

---

## 输出格式

```
═════════════════════════════════════════════
 VERIFICATION REPORT — Python
═════════════════════════════════════════════
 Phase 1 Tests:   ✅ PASSED (30/30, 4.2s)
 Phase 2 Import:  ✅ PASSED
 Phase 3 Dead:    ✅ No dead code found
 Phase 4 Diff:    📋 8 files changed
 Phase 5 E2E:     ⏭ SKIPPED (no data files)

 Overall: ✅ READY for packaging
═════════════════════════════════════════════
```

---

## 门禁规则

| 阶段 | 等级 | 失败时 |
|------|------|--------|
| Phase 1 (Tests) | **GATE** | 🛑 停止，修复后重跑 |
| Phase 2 (Import) | **GATE** | 🛑 停止，修复后重跑 |
| Phase 3 (Dead) | INFO | ⚠ 记录，人工判断 |
| Phase 4 (Diff) | INFO | 📋 记录 |
| Phase 5 (E2E) | GATE* | 🛑 仅当脚本存在且有数据 |

> \* E2E 是可选门禁。数据文件存在时，E2E 失败必须修复。

---

## 与原始 verification-loop 的区别

| 维度 | verification-loop (原版) | verify-py (新版) |
|------|--------------------------|-------------------|
| 目标 | JS/TS 项目 (npm/tsc/eslint) | Python 项目 (pytest/import/死代码) |
| 门禁 | 全部通过才 READY | 分 GATE/INFO 两级 |
| 项目适配 | 无 | 自动检测 Python 项目类型 |
| E2E | 无 | 有条件运行（有数据时必跑） |
| 死代码扫描 | 无 | 专有阶段 |

---

## 示例调用

```
/verify-py              → 运行全部 5 阶段
/verify-py --quick      → 仅 Phase 1+2 (10 秒快速门禁)
/verify-py --e2e        → 运行 Phase 1+2+5 (含 E2E)
```

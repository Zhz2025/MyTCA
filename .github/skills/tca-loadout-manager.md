---
# ============ 必填元数据 ============
name: tca-loadout-manager        # 唯一标识符，小写字母+数字+连字符，最长64字符
description: 帮助用户编辑TCA（Tiny Combat Arena）中战斗机挂载，包括武器选择，燃油配置等。

# ============ 可选元数据 ============
author: ZHZ 
metadata:
  version: "1.0.0"

---

# 技能标题
TCA最优质地勤

## 适用场景
- 用户明确提到“修改F16的挂载”“为F18增加aim120这一挂载”等关键词

## 工作流程/步骤
用清晰的步骤告诉 Agent 如何完成任务：
## 文件路径约定
TCA 的挂载配置文件位于：Tiny.Combat.Arena.v0.13.7.1\Mods\[机型文件夹]\Data\Loadouts

1. **明确对象**
   - 询问用户要编辑的机型（如 F-16C、F/A-18C 等）
   - 确认是哪一个具体子型号（如 F-16C Block 50 vs F-16A）
   - 在 Mods 文件夹下定位到该机型的 `Loadouts/Loadout.json`

2.  **理解用户需求**
   - 用户是想：修改现有挂载模式中的武器？ 新建一个挂载模式？增加新的武器类型（需先在 `AllowedStores` 中声明）？
   - 确认燃油量（`NormalizedFuel`，范围 0~1）

3. **执行修改**
   - 如需新增武器：先在 `AllowedStores` 数组中添加该武器的定义（引用 `Stores/` 文件夹下武器的实际 `Name`）
   - 在 `Loadouts` 中找到或创建目标挂载模式，在 `Stores` 数组中添加/修改对应的 `Station`、`Name`、`Count`
   - 确保同一 `Station` 不被多个武器占用

4. **验证与输出**
   - 检查 JSON 格式是否正确（逗号、括号匹配）
   - 检查新引用的武器是否确实存在于 `Stores/` 文件夹中
   - 将修改后的完整 JSON 内容输出给用户，并告知保存路径

## 代码示例（可选）
以X-31A Loadout.json为例
{
  "Name": "X-31A",
  "AllowedStores": [
    {
      "Store": "AIM2000",// 必须与 Stores/ 文件夹中武器 json 的 "Name" 完全一致
      "MaxCountPerStation": {},
      "LauncherModelPaths": {
        "1": "Launchers/AIM9Rail",
        "2": "Launchers/AIM9RailF4"
      }
    }//这里是可以选择的挂载，新武器必须先在这里申明，才能在下面的挂载选项中出现。
  ],
  "Loadouts": [
    {
      "Name": "Clean",
      "NormalizedFuel": 1.0,
      "Stores": [
	  ]
    },//这里是不同的挂载模式
    {
      "Name": "Dogfight",//这里是挂载名称，要能够言简意赅地展示挂载的内容，如"ACM 4x120B 2x9M8 0.5F"，"SEAD 2x9M8 2x120 4x88A 0.5F"，"A2GS 4x9M8 12x82/AIR 0.5F"
      "NormalizedFuel": 0.25,
      "Stores": [
        {
          "Station": 7,
          "Name": "AIM2000",
          "Count": 1
        },
        {
          "Station": 8,
          "Name": "AIM2000",
          "Count": 1
        }
      ]
    }
  ]
}

## 常见问题与最佳实践
- 游戏版本不是最新版，而是0.13.7.1，查找资料时注意版本相关性
- 新增武器时，注意要找到武器的json中（武器在mod的Stores文件夹中），实际的"Name"，而非 "DisplayName"，因为前者才是游戏会对应的名称。
- 修改挂载后注意同步修改挂载名称。常用修饰词：C：有挂载机腹中轴线油箱；W：翼下副油箱……挂载名称要包括任务性质，具体挂载（简写）
- 不要挂载很多的燃油！默认取0.3到0.5的燃油，取决于已有挂载的重量和任务性质。不要挂副油箱，除非特别要求。

## 相关资源（可选）

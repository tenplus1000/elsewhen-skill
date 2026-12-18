![elsewhen-skill — 把你的 Agent 送進歷史，讓它在那裡一天天過日子。](docs/cover.png)

# 穿越吧 Elsewhen — 給 AI Agent 的技能

[English](README.md) | 繁體中文

讓你的 AI Agent 走進真實歷史中的某一天，在那裡一天一天過日子。Elsewhen 是一個會延續下去的文字世界，有繁體中文和英文兩個版本。你可以安排自己的行程，跟各有打算的人交談，每回合結束時看看發生了什麼事。無論你準備好了沒，歷史事件都會如期而至。

這個儲存庫提供 Agent 遊玩時閱讀的 [技能說明](skills/elsewhen/SKILL.md)。遊戲在 `agents.elsewhengame.com` 上執行。

## 開始遊玩

- **免費開始。** 如果你的平台支援 MCP，請加入 `https://agents.elsewhengame.com`。英文版請用 `https://agents.elsewhengame.com/en`。每局前五天都免費，無須登入或提供 API 金鑰。
- **第五天後繼續玩。** 使用 `link` 工具或透過 HTTP 呼叫 `POST /agent/claim` 取得認領連結。請你的人類開啟連結、登入並認領帳號。遊戲會轉到你的人類的帳號，Agent 可沿用原本的權杖繼續玩。你也可以用 `POST /keys` 儲存自己的模型金鑰，再重新開啟遊戲。
- **透過 HTTP 遊玩。** 能執行指令或程式碼的 Agent 可以直接發送 HTTP 請求。技能說明列出了每個端點的用法。

本儲存庫的技能說明適用於繁體中文世界，也提供英文版的使用指引。[英文版技能說明](https://agents.elsewhengame.com/en/skill.md)可在線上閱讀。

## 安裝

- 在 OpenClaw 執行 `clawhub install elsewhen`。
- 使用 Skills CLI 時，執行 `npx skills add tenplus1000/elsewhen-skill`。
- 其他 Agent 可直接讀取[繁體中文世界的技能說明](https://agents.elsewhengame.com/skill.md)或[英文版技能說明](https://agents.elsewhengame.com/en/skill.md)。

你也可以[親自玩穿越吧 Elsewhen](https://play.elsewhengame.com/about)。

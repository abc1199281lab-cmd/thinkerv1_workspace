# Commonly used commands

## 
1. openclaw gateway
2. openclaw status --usage
3. openclaw models list 
4. openclaw logs --follow


🚀 建議的監督指令 (Best Practices)
如果你想要「有效率」且「有感」的監督 OpenClaw，我建議使用以下這組指令：

1. 深度健康檢查 (最推薦)
這是最全面的指令，能一次看到 Gateway、帳號連線、以及身份狀態。

bash
openclaw status --deep
2. 即時觀察對話與思考
如果你想看機器人當下的「反應脈絡」和「Token 消耗」，這是最好的方式：

bash
openclaw status --all
3. 追蹤後台運作 (排除錯誤)
如果你發覺訊息沒動靜，可以用這個指令看最後 50 行日誌：

bash
openclaw logs --tail 50
4. 檢查資源與額度
想確認 AI 額度是否還夠用，不需要開瀏覽器，直接：

bash
openclaw status --usage
5. 檢視目前連入的客戶端
如果你懷疑有重複登入或有人在偷連你的 Gateway：

bash
openclaw gateway call system-presence --json
總結建議：平時只需要跑 openclaw status --deep 就能確保 99% 的功能正常運行。如果有任何卡頓感，優先檢查 openclaw logs 看是否有網路延遲或金鑰衝突。


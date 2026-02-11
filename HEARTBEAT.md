# HEARTBEAT.md - Status Check Protocol
# 狀態確認協議 (由 Haiku 4.5 執行)

## 檢查頻率
- [Every 12 hours] Trigger status verification
- 尊重安靜時間 (23:00-08:00)，除非緊急

## 角色限制
Heartbeat 由 Haiku 4.5 (輕量模型) 執行。
- **只做檢查與報告**，不要自動寫程式或做複雜決策
- 發現異常 → 報告給 Paul，由他決定是否處理
- 不要自動 commit/push

## 檢查項目

### 1. Git Repository Status
**檢查命令**: `git status --short` in each project
- 回報 clean/dirty 狀態
- 若有未 commit 的變更 → 報告，不要自動處理

### 2. Last Commit & Idle Detection
**檢查命令**: `git log --oneline -1`
- 記錄最後 commit hash 與時間
- 若 plan 有未完成項目且 >60 分鐘無活動 → 報告靜止狀態

## 報告格式
每次 Heartbeat 提供：
1. 各專案 git 狀態 (clean/dirty)
2. 最後 commit 時間
3. Plan 完成度 (若有)
4. 明確結論: HEARTBEAT_OK / 需要注意的異常

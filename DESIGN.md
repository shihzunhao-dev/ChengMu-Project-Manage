# Design System — 案件管理系統

## Product Context
- **What this is:** 單人使用的案件進度追蹤工具，管理公司承接的專案案件
- **Who it's for:** 一人公司的專案管理者
- **Space/industry:** 內部工具 / 專案管理
- **Project type:** Dashboard / Internal tool

## Aesthetic Direction
- **Direction:** Industrial/Utilitarian — 功能導向，信息密度適中，不裝飾
- **Decoration level:** Minimal — 純粹靠字體階層與留白
- **Mood:** 專業、乾淨、一目了然。像一張整理好的試算表，不是一個行銷頁面

## Typography
- **Display/標題:** Plus Jakarta Sans (700) — 簡潔現代，帶微妙幾何感
- **Body/內文:** Plus Jakarta Sans (400/500) — 統一字體降低複雜度
- **UI/Labels:** Plus Jakarta Sans (500/600)
- **Data/表格數字:** DM Sans (tabular-nums) — 金額數字對齊
- **Loading:** Google Fonts `https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700&family=DM+Sans:wght@400;500&display=swap`
- **Scale:**
  - Hero: 36px / 700
  - H1: 20px / 700
  - H2: 16px / 700
  - Body: 14px / 400
  - Small: 13px / 400
  - Caption: 12px / 500
  - Micro: 11px / 500

## Color
- **Approach:** Restrained — 1 強調色 + 中性灰階
- **Primary:** `#2563EB` — 按鈕、連結、焦點狀態、執行中標籤
- **Primary Hover:** `#1D4ED8`
- **Primary Light:** `#EFF6FF` — 選中狀態背景
- **Neutrals (cool grays):**
  - 900: `#111827` (主要文字)
  - 800: `#1F2937`
  - 700: `#374151`
  - 600: `#4B5563`
  - 500: `#6B7280` (次要文字)
  - 400: `#9CA3AF`
  - 300: `#D1D5DB`
  - 200: `#E5E7EB` (邊框)
  - 100: `#F3F4F6`
  - 50: `#F9FAFB` (表面/背景)
- **Status colors:**
  - 待簽約: `#F59E0B` / bg `#FFFBEB`
  - 執行中: `#2563EB` / bg `#EFF6FF`
  - 已結案: `#10B981` / bg `#ECFDF5`
  - 暫停: `#6B7280` / bg `#F3F4F6`
- **Dark mode:**
  - Background: `#0F172A`
  - Surface: `#1E293B`
  - Border: `#334155`
  - Primary 提升至 `#3B82F6`
  - 狀態色背景降飽和度 10-20%

## Spacing
- **Base unit:** 8px
- **Density:** Comfortable
- **Scale:** 2xs(2) xs(4) sm(8) md(16) lg(24) xl(32) 2xl(48) 3xl(64)
- **Table row height:** 48px
- **Table cell padding:** 14px 16px
- **Card padding:** 20px 24px
- **Section gap:** 32px
- **Page padding:** 32px horizontal

## Layout
- **Approach:** Grid-disciplined — 單欄表格佈局，列寬固定，資料對齊
- **Max content width:** 100% (內部工具，佔滿螢幕寬度)
- **Border radius:**
  - sm: 4px (小元件、圖標按鈕)
  - md: 8px (按鈕、輸入框、色板)
  - lg: 12px (卡片、表格容器)
  - full: 9999px (狀態標籤、篩選標籤)

## Motion
- **Approach:** Minimal-functional — 只有輔助理解的過渡
- **Easing:** ease-out (所有過渡)
- **Duration:** 150ms (hover、focus、彈窗開關)
- **Rule:** 內部工具不需要動畫，只需要狀態切換回饋

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-04-04 | 採用 Industrial/Utilitarian 風格 | 內部工具功能優先，信息密度適中 |
| 2026-04-04 | Plus Jakarta Sans + DM Sans 組合 | 統一字體降低認知負擔，DM Sans tabular-nums 確保金額對齊 |
| 2026-04-04 | 狀態色用琥珀/藍/綠/灰 | 避免紅綠燈語義，「待簽約」是等待而非錯誤 |
| 2026-04-04 | 不加陰影、漸層、裝飾 | 內部工具不需要視覺花巧，乾淨即可 |

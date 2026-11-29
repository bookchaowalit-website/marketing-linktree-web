# 01 — Business process (As-Is / To-Be)

linktree คือหน้า link-in-bio ("Broadcast") ที่แสดงลิงก์ที่เขียนไว้สามลิงก์ และมีตัวแก้ไขที่ `/edit` ให้เพิ่มหรือลบลิงก์ในเครื่องผู้ใช้ผ่าน `localStorage` ผู้ใช้คือผู้เยี่ยมชม portfolio การแก้ไขไม่ถูกเผยแพร่ให้คนอื่นเห็น

Last reviewed: 2026-11-28 · commit `14cab72`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart LR
  V["Visitor opens the page"] --> RD{"read localStorage linktree-v2"}
  RD -->|"missing, unreadable JSON or not an array"| DEF["3 default links"]
  RD -->|"array: bad or non http(s) items dropped, may leave No links yet"| LIST["saved links"]
  DEF --> PAGE["link page: open link in new tab, Share or Copy link"]
  LIST --> PAGE
  ED["Any visitor who knows /edit opens it: no login, noindex, not linked"] --> EACT["add or remove link"]
  EACT -->|"blank label or URL not http(s)"| ERRL["inline error, list unchanged"]
  EACT -->|"add ok"| SAVE["write list to localStorage"]
  EACT -->|"remove: saved at once"| SAVE
  SAVE -.->|"after remove"| UNDO["Undo offered; pressing it writes the link back"]
  SAVE --> OTHER["storage event ends pending Undo in other tabs"]
  AG["Caller POST /api/mcp"] --> MCP["JSON-RPC: get_links, search_links over the authored links only"]
  MCP -->|"unknown tool or method"| ERR["JSON-RPC error"]
  ERRS["Browser or server error"] --> SEN["Sentry, errors only, only when NEXT_PUBLIC_SENTRY_DSN is set"]
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> OWN["Vercel Git link builds every push to main, production updates when the build succeeds (verified 2026-11-28; not gated by CI)"] --> LIVE["Live site: production = main HEAD 1c281fa"]
```

Sources: `components/link-page.tsx`, `app/edit/page.tsx`, `lib/linktree.ts`, `lib/local-store.ts`, `app/api/mcp/route.ts`, `lib/sentry.ts`, `next.config.ts`, `.github/workflows/ci.yml`, `README.md`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด: ผู้เยี่ยมชมคนอื่นเห็นเฉพาะลิงก์ที่เขียนไว้สามลิงก์เสมอ (แก้ไขอยู่ใน browser ของคนแก้); `/more-projects` เป็น 308 ไป `https://bookchaowalit.com/`; Share/Copy link และการยกเลิก Undo ข้ามแท็บตรวจกับ `components/link-page.tsx` แล้ว

## To-Be (PRODUCT.md §Live URL and deploy state)

```mermaid
flowchart LR
  DEV["Push to main"] --> CI["CI: shared ci-node + security workflows"]
  DEV --> VG["Vercel Git deploy on push to main"] --> LIVE["Live site"]
```

ส่วนกระบวนการของแอป (หน้าเว็บและ `/api/mcp`): ไม่มี To-Be ที่เขียนไว้

Sources: `PRODUCT.md`

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel deploy ด้วย CLI เท่านั้น (Git link ชี้ repo เก่า) ทำให้ push ไป main ไม่ deploy และ live ช้ากว่า main → Vercel Git deploy ทุกครั้งที่ push ไป main | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9); Vercel API 2026-11-28: project `bookchaowalit-linktree-frontend` Git link → `bookchaowalit-website/marketing-linktree-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการแอป (เช่น เผยแพร่ลิงก์ให้ผู้เยี่ยมชมทุกคน) → owner กำหนดหรือยืนยันว่าคงเป็น local editor | decide | owner | `PRODUCT.md` §What does not work |

## Open questions

- Known limits ใน `PRODUCT.md` (Undo ข้ามแท็บ, Restore default links ข้ามแท็บ) เป็นแอป frozen ที่ยังไม่แก้ ไม่ใช่ gap ของ To-Be
- ไม่มีคำถามค้างเรื่อง deploy: production = main HEAD 1c281fa ผ่าน Vercel Git (ตรวจกับ Vercel API 2026-11-28)

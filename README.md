# KBU Parking

**Live deployment:** https://syntaxerror-hackathon-kbu.vercel.app

**KBU Parking** is a responsive real-time parking management and occupancy status web application for Kasem Bundit University, developed by **Team SyntaxError** for **KBU Hackathon 2026** (*"Build, Connect, Complete"*).

## Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Floor Structure](#floor-structure)
- [Technology and Architecture](#technology-and-architecture)
- [Hackathon Context](#hackathon-context)
- [Completed Work and Roadmap](#completed-work-and-roadmap)
- [Team SyntaxError](#team-syntaxerror)
- [Developer Guide](#developer-guide)
- [Copyright](#copyright)

---

## Project Overview

KBU Parking provides a building-wide parking overview, floor-zone status, QR-based entry and exit flows, staff tools, and operational reports. Shared parking data synchronizes across browsers via Supabase Realtime across 8 zones on Floors 3–6 (160 slots total).

### Why This Problem and Floors 3–6

Built for the open-ended *"Life at KBU"* challenge, parking availability was chosen as a daily campus issue. During the hackathon, the available parking building had active parking from Floor 3 upward, so modeling Floors 3–6 with zones A and B matches the actual layout.

### Why QR Instead of Hardware

With roughly 7 hours of coding on Day 1 (10:30–17:30) and no physical gate or sensor hardware available on-site, QR URLs gave judges a scannable end-to-end prototype for the 10-minute presentation without claiming direct hardware control.

## Key Features

- Building-wide free and occupied slot overview plus highest-availability zone hint.
- 160 slots across 8 zones (left and right rows, 10 slots each).
- Floor-specific QR routes, Thai license plate and province entry, and `localStorage` draft retention.
- Duplicate-vehicle checks and atomic database-level slot claim protection.
- Entry/exit history logs, staff inspection/editing/resets, daily reports, and Supabase Realtime sync.

### Entry and Exit Flow

1. Open the overview or a floor QR route.
2. Select an available slot.
3. Enter the Thai license plate and province.
4. Confirm entry or exit using the recorded location.
5. Review live status updates or the daily report.

### Floor QR Routes

```text
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F3A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F3B
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F4A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F4B
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F5A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F5B
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F6A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F6B
```

### Staff Demo Accounts

| Staff ID | Demo Name |
|---|---|
| `KBU-SEC-01` | จนท. สมชาย ใจดี |
| `KBU-SEC-02` | จนท. วิภา รักษาการณ์ |

Hackathon demo credentials only; not production authentication.

## Floor Structure

| Floor ID | Display Name | Zone |
|---|---|---|
| `F3A` | Floor 3A | Main Zone, Floor 3 |
| `F3B` | Floor 3B | Sub Zone, Floor 3 |
| `F4A` | Floor 4A | Main Zone, Floor 4 |
| `F4B` | Floor 4B | Sub Zone, Floor 4 |
| `F5A` | Floor 5A | Main Zone, Floor 5 |
| `F5B` | Floor 5B | Sub Zone, Floor 5 |
| `F6A` | Floor 6A | Main Zone, Floor 6 |
| `F6B` | Floor 6B | Sub Zone, Floor 6 |

## Technology and Architecture

| Technology | Role |
|---|---|
| React and React DOM | Component UI and application state |
| Vite | Dev server and production build |
| Supabase JS SDK | Database operations and Realtime channels |
| Supabase / PostgreSQL | Persistent floors, slots, and parking logs |
| Supabase Realtime | Cross-browser synchronization |
| Vercel | Public HTTPS deployment |

```text
Browser / Mobile
  ├── React UI
  ├── Floor QR routing
  ├── Browser localStorage
  └── Supabase JS SDK
        ├── PostgreSQL operations
        └── Realtime subscriptions

Vercel ── Public application
Supabase ── PostgreSQL + Realtime
```

## Hackathon Context

Developed for **KBU Hackathon 2026** — *"Build, Connect, Complete"* under the *"Life at KBU"* challenge at Kasem Bundit University.

| Item | Detail |
|---|---|
| Event dates | 11–12 December 2026 |
| Venue | Kasem Nakara Building, 12th Floor |
| Coding window | ~7 hours on Day 1 (10:30–17:30) |
| Presentation | 10 minutes per team |
| Team size | 4–6 participants |

### Judging Criteria

| Category | Weight | Criterion | Points |
|---|---:|---|---:|
| Concept and Innovation | 30 | Alignment with the challenge and problem | 10 |
|  |  | Originality and innovation | 10 |
|  |  | Value delivered and user benefit | 10 |
| Presentation and Pitching | 30 | Problem framing and clarity | 10 |
|  |  | Narrative structure and explanation | 10 |
|  |  | Presentation skills, time control, and Q&A | 10 |
| Development and Execution | 20 | Core functionality and prototype | 5 |
|  |  | Completeness and demo evidence | 5 |
|  |  | Technical execution | 5 |
|  |  | Readiness and system integration | 5 |
| Product and UX/UI | 20 | User flow and ease of use | 5 |
|  |  | Visual hierarchy and readability | 5 |
|  |  | Interface consistency and quality | 5 |
|  |  | Accessibility and multi-screen support | 5 |

## Completed Work and Roadmap

- **Completed:** Mobile-first UI, 8 zones / 160 slots, Supabase & Realtime sync, entry/exit flows, duplicate & concurrent-claim protection, QR routes, staff tools, daily reports, and Vercel deployment.
- **Post-hackathon polish:** Continuous Thai plate input, province picker, `localStorage` draft retention, select-slot-first QR flow, mobile slot sizing, staff edit modal, and reset controls.
- **Production roadmap:** LPR/ALPR cameras, occupancy sensors, MCU/PLC barriers via MQTT/WebSocket, Supabase Auth / RBAC / RLS, audit logs, OCR validation, concurrency tests, monitoring, offline recovery, and sensor health checks.

## Team SyntaxError

| Member | Role |
|---|---|
| Nolthawat Namseangwanit | Leader — team direction, task split, feature prioritization, coordination, and delivery |
| Phubodin Thongsongsom | Designer — UI/UX direction, mobile layout, visual system, and presentation visuals |
| Thosapon Wipasakunphit | Tester — flow testing, duplicate-entry and concurrency checks, responsive QA, and defect reporting |
| Anutta Karoja | Presenter — presentation structure, problem and solution framing, and live demonstration |

## Developer Guide

Environment variables, database schema, source structure, and local scripts are documented in [`.env.example`](./.env.example).

## Copyright

Copyright © 2026 Team SyntaxError.

---

# ภาพรวมโครงการ

**KBU Parking** คือเว็บแอปพลิเคชันจัดการและตรวจสอบสถานะที่จอดรถของมหาวิทยาลัยเกษมบัณฑิต พัฒนาโดยทีม **SyntaxError** เพื่อใช้ในการแข่งขัน **KBU Hackathon 2026** เท่านั้น ภายใต้หัวข้อ *"Life at KBU"* ของงาน *"Build, Connect, Complete"*

**ลิงก์ใช้งาน:** https://syntaxerror-hackathon-kbu.vercel.app

ระบบแสดงภาพรวมที่จอดรถทั้งอาคาร สถานะช่องจอดรายโซน เส้นทางใช้งานผ่าน QR Code เครื่องมือเจ้าหน้าที่ และรายงานการปฏิบัติงาน โดยซิงก์ข้อมูลข้ามเบราว์เซอร์แบบเรียลไทม์ผ่าน Supabase Realtime ครอบคลุม 8 โซนบนชั้น 3–6 (รวม 160 ช่อง)

### ทำไมต้องแก้ปัญหานี้และทำไมต้องใช้ชั้น 3–6

โจทย์เปิด *"Life at KBU"* เปิดให้สร้างระบบที่ช่วยให้นักศึกษา อาจารย์ และบุคลากรใช้ชีวิตในมหาวิทยาลัยได้สะดวกขึ้น ช่วงแข่งขันอาคารจอดรถที่ใช้งานได้มีพื้นที่จอดจริงตั้งแต่ชั้น 3 ขึ้นไป จึงจำลองชั้น 3–6 แบ่งเป็นโซน A และ B ให้ตรงกับผังอาคารจริง

### ทำไมจึงเลือกใช้ QR Code แทนฮาร์ดแวร์

เวลาทำโค้ดวันแรกมีจำกัดราว 7 ชั่วโมง (10:30–17:30 น.) และไม่มีอุปกรณ์หน้างานให้ติดตั้งจริง QR Code จึงเหมาะที่สุดสำหรับทำต้นแบบให้กรรมการสแกนทดสอบสดได้ระหว่างนำเสนอ 10 นาที โดยไม่ได้สั่งงานไม้กั้นหรือเซ็นเซอร์จริงโดยตรง

## ภาพรวมการใช้งาน

1. เปิดหน้าภาพรวมอาคารหรือสแกน QR Code ประจำชั้น
2. เลือกโซนและดูจำนวนช่องว่าง
3. เลือกช่องจอดที่ว่าง
4. กรอกทะเบียนรถและจังหวัด
5. ยืนยันการเข้าจอดหรือนำรถออกตามตำแหน่งที่บันทึกไว้
6. ตรวจสอบสถานะสดหรือรายงานรายวัน

### เส้นทาง QR Code ประจำชั้น

```text
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F3A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F3B
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F4A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F4B
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F5A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F5B
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F6A
https://syntaxerror-hackathon-kbu.vercel.app/?floor=F6B
```

### บัญชีเจ้าหน้าที่จำลอง (Demo)

| รหัสเจ้าหน้าที่ | ชื่อจำลอง |
|---|---|
| `KBU-SEC-01` | จนท. สมชาย ใจดี |
| `KBU-SEC-02` | จนท. วิภา รักษาการณ์ |

ใช้สำหรับสาธิตในงาน Hackathon เท่านั้น ไม่ใช่ระบบยืนยันตัวตนสำหรับใช้งานจริง

## คุณสมบัติหลัก

- ภาพรวมช่องว่างและช่องที่ถูกใช้งานทั่วอาคาร พร้อมแนะนำโซนว่างมากที่สุด
- 160 ช่องจอดใน 8 โซน (ฝั่งซ้าย 10 ช่อง, ฝั่งขวา 10 ช่อง ต่อโซน)
- เส้นทาง QR Code รายชั้น กรอกทะเบียนรถภาษาไทยและจังหวัด พร้อมจำร่างล่าสุดใน `localStorage`
- ตรวจสอบรถจอดซ้ำและป้องกันการจองช่องชนกันด้วยเงื่อนไขระดับฐานข้อมูล
- ประวัติการเข้า-ออก เครื่องมือเจ้าหน้าที่ (ตรวจช่อง, แก้ทะเบียน, บันทึกเข้า-ออก, คืนช่องว่าง, รีเซ็ตข้อมูล) รายงานรายวัน และซิงก์สดผ่าน Supabase Realtime

## โครงสร้างชั้น

| รหัสชั้น | ชื่อที่แสดง | โซน |
|---|---|---|
| `F3A` | ชั้น 3A | โซนหลัก ชั้น 3 |
| `F3B` | ชั้น 3B | โซนย่อย ชั้น 3 |
| `F4A` | ชั้น 4A | โซนหลัก ชั้น 4 |
| `F4B` | ชั้น 4B | โซนย่อย ชั้น 4 |
| `F5A` | ชั้น 5A | โซนหลัก ชั้น 5 |
| `F5B` | ชั้น 5B | โซนย่อย ชั้น 5 |
| `F6A` | ชั้น 6A | โซนหลัก ชั้น 6 |
| `F6B` | ชั้น 6B | โซนย่อย ชั้น 6 |

## เทคโนโลยีและสถาปัตยกรรม

| เทคโนโลยี | หน้าที่ |
|---|---|
| React และ React DOM | Component UI และ State ของแอปพลิเคชัน |
| Vite | Dev server และ Build ไฟล์ใช้งาน |
| Supabase JS SDK | เชื่อมต่อฐานข้อมูลและช่องทาง Realtime |
| Supabase / PostgreSQL | เก็บข้อมูลชั้น โซน ช่องจอด และประวัติการใช้งาน |
| Supabase Realtime | ซิงก์ข้อมูลข้ามเบราว์เซอร์ |
| Vercel | โฮสติ้งสาธารณะผ่าน HTTPS |

```text
Browser / Mobile
  ├── React UI
  ├── Floor QR routing
  ├── Browser localStorage
  └── Supabase JS SDK
        ├── PostgreSQL operations
        └── Realtime subscriptions

Vercel ── หน้าเว็บสาธารณะ
Supabase ── PostgreSQL + Realtime
```

## บริบทการแข่งขัน

พัฒนาสำหรับ **KBU Hackathon 2026** — *"Build, Connect, Complete"* ภายใต้โจทย์เปิด *"Life at KBU"* ณ มหาวิทยาลัยเกษมบัณฑิต

| รายการ | รายละเอียด |
|---|---|
| วันแข่งขัน | 11–12 ธันวาคม 2026 |
| สถานที่ | อาคารเกษมนครา ชั้น 12 |
| เวลาทำโค้ดวันแรก | ประมาณ 7 ชั่วโมง (10:30–17:30 น.) |
| เวลานำเสนอ | 10 นาทีต่อทีม |
| ขนาดทีม | 4–6 คน |

### เกณฑ์การให้คะแนน

| หมวด | น้ำหนัก | เกณฑ์ | คะแนน |
|---|---:|---|---:|
| แนวคิดและนวัตกรรม | 30 | ความสอดคล้องกับโจทย์และปัญหา | 10 |
|  |  | ความแปลกใหม่และนวัตกรรม | 10 |
|  |  | คุณค่าที่ส่งมอบและประโยชน์ต่อผู้ใช้ | 10 |
| การนำเสนอ | 30 | การกำหนดกรอบปัญหาและความชัดเจน | 10 |
|  |  | โครงสร้างเนื้อหาและการอธิบาย | 10 |
|  |  | ทักษะการนำเสนอ การบริหารเวลา และการตอบคำถาม | 10 |
| การพัฒนาและการใช้งาน | 20 | ฟังก์ชันหลักและต้นแบบ | 5 |
|  |  | ความสมบูรณ์และหลักฐานการสาธิต | 5 |
|  |  | การดำเนินงานด้านเทคนิค | 5 |
|  |  | ความพร้อมและการเชื่อมต่อระบบ | 5 |
| ผลิตภัณฑ์และการออกแบบ | 20 | ขั้นตอนการใช้งานและความง่าย | 5 |
|  |  | ลำดับภาพและการอ่าน | 5 |
|  |  | ความสม่ำเสมอและคุณภาพ UI | 5 |
|  |  | การเข้าถึงได้และการรองรับหลายหน้าจอ | 5 |

## สิ่งที่ดำเนินการแล้วและแนวทางต่อยอด

- **งานที่เสร็จแล้ว:** UI แบบ Mobile-first, 8 โซน / 160 ช่องจอด, เชื่อม Supabase & Realtime, โฟลว์เข้า-ออก, กันรถซ้ำและจองชนกัน, เส้นทาง QR รายชั้น, เครื่องมือเจ้าหน้าที่, รายงานรายวัน และ Deploy บน Vercel
- **งานที่ปรับเพิ่มหลังแข่ง:** พิมพ์ทะเบียนต่อเนื่อง เลือกจังหวัด จำร่างใน `localStorage` โฟลว์ QR เลือกช่องก่อนกรอกทะเบียน ปรับขนาดช่องบนมือถือ โมดอลแก้ข้อมูลเจ้าหน้าที่ และปุ่มรีเซ็ต
- **แนวทางพัฒนาสำหรับใช้งานจริง:** เชื่อมกล้อง LPR/ALPR เซ็นเซอร์ช่องจอด ไม้กั้น MCU/PLC ผ่าน MQTT/WebSocket เพิ่ม Supabase Auth / RBAC / RLS, Audit Log, ตรวจสอบ OCR, ทดสอบ Concurrency, Monitoring, Offline Recovery และตรวจสุขภาพเซ็นเซอร์

## สมาชิกทีม SyntaxError

| สมาชิก | บทบาท |
|---|---|
| นายนลธวัช นำแสงวานิช | หัวหน้าทีม — กำหนดทิศทาง แบ่งงาน จัดลำดับฟีเจอร์ ประสานงาน และส่งมอบ |
| นายภูบดินทร์ ทองส่งโสม | นักออกแบบ — UI/UX เลย์เอาต์มือถือ ระบบสี ฟอนต์ และภาพประกอบการนำเสนอ |
| นายทศพร วิภาสกุลพิทย์ | ผู้ทดสอบ — ทดสอบโฟลว์ กันซ้ำ/ชนกัน ทดสอบ Responsive และรายงานบั๊ก |
| นายอนัฐตะ คาโรจะ | ผู้นำเสนอ — โครงสร้างการนำเสนอ อธิบายปัญหา/ทางออก และสาธิตระบบสด |

## คู่มือสำหรับนักพัฒนา

รายละเอียดตัวแปร Environment, Schema ฐานข้อมูล, โครงสร้างซอร์สโค้ด และสคริปต์รันในเครื่องอยู่ในไฟล์ .env.example

## ลิขสิทธิ์

ลิขสิทธิ์ © 2026 ทีม SyntaxError
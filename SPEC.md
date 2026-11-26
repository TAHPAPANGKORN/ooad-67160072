# SPEC — [ชื่อระบบ]

> Spec คือความตั้งใจที่เขียนไว้ให้ทั้งคนและ AI agent อ่านตรงกัน
> ทุกหัวข้อระบุไว้ว่า**แปลงมาจาก UML แบบไหน** — ถ้าหัวข้อใดเขียนไม่ได้ แปลว่าแบบจำลองยังไม่ครบ
> ส่วนที่มี `[ ]` คือส่วนที่ต้องเติม (โครงเดียวกับ `vibe-code-course/car-booking-starter/SPEC.md`)

## 1. ปัญหาและเป้าหมาย
- **ปัญหา:** [ ]
- **เป้าหมาย:** [ ]
- **วัดความสำเร็จ:** [ ตัวเลขที่วัดได้ ]

## 2. ผู้ใช้ (Actors) — มาจาก Use Case Diagram
| Actor | ประเภท (หลัก / ระบบภายนอก) | ทำอะไรได้ (use case) | diagram |
|---|---|---|---|
| [ ] | [ ] | [ ] | `diagrams/…-usecase.puml` |

## 3. User Stories + Acceptance Criteria — มาจาก คำอธิบาย Use Case, Activity, State Machine
> รูปแบบ: **ในฐานะ** [ใคร] **ฉันต้องการ** [ทำอะไร] **เพื่อ** [ประโยชน์]
> AC แบบ **Given / When / Then** — 1 ข้อ ทดสอบได้ 1 เคส
> กติกา: flow หลัก/ทางเลือก 1 เส้น = AC 1 ข้อ · decision node ทุกจุดมี AC · transition ที่ไม่อนุญาต = AC ที่ระบบต้องปฏิเสธ

### US-1 [ ชื่อ ] (UC: [ รหัส use case ])
ในฐานะ [ ] ฉันต้องการ [ ] เพื่อ [ ]
- **AC-1.1** (main flow) Given [ ] When [ ] Then [ ]
- **AC-1.2** (alt: [ ]) Given [ ] When [ ] Then [ ]
- **AC-1.3** (state: ห้าม [สถานะ] → [สถานะ]) Given [ ] When [ ] Then ระบบตอบ [รหัส] และ [ ]

## 4. Data Model — มาจาก Domain Class Diagram + Object Diagram
| Class / ตาราง | Attribute / คอลัมน์ | กติกา (constraint) |
|---|---|---|
| [ ] | [ ] | [ ] |

**ความสัมพันธ์ (จาก multiplicity):**
- [ เช่น "Order 1 รายการ มี OrderItem 1..* รายการ" ]

**ข้อมูลตั้งต้น (จาก Object Diagram):**
- [ ]

## 5. API Contract — มาจาก Sequence Diagram
> message ที่เข้าระบบ 1 ข้อความ = endpoint 1 ตัว · กิ่ง `alt` ที่เป็น error = รหัสตอบกลับ 1 รหัส

| Method | Path | รับ (body) | ตอบสำเร็จ | ตอบ error | sequence |
|---|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] | `diagrams/…-sequence.puml` |

## 6. Non-functional Requirements
- ความปลอดภัย: [ ]
- ประสิทธิภาพ: [ ]
- การใช้งาน: [ ]
- **ข้อมูลส่วนบุคคล (PDPA):** [ ข้อมูลส่วนบุคคลที่เก็บ, วัตถุประสงค์, ใครเข้าถึงได้, ลบเมื่อไร ]

## 7. นอกขอบเขต (Out of Scope)
- [ ]

## 8. บันทึกการตัดสินใจ (Decision Log) — มาจาก Design Class, GRASP, Design Pattern, Deployment
| วันที่ | ตัดสินใจ | เหตุผล (GRASP / Pattern / ข้อจำกัด) | ทางเลือกที่ไม่เลือก | ผู้ตัดสินใจ |
|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] |

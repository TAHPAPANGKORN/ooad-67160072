# TASKS — Work Breakdown Structure

> **1 task = 1 prompt ให้ agent** · ทุก task อ้าง AC ใน `SPEC.md` และ use case ต้นทาง
> เส้น traceability: **Use Case → AC → Task → Test**

## Epic [n]: [ ชื่อ use case ] (UC: [ ] · เจ้าของโมดูล: [ ชื่อ ])
| Task | ทำอะไร | ไฟล์ / class ที่แตะ | depends | AC | Test | สถานะ |
|---|---|---|---|---|---|---|
| T[n].1 | [ ] | [ ] | – | AC-[ ] | [ ชื่อ test ] | [ ] |
| T[n].2 | [ ] | [ ] | T[n].1 | AC-[ ] | [ ] | [ ] |

## งานที่คนทำเอง (ไม่ใช่งานของ agent)
- [ ] ตรวจโค้ดเทียบกับ diagram
- [ ] รัน test ทุก AC
- [ ] commit + บันทึก AI-LOG

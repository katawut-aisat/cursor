# Cursor Plan Templates

📝 รวม template และตัวอย่างสำหรับการเขียน plan ใน Cursor AI

## 📁 ไฟล์ในโปรเจกต์

### 1. `PLAN_TEMPLATE.md`
Template หลักสำหรับการเขียน plan ที่สมบูรณ์ ประกอบด้วย:
- ข้อมูลพื้นฐานของโปรเจกต์
- วัตถุประสงค์และเป้าหมาย
- การวิเคราะห์สถานะปัจจุบัน
- แนวทางการแก้ไข
- แผนการดำเนินงานแบบแบ่ง phases
- เกณฑ์การยอมรับ
- แผนการทดสอบ
- การจัดการความเสี่ยง
- การติดตามความคืบหน้า

### 2. `PLAN_EXAMPLE.md`
ตัวอย่างการใช้ template จริงในโปรเจกต์ "User Authentication System" แสดงให้เห็นว่าแต่ละส่วนควรมีเนื้อหาอย่างไร

### 3. `PLAN_QUICK_START.md`
Template แบบย่อสำหรับงานเล็กๆ หรืองานที่ต้องการความรวดเร็ว

## 🎯 วิธีใช้งาน

1. **เลือก Template ที่เหมาะสม:**
   - ใช้ `PLAN_TEMPLATE.md` สำหรับโปรเจกต์ใหญ่หรือ complex features
   - ใช้ `PLAN_QUICK_START.md` สำหรับงานเล็กๆ หรือ bug fixes

2. **Copy Template:**
   ```bash
   cp PLAN_TEMPLATE.md my-project-plan.md
   ```

3. **กรอกข้อมูล:**
   - แทนที่ `[...]` ด้วยข้อมูลจริง
   - ลบส่วนที่ไม่จำเป็นออก
   - เพิ่มรายละเอียดตามความเหมาะสม

4. **ใช้งานกับ Cursor:**
   - เปิดไฟล์ plan ใน Cursor
   - ใช้ Cursor AI อ้างอิง plan ในขณะที่เขียนโค้ด
   - Update progress และ status เป็นประจำ

## 💡 เคล็ดลับการเขียน Plan ที่ดี

### ✅ ควรทำ:
- **ระบุวัตถุประสงค์ให้ชัดเจน** - AI จะเข้าใจงานได้ดีขึ้น
- **แบ่งงานเป็น phases เล็กๆ** - ง่ายต่อการติดตามและดำเนินการ
- **ระบุไฟล์ที่เกี่ยวข้อง** - ช่วยให้ AI มี context ที่ถูกต้อง
- **กำหนด acceptance criteria** - รู้ว่าเมื่อไหร่ถึงจะเสร็จ
- **Update progress อย่างสม่ำเสมอ** - ติดตามความคืบหน้าได้ง่าย
- **บันทึก learnings** - เรียนรู้จากประสบการณ์

### ❌ ไม่ควรทำ:
- ❌ เขียน plan ที่กว้างเกินไป (too broad)
- ❌ ข้าม acceptance criteria
- ❌ ไม่ระบุ dependencies ระหว่าง tasks
- ❌ ลืม update status
- ❌ ไม่พิจารณาความเสี่ยง
- ❌ ไม่มีแผนทดสอบ

## 📊 ตัวอย่างการใช้งานกับ Cursor AI

### 1. เริ่มต้นโปรเจกต์
```markdown
@PLAN_TEMPLATE.md ช่วยสร้าง plan สำหรับ feature "Shopping Cart" ตาม template นี้
```

### 2. ดำเนินการตาม Plan
```markdown
@my-shopping-cart-plan.md ทำ Task 1.1 ให้หน่อย
```

### 3. Review Progress
```markdown
@my-shopping-cart-plan.md ช่วย update progress tracking section ตามงานที่เสร็จแล้ว
```

### 4. Troubleshooting
```markdown
@my-shopping-cart-plan.md Phase 2 มีปัญหา ช่วยดูที่ risks section และแนะนำวิธีแก้
```

## 🔧 Customization

คุณสามารถปรับแต่ง template ให้เหมาะกับทีมหรือโปรเจกต์ของคุณ:

- เพิ่ม/ลดส่วนที่ไม่จำเป็น
- ปรับเปลี่ยนรูปแบบการเขียน
- เพิ่ม checklist ที่เฉพาะเจาะจง
- ปรับ emoji หรือ formatting

## 📚 Templates เพิ่มเติม

### สำหรับงานแต่ละประเภท:
- **Bug Fix Plan**: `PLAN_BUGFIX.md` (coming soon)
- **Refactoring Plan**: `PLAN_REFACTOR.md` (coming soon)
- **Performance Optimization**: `PLAN_PERFORMANCE.md` (coming soon)
- **Database Migration**: `PLAN_MIGRATION.md` (coming soon)

## 🤝 Contributing

ถ้าคุณมีไอเดียสำหรับปรับปรุง template หรือต้องการเพิ่ม template ใหม่:
1. Fork repository นี้
2. สร้าง branch ใหม่
3. เพิ่ม/แก้ไข template
4. Submit pull request

## 📖 เอกสารอ้างอิง

- [Cursor Documentation](https://cursor.sh/docs)
- [Cursor AI Best Practices](https://cursor.sh/blog)
- [Project Planning Best Practices](https://www.atlassian.com/agile/project-management/project-plan)

## 📝 License

MIT License - Feel free to use and modify these templates for your projects!

---

Made with ❤️ for better development planning with Cursor AI

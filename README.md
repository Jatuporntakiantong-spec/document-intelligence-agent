# Document Intelligence Agent: Invoice vs. PO Reconciliation

ระบบผู้ช่วยตรวจสอบเอกสาร **ใบแจ้งหนี้ / ใบกำกับภาษี (Invoice)** เทียบกับ **ใบสั่งซื้อ (Purchase Order / PO)** สำหรับงานจัดซื้อและบัญชี (Accounts Payable) โดยผสานการทำงานระหว่าง LLM (`gemini-3.5-flash-lite`) กับ Deterministic Python Tools, Guardrails และ Human-in-the-Loop (HITL)

## Key Features
- รองรับการทดสอบจากเคสตัวอย่าง ป้อนข้อความโดยตรง หรืออัปโหลดไฟล์ (`.pdf`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.txt`)
- เชื่อมต่อ **Gemini API (`gemini-3.5-flash-lite`)** ผ่านตัวแปรแวดล้อม `GEMINI_API_KEY` พร้อมโหมดสำรองเมื่อไม่ได้ตั้งค่าคีย์หรือเมื่อการเรียก API ล้มเหลว
- ตรวจสอบความถูกต้องของยอดรวม (`Subtotal + VAT` เทียบกับ `Total`), เทียบยอดและเลขที่ PO, ตรวจจับ `Prompt Injection` และส่งต่อเคสเสี่ยงสูงให้คนตรวจสอบ (`ESCALATE_TO_HUMAN`)
- บันทึก `Latency (ms)`, จำนวน `Tokens` และ `Estimated Cost (THB)` ต่อเคส

## Evaluation Summary (10 Cases)
- **Model:** `gemini-3.5-flash-lite` + Python Guardrail
- **Routing Accuracy:** 80.0% (8/10 cases matched expected decision)
- **Human Escalation Rate:** 90.0% (9/10 cases escalated for review)
- **Average Latency:** ~8,728.92 ms (~8.73s per case)
- **Average Estimated Cost:** ~0.0190 THB per case

## Project Structure
- `sample_data.py` — ชุดข้อมูลตัวอย่างสำหรับทดสอบ
- `upgraded_agent.py` — โลจิกการสกัดข้อมูล Guardrails การเทียบเอกสาร และการวัดผล
- `doc_intelligence_agent_demo.py` — โค้ดแอปพลิเคชัน / เดโม
- `doc_intelligence_agent_demo.ipynb` — โน้ตบุ๊กสำหรับรันบน Google Colab
- `README.md` — เอกสารสรุปภาพรวมโปรเจกต์

## How to Run on Google Colab
1. ติดตั้งไลบรารีที่จำเป็น:
   ```bash
   pip install -q gradio pydantic google-genai pypdf pillow pandas

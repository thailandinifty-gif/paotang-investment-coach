 lpaotang-investment-coach
FastAPI backend for investment analysis using Gemini AI and SSQLit
💰 Payment & Notification Settings

 Payment Detail
- **Provider:** PromptPay (ออมสิน)
- **Account:** 020450654890
- **PromptPay ID:** 0647090385
- **Purpose:** Investment Capital / MarketPOS Transactions

Notification Channel (WhatsApp)
- **Group Link:** [Click to Join](https://chat.whatsapp.com/KsXVSjfFJBgAivCZZO5zWC?s=sw&p=a&ilr=1)
- **Notification Trigger:** แจ้งเตือนสรุปยอดอัตโนมัติทันทีที่มี Transaction ยืนยันในระบบ MarketPOS

 Technical Workflow
1. **Sync Data:** ระบบเชื่อมต่อข้อมูลจาก MarketPOS และตรวจสอบรายการเดินบัญชีออมสิน (020450654890) ทุก 15 นาที
2. **Process:** ตรวจสอบยอดเงินโอนผ่าน PromptPay (0647090385) เทียบกับรายการในระบบ
3. **Log & Notify:** บันทึกลงฐานข้อมูลและคำนวณกำไรอัตโนมัติ พร้อมส่งสรุปสถานะการเงินเข้ากลุ่ม WhatsApp เพื่อให้คุณรับทราบผลลัพธ์โดยไม่ต้องเช็คแอปธนาคาร

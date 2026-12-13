# Real Estate WhatsApp AI Agent

An AI agent that answers real estate clients on WhatsApp in Arabic, suggests matching properties, books viewings, and saves every lead to Google Sheets. Built with n8n.

**[Try the interactive demo](https://mohamedadhamxy10.github.io/real-estate-whatsapp-bot/)**: type your office name and watch a sample conversation.

> The demo uses sample data. No real client data is included in this repository.

## What it does

- Replies to clients on WhatsApp in natural Arabic, 24/7
- Searches the listings table and suggests the closest match (area, type, budget)
- If nothing matches exactly, offers the nearest alternative instead of ending the chat
- Checks available viewing slots before offering them, and books the one the client picks
- Confirms the client's name before booking
- Saves one row per client in Google Sheets (name, area, budget, property type, viewing time, notes) and updates it as the chat goes on

## How it works

```
WhatsApp message
   → filter (text messages only)
   → AI agent (Gemini) with chat memory
        tools: Get Listings · Check Viewing Slot · Book Viewing · Save Lead
   → WhatsApp reply
```

- **Listings and viewings:** n8n Data Tables
- **Leads:** Google Sheets
- **Messaging:** WhatsApp Cloud API (Meta)

## Setup

1. Import `workflow.json` into n8n (self-hosted or cloud).
2. Add your credentials in n8n: WhatsApp (trigger + send), Google Gemini, Google Sheets.
3. Replace the placeholders: `YOUR_PHONE_NUMBER_ID`, `YOUR_GOOGLE_SHEET_ID`, and the office name in the agent's system message.
4. Run the **Run once: Setup tables** branch to create the listings and viewings tables with sample data.
5. Point your Meta app's webhook to the n8n WhatsApp Trigger URL, then activate the workflow.

---

# وكيل ذكي لمكاتب العقار على واتساب

بوت بيرد على عملاء العقار على واتساب بالعربي، ويقترح عليهم العقارات المناسبة، ويحجز مواعيد المعاينة، ويسجّل كل عميل في Google Sheets. مبني بـ n8n.

**[جرّب العرض التفاعلي](https://mohamedadhamxy10.github.io/real-estate-whatsapp-bot/)**: اكتب اسم مكتبك وشوف محادثة نموذجية.

> العرض بيانات تجريبية، ومفيش أي بيانات عملاء حقيقية في المستودع.

## بيعمل إيه

- يرد على العملاء بالعربي طول اليوم
- يدوّر في العقارات المتاحة ويقترح الأقرب لطلب العميل (المنطقة، النوع، الميزانية)
- لو مفيش تطابق، يقترح أقرب بديل بدل ما يقفل المحادثة
- يتأكد إن ميعاد المعاينة فاضي قبل ما يعرضه، ويحجز الميعاد اللي العميل يختاره
- يتأكد من اسم العميل قبل الحجز
- يسجّل صف واحد لكل عميل في Google Sheets ويحدّثه مع كل معلومة جديدة

## التشغيل

1. استورد `workflow.json` في n8n.
2. ضيف بيانات الدخول: واتساب، Gemini، Google Sheets.
3. غيّر `YOUR_PHONE_NUMBER_ID` و`YOUR_GOOGLE_SHEET_ID` واسم المكتب في تعليمات البوت.
4. شغّل فرع **Run once: Setup tables** مرة واحدة لإنشاء الجداول ببيانات تجريبية.
5. اربط الـ webhook في تطبيق Meta برابط الـ WhatsApp Trigger في n8n، وفعّل الوركفلو.

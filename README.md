# Fenjan Cafe — AI Order-by-DM Automation (n8n)

End-to-end automated coffee ordering system for **Facebook Messenger** and **Instagram DMs** built with **n8n**, **Google Gemini**, **Meta Graph API**, **Google Sheets**, and **Telegram**.

Live Interactive Demo: https://mohamedelnoby.github.io/fenjan-cafe-automation/

## Architecture
- **Fenjan 1 (21 nodes):** Messenger & Instagram triggers -> Echo filter -> Google Sheets (Menu + Carts) -> Gemini AI intent extraction -> Deterministic JS pricing & rule engine -> 5-way Switch routing -> Meta Graph API reply + delivery check.
- **Fenjan 2 (21 nodes):** Kitchen order status form + Daily 9:00 AM Facebook Page post scheduler + Global Error Trigger logging to Google Sheets & Telegram alerts.

## Google Sheets Database (5 Tabs)
- **Menu:** item_id, name_en, name_ar, category, price_egp, available, keywords
- **Carts:** customer_id, platform, items_json, fulfilment, address, total_egp, status, updated_at
- **Orders:** order_id, created_at, platform, customer_id, language, items, subtotal_egp, delivery_egp, total_egp, fulfilment, address, status, updated_at
- **Specials:** date, text, posted, post_id
- **Errors:** time, workflow, node, message, execution_url
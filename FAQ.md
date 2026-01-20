# Frequently Asked Questions (FAQ)

## General

**Q: Is AloeSplit free?**
A: Yes, the Core experience (Travels, Home, Couples) is completely free without ads. We plan to introduce a Pro Tier for advanced analytics and cloud receipts in the future.

**Q: Do I need an internet connection?**
A: No! AloeSplit is **Offline-First**. You can create expenses, settle debts, and edit groups while on a plane or in the mountains. Data will sync automatically when you regain connection.

## Account & Privacy

**Q: Can I use it without registering?**
A: You can start as a "Ghost User" if a friend invites you. However, to synchronize data across multiple devices or create your own groups, you'll need to sign up (email/password or Google Auth).

**Q: Where is my data stored?**
A: All data is securely stored in Supabase (PostgreSQL) with enterprise-grade Row Level Security (RLS). Only members of your specific group can see the expenses within that group.

## Features

**Q: How do weighted splits work?**
A: Weighted splits allow you to assign "shares" to people. For example, in a family trip:
*   Adults = 1 share (100%)
*   Children = 0.5 shares (50%)
The app automatically calculates the correct amount for everyone based on these weights.

**Q: Can I export my data?**
A: Yes, you can export group summaries to PDF and CSV (ideal for Excel/Sheets integration) in the group settings.

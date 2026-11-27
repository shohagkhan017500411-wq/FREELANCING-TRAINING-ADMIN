# FREELANCING TRAINING ADMIN

আলাদা অ্যাডমিন ওয়েবসাইট। Student website-এর পুরোনো localStorage/demo ডেটা স্বয়ংক্রিয়ভাবে এখানে আসবে না; Student website-কে পরে Supabase টেবিলগুলোর সঙ্গে যুক্ত করতে হবে।

## GitHub Pages চালু
1. Repository: `FREELANCING-TRAINING-ADMIN` খুলুন।
2. Settings → Pages-এ যান।
3. Build and deployment-এ `Deploy from a branch` নির্বাচন করুন।
4. Branch `main`, folder `/ (root)` নির্বাচন করে Save চাপুন।
5. Deploy শেষ হলে URL: https://shohagkhan017500411-wq.github.io/FREELANCING-TRAINING-ADMIN/

## Supabase সেটআপ
1. Supabase project: https://supabase.com/dashboard/project/mdkdgoytlfqumjfnqrgb
2. Authentication → Users-এ `shohagkhan017500411@gmail.com` দিয়ে অ্যাকাউন্ট তৈরি/নিশ্চিত করুন।
3. SQL Editor → New query খুলুন।
4. `supabase-setup.sql`-এর সম্পূর্ণ কোড paste করে Run করুন।
5. SQL চালানোর সময় Gmail account Auth-এ না থাকলে আগে account তৈরি করে SQL আবার Run করুন।
6. Admin site-এ ওই Gmail এবং তার Supabase password দিয়ে লগইন করুন।

Frontend-এ শুধু publishable key আছে। service_role বা secret key কখনো browser code-এ দেবেন না। Admin role database table এবং RLS policy দিয়ে যাচাই হয়।

## গুরুত্বপূর্ণ
বর্তমান student site-এর course purchase, chat, profile এবং schedule-এর কিছু অংশ localStorage/demo। সেগুলো Admin dashboard-এ দেখা যাবে না, যতক্ষণ না student site-কে এই database table-এ সংযুক্ত করা হয়। এই SQL তৈরি করে: admin_users, courses, payment_submissions, class_schedules, course_videos, messages।

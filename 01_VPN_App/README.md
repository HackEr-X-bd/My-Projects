

# 🔒 Project 01: Custom VPN Application

## 📝 Description
A secure and fast VPN application designed to protect user privacy and bypass network restrictions. 

## 🛠️ Tech Stack (Planned)
- **Backend/Protocol:** WireGuard / OpenVPN
- **Frontend (App):** Android (Kotlin/Java) or Python (Desktop)
- **Security:** AES-256 Encryption

## 🚧 Current Status
- [x] Project Idea & Planning
- [ ] Server Setup
- [ ] Client App Development
- [ ] Testing & Deployment

## 📌 How it works
(This section will be updated with code and architecture details as I build it).

## 🧪 Test Results (Initial Phase)
- **Status:** Successfully connected!
- **IP Change:** Yes (Original IP changed successfully).
- **Location:** Still showing Bangladesh (Dhaka). The app seems to be using a local proxy or Cloudflare WARP instead of international servers.
- **Next Goal:** Need to set up a real VPS server (like DigitalOcean or AWS) and configure WireGuard/OpenVPN for global server access.
# 🔐 VPN Project (Learning & Testing)

এই প্রজেক্টে আমি একটা থার্ড-পার্টি ওয়েবসাইট টুল ব্যবহার করে VPN সেটআপ করে টেস্ট করেছি।
উদ্দেশ্য ছিল VPN বাস্তবে কীভাবে কাজ করে তা হাতে-কলমে দেখা।

## 🛠️ ব্যবহৃত টুল
- টুল/ওয়েবসাইট: https://devyasin.online/ (টুলটির নির্মাতা: *নির্মাতার নাম এখানে লিখুন*)
- ডিভাইস: Android স্মার্টফোন

## 🧪 টেস্টের ফলাফল
| অবস্থা | আইপি লোকেশন (আনুমানিক) |
|--------|------------------------|
| VPN বন্ধ | রাজশাহী |
| VPN চালু | ঢাকা |

VPN চালু করলে আইপি লোকেশন বদলে যায়, অর্থাৎ ট্রাফিক অন্য সার্ভারের মাধ্যমে যাচ্ছে।
সার্ভারটি বাংলাদেশের ভেতরেই ছিল।

## 📚 যা শিখলাম
- VPN চালু হলে পাবলিক আইপি কীভাবে বদলায়
- আইপি জিওলোকেশন কীভাবে যাচাই করতে হয়

## 🚀 পরবর্তী পরিকল্পনা
- [ ] VPN-এর কাজের নিয়ম (টানেলিং, এনক্রিপশন) পড়া
- [ ] নেটওয়ার্কিং বেসিক শেখা (IP, DNS, TCP/UDP)
- [ ] কোনো থার্ড-পার্টি টুল ছাড়া নিজে কোড লিখে একটা সিম্পল VPN/টানেল বানানো

---
*"The best way to learn is to build and secure."*

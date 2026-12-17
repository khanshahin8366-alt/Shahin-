# SHAHIN ASSISTANT — Android Starter Project

এই repository-টি Shahin Assistant-এর একটি বিস্তৃত **starter scaffold**। এটি সব ঘোষিত ফিচারের সম্পূর্ণ বাস্তবায়ন নয়।

## এখন যেগুলো কাজ করে / চেষ্টা করে
- কালো-লাল Android UI
- অ্যাপ চালু হলে Text-to-Speech অভিবাদন (ডিভাইসে বাংলা TTS voice থাকলে বাংলা, নইলে English fallback)
- Android speech recognition intent দিয়ে বাংলা voice input
- Camera app খোলা
- ফোনের dialer-এ নম্বর দেওয়া (সরাসরি কল করে না)
- SMS draft Messages app-এ খোলা (ব্যবহারকারী নিজে দেখে পাঠাবেন)
- YouTube খোলা; না থাকলে web search
- Web search
- Alarm app-এর alarm list খোলা
- Settings screen খোলা
- GitHub Actions দিয়ে Debug APK build

## এখনো তৈরি হয়নি
- প্রকৃত conversational AI / ChatGPT integration
- নিরাপদ backend এবং API account integration
- ছবি/ভিডিও বোঝার AI vision
- ব্যাকগ্রাউন্ডে সবসময় শোনা
- floating overlay button
- সব অ্যাপের universal control
- স্বয়ংক্রিয় call/SMS পাঠানো
- পূর্ণ reminder, notes, translation, weather modules
- ব্যবহারকারীর অনুমতি/consent flow-এর বাইরে কোনো device control

এই ফিচারগুলোর জন্য আলাদা implementation, পরীক্ষা, Android permission এবং কিছু ক্ষেত্রে backend/API প্রয়োজন। কোনো API key সরাসরি GitHub-এ commit করবেন না।

## GitHub থেকে APK বানানো
1. ZIP extract করে repository-র সব ফাইল GitHub repository-তে upload করুন।
2. `Actions` tab খুলুন।
3. `Build Shahin Assistant APK` workflow চালান, অথবা `main`/`master` branch-এ push করুন।
4. workflow সফল হলে run-এর `Artifacts` অংশ থেকে `ShahinAssistant-debug-apk` ডাউনলোড করুন।

## Local build
প্রয়োজন: JDK 17, Android SDK Platform 35, Gradle 8.9, internet.

```bash
gradle --no-daemon assembleDebug
```

APK:
`app/build/outputs/apk/debug/app-debug.apk`

## Package
`com.shahin.assistant`

## Safety and privacy
Call action শুধু dialer খোলে। SMS action কেবল draft তৈরি করে; পাঠানোর আগে ব্যবহারকারীকে Messages app-এ নিশ্চিত করতে হয়। Camera অন্য camera app-এ যায়। অ্যাপটি গোপনে microphone/camera চালু রাখে না।

# PlayKorbo

ভিডিও প্লেয়ার ও ডাউনলোডার · Android 10+ · ARM64

**[সর্বশেষ APK ডাউনলোড করুন](https://github.com/DevMahfuzz/PlayKorbo-Updates/releases/latest/download/PlayKorbo.apk)**  ·  [সব রিলিজ](https://github.com/DevMahfuzz/PlayKorbo-Updates/releases)

## আপডেট নেবেন যেভাবে

১. প্রথমবার বা ৪.৩ ও তার আগের সংস্করণ থেকে আপডেট করতে উপরের APK ইনস্টল করুন। আগের অ্যাপ আনইনস্টল করার দরকার নেই।

২. ৪.৪ থেকে PlayKorbo চালু হলে নতুন সংস্করণ খোঁজে। নিজে দেখতে **Settings → Check for updates** চাপুন।

৩. আপডেট থাকলে **Download** চাপুন। ফাইল যাচাই হলে **Install** চাপুন এবং Android-এর নির্দেশনা অনুসরণ করুন। পরে করতে চাইলে **Later** চাপুন।

## Update channel

The [latest release manifest](https://github.com/DevMahfuzz/PlayKorbo-Updates/releases/latest/download/latest.next) and the [backup manifest](./latest.next) identify the current signed APK. The app checks the version, package name, byte count, SHA-256 and signing certificate before opening the system installer.

For each stable release, publish the matching `PlayKorbo.apk` and `latest.next` together under a new tag `v<versionName>`. Verify the assets, then update the backup manifest on `main`. Use a higher version code for every update.

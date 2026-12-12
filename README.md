# VoxelCraft 3D — Android APK Auto-Builder (बिना PC के APK बनाएँ!)

## सिर्फ़ मोबाइल से 3 मिनट में APK कैसे बनाएँ (100% फ्री — ₹0)
1. GitHub पर एक नया रिपॉजिटरी बनाएँ (नाम: `voxelcraft-android-apk`)।
2. इस ज़िप को अनज़िप करके इसकी सारी फाइलें (`package.json`, `capacitor.config.json`, `www/index.html`, `.github/workflows/build-apk.yml`) उस रिपॉजिटरी में अपलोड करें।
   *(ध्यान रखें: `.github/workflows/build-apk.yml` सही पाथ पर होनी चाहिए — GitHub में Add file → Create new file करके नाम `.github/workflows/build-apk.yml` लिखकर पेस्ट करना सबसे आसान है।)*
3. रिपॉजिटरी के ऊपर **Actions** टैब में जाएँ → **Build VoxelCraft 3D Android APK** पर क्लिक करें → (अपने आप चल रहा होगा, वरना **Run workflow** दबाएँ)।
4. 3–4 मिनट में हरा ✓ टिक आते ही उस रन पर क्लिक करें और नीचे **Artifacts → VoxelCraft-3D-APK** डाउनलोड कर लें!
5. डाउनलोड हुई ज़िप से `app-debug.apk` निकालकर अपने Android फोन में इंस्टॉल करें।

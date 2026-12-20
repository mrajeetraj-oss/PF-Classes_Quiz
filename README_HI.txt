PF CLASSES Quiz – Android Project
==================================

यह Android WebView ऐप आपकी दी हुई वेबसाइट को ऑनलाइन खोलता है:
https://quiz-app-a1bbbb.netlify.app/

ऐप का नाम: PF CLASSES Quiz
पैकेज ID: in.pfclasses.quiz
ओरिएंटेशन: Portrait

महत्वपूर्ण:
- यह ONLINE संस्करण है। क्विज़ चलाने के लिए इंटरनेट आवश्यक है।
- यह प्रोजेक्ट वेबसाइट को ऐप के अंदर खोलता है; प्रश्न/वेबसाइट की सामग्री ऐप में offline bundle नहीं की गई है।
- APK बनाने के लिए Android Studio और Android SDK (API 35) की आवश्यकता होगी।

APK बनाने के चरण:
1. Android Studio में यह पूरा प्रोजेक्ट खोलें।
2. Gradle Sync पूरा होने दें।
3. Build > Build Bundle(s) / APK(s) > Build APK(s) चुनें।
4. APK सामान्यतः app/build/outputs/apk/debug/app-debug.apk में बनेगा।

बदलाव:
- ऐप का नाम strings.xml में बदला जा सकता है।
- वेबसाइट का URL MainActivity.java में APP_URL में है।
- ऐप आइकन जोड़ने के लिए Android Studio के Image Asset विकल्प का उपयोग करें।

यह source project है, पहले से compiled APK नहीं।

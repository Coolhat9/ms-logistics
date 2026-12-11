MS LOGISTICS - APNI WEBSITE (GITHUB PAR) LIVE KARNE KE STEPS
=============================================================
Ye website har aane wale ko apna account banane deti hai. Har account ka data alag aur private hota hai.
Koi bhi doosre account ki bookings nahi dekh sakta.

GitHub sirf website ki files rakhta hai (free). Logon ka data aur login Firebase (Google) mein rehta hai (free se shuru).
Dono chahiye. Pehle Firebase, phir GitHub.

STEP 1: FIREBASE PROJECT
1. console.firebase.google.com par Google account se login karein.
2. "Create a project", naam likhein (jaise ms-logistics), Analytics band kar dein.

STEP 2: LOGIN ON KAREIN
Build > Authentication > Get started > "Sign-in method" > "Email/Password" ko Enable karein.

STEP 3: DATA KI JAGAH
1. Build > Firestore Database > Create database. Location: Mumbai ya Delhi. "Production mode".
2. "Rules" tab mein purana text mita kar firestore.rules ka poora text paste karein, "Publish" dabayein.
   Ye rules har banday ko sirf apna data dekhne dete hain.

STEP 4: SETTINGS COPY KAREIN
1. Gear icon > Project settings > General > "Your apps" > Web icon (</>) > naam likhein > Register.
2. Jo firebaseConfig dikhe, uski values firebase-config.js mein PASTE_... ki jagah daal dein (Notepad mein).

STEP 5: GITHUB PAR WEBSITE LAGAYEIN
1. github.com par free account banayein.
2. Upar "+" > "New repository". Naam: ms-logistics. "Public" chunein. "Create repository".
3. "uploading an existing file" link dabayein.
4. Zip ko extract karein aur folder ke ANDAR ki sab files (index.html, firebase-config.js, icons waghaira) drag karke chhor dein.
   Folder khud nahi, uski files. Neeche "Commit changes" dabayein.
5. Repository ke Settings > Pages > "Build and deployment" > Source: "Deploy from a branch" > Branch: main, folder: / (root) > Save.
6. 1-2 minute baad wahin Pages par aap ka link aa jata hai, jaise https://AAPKA-NAAM.github.io/ms-logistics/

STEP 6: ZAROORI - LINK KO ALLOW KAREIN
Firebase > Authentication > Settings > Authorized domains > "Add domain".
Likhein: AAPKA-NAAM.github.io (bina https:// aur bina /ms-logistics ke).
Ye na karein to login nahi chalega.

STEP 7: TEST
Apna link kholein, "Account banayein" se apna account banayein, ek booking likhein.
Phir kisi aur email se doosra account banakar dekhein: wo aap ki booking nahi dekhega.

STEP 8: LOGON KO LINK DEIN
Apna GitHub link WhatsApp par bhej dein. Har banda khud "Account banayein" dabata hai.
Phone par: Chrome menu > "Add to Home screen". iPhone Safari: Share > "Add to Home Screen".

ACCOUNT TAB (har banday ke liye)
- Profile: apne business ka naam, phone, address. Ye bilty aur receipt par chhapta hai.
- Trash: delete ki hui booking pehle Trash mein jati hai, wahan se wapas la sakte hain ya hamesha ke liye delete.
- Backup: apni saari bookings ki file download karein (har hafte), aur zaroorat par wapas dalein.
- Account delete: apna account aur sara data khatam.

ZAROORI BAATEIN
- Firebase console mein aap (project ke malik) ko technically sab accounts ka data nazar aa sakta hai.
  App ke andar koi kisi ka nahi dekh sakta. Agar doosron ke liye service chalate hain to unhein ye saaf bata dein
  aur apni privacy policy likh lein.
- Free plan (Firebase Spark) ki roz ki limit hai (kuch hazaar users tak theek). Zyada log aayein to Firebase "Blaze" plan
  lagana pad sakta hai, jisme istemal ke hisaab se paisa lagta hai.
- GitHub free mein repository Public rehti hai, yani files sab ko nazar aati hain. Isme Firebase ki settings hoti hain,
  jo chhupane wali cheez nahi hain. Hifazat firestore.rules se hoti hai. Koi password ya secret key is folder mein na rakhein.
- Password bhool jaye to login page par "Password bhool gaye?" se email par reset link jata hai.
- Jab tak firebase-config.js mein PASTE_... likha hai, app sirf us device par save karti hai (test ke liye).

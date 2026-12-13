ইশরার ডায়েরি — উন্নত সংস্করণ
================================

GitHub Pages-এ প্রকাশ
1. ZIP ফাইলটি Extract করো।
2. GitHub repository-র root folder-এ সব ফাইল upload/replace করো।
3. Settings → Pages → Deploy from a branch → main → /(root) → Save।
4. প্রকাশিত link Android Chrome-এ খুলে menu → Install app চাপো।

নতুন সুবিধা
- নতুন Dashboard, দৈনিক greeting ও ব্যবহার-পরিসংখ্যান
- Light/Dark theme toggle
- সব স্মৃতি একসাথে দেখা, mood filter, লেখা খোঁজা ও প্রিয় স্মৃতি
- বড় স্ক্রিন ও মোবাইলের জন্য responsive layout
- ছবি, ভিডিও ও আঁকা সংরক্ষণ; পুরোনো IndexedDB database একই রাখা হয়েছে
- Backup/Restore এবং offline service worker cache

গুরুত্বপূর্ণ ডেটা নোট
- আগের সংস্করণের IndexedDB database-এর নাম ও store অপরিবর্তিত রাখা হয়েছে, তাই একই browser ও একই origin-এ আগের এন্ট্রি থাকার কথা।
- Browser data clear করলে বা app-এর site data মুছে ফেললে লোকাল ডায়েরি হারাতে পারে। নিয়মিত Backup নিয়ে Google Drive/iCloud-এ রাখবে।
- ফোন বদলালে বা browser বদলালে JSON Backup Restore করতে হবে।
- GitHub Pages-এ upload করার আগে নিজের repository-র পুরোনো ফাইলগুলোর backup রেখে দাও।

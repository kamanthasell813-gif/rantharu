රන්තරු ක්‍රීඩා සමාජ PWA - Online දාන හැටි
=========================================

ෆයිල්:  index.html, manifest.webmanifest, sw.js, icons/ (සියල්ල එකම folder එකේ)
ඔබේ cricket scorer ෆයිල් එකත් (cricket-scorer.html) මේ folder එකේම දාන්න. එවිට Settings වල
display link එක  https://ඔබේ-link/cricket-scorer.html#display-...  විදියට වැඩ කරයි.

A) GitHub Pages (නොමිලේ, ෆෝන් එකෙන් හෝ laptop එකෙන්)
 1. github.com හි account එකක් හදන්න -> New repository (නම: rantharu, Public).
 2. "Add file > Upload files" වලින් ඉහත ෆයිල් සහ icons folder එක upload කරන්න -> Commit.
 3. Settings > Pages > Branch: main / (root) > Save.
 4. විනාඩියකින් ලින්ක් එක ලැබේ:  https://ඔබේනම.github.io/rantharu/
 5. එය සාමාජිකයන්ට යවන්න. Chrome වල "Install app" හෝ menu > "Add to Home screen".
    iPhone: Safari > Share > Add to Home Screen.

B) Firebase Hosting (Firebase දැමීමේදී මෙයම පාවිච්චි කළ හැක - laptop ඕන)
 1. npm i -g firebase-tools ; firebase login ; firebase init hosting (public folder = මේ folder)
 2. firebase deploy

අලුත් වෙනස්කමක් දාන විට (සාමාජිකයන්ට auto update):
 1. index.html අලුත් එකෙන් මාරු කරන්න.
 2. sw.js එකේ  const CACHE='rsc-v1'  ->  'rsc-v2' (ඊළඟ වතාවට v3 ...) ලෙස වෙනස් කරන්න.
 3. නැවත upload / deploy කරන්න.
 4. සාමාජිකයන් app එක ඇරි විට "අලුත් version එකක් ඇත - යාවත්කාලීන කරන්න" ලෙස පෙනේ.

සැලකිය යුතුයි:
 - HTTPS ලින්ක් එකකින් පමණක් install/offline/voice/location වැඩ කරයි (file:// වලින් නොවේ).
 - දත්ත තවමත් එක් එක් උපාංගයේ browser එකේ පමණයි. උපාංග අතර බෙදා ගැනීමට Firebase ඕන.
 - PWA එකෙන් screenshot සැබෑවටම අවහිර කළ නොහැක (APK වලින් පමණි).


==============================================
CLOUD SYNC (Firebase) - අදියර 1
==============================================
1) Firebase console -> Build -> Firestore Database -> "Rules" tab.
   firestore.rules ගොනුවේ ඇති සියල්ල copy කරලා paste කරලා "Publish" ඔබන්න.
   (මේ rules පරීක්ෂණ සඳහා පමණි; 2027-01-04 දක්වා පමණක් ක්‍රියා කරයි.
    ඇත්ත සාමාජික දත්ත දමන්න කලින් ආරක්ෂිත rules (අදියර 2) දාන්න ඕනේ.)
2) App එක GitHub Pages වල upload කරන්න (ඉහත පියවර).
3) පළමුවෙන්ම ඇරෙන phone/laptop එකේ දත්ත cloud එකට යනවා (bootstrap).
   ඉන්පසු අනෙක් උපාංග cloud එකෙන් දත්ත ගන්නවා.
4) පහළ වම් කෙළවරේ පොඩි තිතක්: කොළ = online, තැඹිලි = offline.

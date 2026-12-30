# صدى النصل

لعبة متصفح صوتية: أنت محارب ساموراي أعمى، تسمع السيف وهو يشق الهواء نحوك فتصده في لحظته ومن جهته. تُلعب بالسماعات، والشاشة سوداء أثناء القتال.

## التشغيل

اللعبة ملف واحد هو `index.html`، بلا خطوات بناء. حساس الحركة يحتاج إلى فتح الصفحة عبر HTTPS.

## التحكم

- **سحب الإصبع:** اسحب نحو الجهة التي تأتي منها الضربة. أعلى الشاشة أمامك وأسفلها خلفك.
- **تحريك الجوال:** ادفع الجوال بنقرة سريعة نحو جهة الضربة.
- **لوحة المفاتيح:** الأسهم أو WASD للجهات الأربع، و Q E Z C للجهات المائلة.

## أماكن التعديل في الكود

| ما تريد تعديله | الموضع في `index.html` |
|---|---|
| السرعة والجهات والنوافذ لكل موجة | الدالة `level` |
| حكم الصد (التوقيت والزاوية) | الدالة `judge` |
| النقاط والسلسلة | الدالة `parry` |
| حساسية السحب | الثابت `SW` |
| صوت النصل | الدالة `bladeMono` |
| صوت التحام السيوف | الدالة `clash` |
| ارتدادات الفناء حول اللاعب | الدالة `yardIR` |

## المصدر الصوتي

الاتجاهات مبنية على قياسات MIT KEMAR:
Bill Gardner and Keith Martin, *HRTF Measurements of a KEMAR Dummy-Head Microphone*, MIT Media Lab, 1994.

التسجيلات كلها برخصة CC0، عُدّلت ومُزجت للعبة:

- التحام السيوف: [sword against sword](https://freesound.org/people/Fenodyrie/sounds/568790/)، تسجيل Fenodyrie.
- الطبل: [Dagu](https://freesound.org/people/sazanami12/sounds/856549/)، تسجيل sazanami12.
- الغونغ: [gong hit loud close](https://freesound.org/people/thma/sounds/245878/)، تسجيل thma.
- النهر: [Stream River Water Up Close](https://freesound.org/people/jackthemurray/sounds/433589/)، تسجيل jackthemurray.
- بقية الخطوات والماء والخشب والصراصير: Kenney وOpenGameArt وFreesound، عبر حزمتي npm: `sfxbrew` و`game-sound-effects`.

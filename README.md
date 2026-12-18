<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>درب التحدّي | المسابقة السودانية المباشرة</title>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
<style>
:root {
--bg-primary: #0F172A;
--bg-secondary: #1E293B;
--text-primary: #F8FAFC;
--text-secondary: #94A3B8;
--accent-primary: #3B82F6;
--accent-secondary: #EC4899;
--success: #10B981;
--warning: #F59E0B;
--error: #EF4444;
}

body {
font-family: 'Cairo', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
background: radial-gradient(circle at 12% 8%, rgba(16,185,129,.20), transparent 28%), radial-gradient(circle at 90% 92%, rgba(246,200,95,.16), transparent 30%), linear-gradient(145deg, #071b1a 0%, #102c2b 48%, #101827 100%);
color: var(--text-primary);
min-height: 100vh;
margin: 0;
display: flex;
justify-content: center;
align-items: center;
box-sizing: border-box;
padding: 1rem;
}

.container {
width: 100%;
max-width: 600px;
background: linear-gradient(160deg, rgba(30,41,59,.97), rgba(13,36,35,.98));
border: 1px solid rgba(246,200,95,.28);
border-radius: 24px;
padding: 2rem;
box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.5);
text-align: center;
}

h1 {
font-size: 2.2rem;
margin-bottom: 0.5rem;
background: linear-gradient(45deg, #F6C85F, #36C99A, #60A5FA);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
}

p {
color: var(--text-secondary);
margin-bottom: 2rem;
}

.btn {
background: linear-gradient(135deg, var(--accent-primary), var(--accent-secondary));
color: white;
border: none;
padding: 1rem 2.5rem;
font-size: 1.15rem;
font-weight: bold;
border-radius: 9999px;
cursor: pointer;
width: 100%;
margin-bottom: 1rem;
box-shadow: 0 4px 15px rgba(59, 130, 246, 0.3);
transition: transform 0.2s, box-shadow 0.2s;
}

.btn:hover {
transform: translateY(-2px);
box-shadow: 0 6px 20px rgba(59, 130, 246, 0.4);
}

.btn-outline {
background: transparent;
border: 2px solid var(--accent-primary);
color: var(--text-primary);
}

.btn-outline:hover {
background: rgba(59, 130, 246, 0.1);
}

input {
width: calc(100% - 2rem);
padding: 1rem;
border-radius: 12px;
border: 2px solid #334155;
background: #0F172A;
color: white;
font-size: 1.2rem;
text-align: center;
margin-bottom: 1rem;
outline: none;
}

input:focus {
border-color: var(--accent-primary);
}

.screen {
display: none;
}

.active {
display: block;
animation: fadeIn 0.5s;
}

@keyframes fadeIn {
from { opacity: 0; transform: translateY(10px); }
to { opacity: 1; transform: translateY(0); }
}

.room-code {
font-size: 3.5rem;
font-weight: 900;
color: var(--accent-primary);
letter-spacing: 12px;
margin: 2rem 0;
background: rgba(15, 23, 42, 0.8);
padding: 1rem;
border-radius: 16px;
border: 2px dashed var(--accent-primary);
cursor: pointer;
}

#timer {
font-size: 3rem;
font-weight: bold;
color: var(--text-primary);
margin: 1rem 0;
width: 100px;
height: 100px;
border-radius: 50%;
border: 4px solid var(--accent-primary);
display: flex;
justify-content: center;
align-items: center;
margin-left: auto;
margin-right: auto;
transition: all 0.3s;
}

.warning {
border-color: var(--error) !important;
color: var(--error) !important;
animation: pulse 1s infinite;
}

@keyframes pulse {
0% { transform: scale(1); }
50% { transform: scale(1.05); }
100% { transform: scale(1); }
}

.options-grid {
display: grid;
grid-template-columns: 1fr;
gap: 1rem;
margin-top: 2rem;
}

.option-btn {
background: var(--bg-primary);
border: 2px solid #334155;
color: white;
padding: 1.2rem;
border-radius: 16px;
font-size: 1.2rem;
cursor: pointer;
transition: all 0.2s;
}

.option-btn:disabled { opacity:.65; cursor:default; }
.option-btn:hover {
border-color: var(--accent-primary);
background: #1E293B;
}

.score-bar {
background: #0F172A;
padding: 1rem;
border-radius: 12px;
margin-bottom: 1rem;
display: flex;
justify-content: space-around;
}

.winner-display {
font-size: 2rem;
font-weight: bold;
margin: 2rem 0;
color: var(--success);
}

.prize-wheel {
width: 150px;
height: 150px;
border-radius: 50%;
background: conic-gradient(
#FF6B6B 0deg 36deg, #4ECDC4 36deg 72deg, #FFE66D 72deg 108deg,
#1A535C 108deg 144deg, #FF6B6B 144deg 180deg, #4ECDC4 180deg 216deg,
#FFE66D 216deg 252deg, #1A535C 252deg 288deg, #FF6B6B 288deg 324deg, #4ECDC4 324deg 360deg
);
margin: 2rem auto;
display: flex;
justify-content: center;
align-items: center;
font-size: 2.5rem;
font-weight: bold;
color: white;
text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
box-shadow: 0 0 20px rgba(0,0,0,0.5);
transition: transform 3s cubic-bezier(0.2, 0.8, 0.2, 1);
}


.eyebrow{color:#F6C85F;font-weight:800;letter-spacing:1px;margin-bottom:.5rem}
.subtitle{margin-top:0;line-height:1.8}
.field-label{display:block;text-align:right;color:#D7E5DE;margin:.5rem .25rem;font-weight:700}
select{width:100%;box-sizing:border-box;padding:.95rem;margin-bottom:1rem;border-radius:12px;border:2px solid #334155;background:#0F172A;color:white;font-size:1rem;text-align:center}
.btn-withdraw:hover{background:rgba(239,68,68,.12)}
.quiz-meta{display:flex;justify-content:space-between;gap:.5rem;color:#F6C85F;font-size:.9rem;font-weight:800;margin:.6rem 0}
.question-card{background:rgba(7,27,26,.65);border:1px solid rgba(246,200,95,.22);border-radius:18px;padding:1rem}
.small-note{font-size:.85rem;line-height:1.7;color:#B7C8C0;margin:.5rem 0 1rem}
@media (max-width: 600px) {
body { padding: 0.5rem; }
.container { padding: 1.5rem; }
h1 { font-size: 1.6rem; }
.room-code { font-size: 2rem; }
}
</style>
</head>
<body>

<div class="container">
<script>
const firebaseConfig = {
  apiKey: "AIzaSyAEckZjeT--i3S2GYH5HPrjleqC-P5QzIk",
  authDomain: "trip-quiz-2026.firebaseapp.com",
  projectId: "trip-quiz-2026",
  storageBucket: "trip-quiz-2026.firebasestorage.app",
  messagingSenderId: "2632564625",
  appId: "1:2632564625:web:b3c33a8a3833e16ede2430",
  measurementId: "G-3T9VMKX1E5"
};

if (!firebase.apps.length) {
  firebase.initializeApp(firebaseConfig);
}
const db = firebase.firestore();
</script>

<div id="screen-home" class="screen active">
<div class="eyebrow">🇸🇩 تحدّي المعرفة السودانية والعامة</div>
<h1>درب التحدّي</h1>
<p class="subtitle">ثقافة سودانية، تراث، تاريخ، رياضة، فن، أمثال، ألغاز ومعلومات عامة… فريق ضد فريق!</p>
<input type="text" id="host-name" placeholder="أدخل اسم فريقك">
<label class="field-label" for="quiz-category">اختار نوع التحدّي</label>
<select id="quiz-category">
<option value="all">خلطة سودانية متنوعة – من كل حاجة</option>
<option value="السودان">السودان والجغرافيا</option>
<option value="التراث">التراث والأكل والعادات</option>
<option value="التاريخ">التاريخ والحضارة</option>
<option value="الرياضة">الرياضة السودانية</option>
<option value="الفن">الفن والموسيقى</option>
<option value="اللغة">الكلام السوداني والأمثال</option>
<option value="ألغاز">ألغاز وذكاء</option>
<option value="معلومات">معلومات عامة</option>
</select>
<p class="small-note">كل جولة 15 سؤالاً عشوائياً، 20 ثانية للسؤال، والإجابة الصحيحة = 10 نقاط.</p>
<button class="btn" onclick="createRoom()">إنشاء غرفة جديدة</button>
<button class="btn btn-outline" onclick="showScreen('screen-join')">الانضمام لغرفة</button>
</div>

<div id="screen-join" class="screen">
<h1>انضمام للمسابقة</h1>
<p>أدخل كود الغرفة المكون من 4 أرقام</p>
<input type="text" id="join-name" placeholder="أدخل اسم فريقك">
<input type="text" id="room-code-input" placeholder="0 0 0 0" maxlength="4">
<button class="btn" onclick="joinRoom()">الدخول للغرفة</button>
<button class="btn btn-outline" onclick="showScreen('screen-home')">الرجوع</button>
</div>

<div id="screen-waiting" class="screen">
<h1>بانتظار الفريق الآخر...</h1>
<p>شارك هذا الكود مع الفريق المنافس للبدء</p>
<div class="room-code" id="display-code" onclick="copyCode()">---</div>
<p id="player-count">جاري الاتصال...</p>
</div>

<div id="screen-quiz" class="screen">
<div class="score-bar">
<span>فريقك: <strong id="my-score">0</strong></span>
<span>الخصم: <strong id="opp-score">0</strong></span>
</div>
<div class="quiz-meta"><span id="question-counter">السؤال 1 من 15</span><span id="question-category">التحدّي</span></div>
<div id="timer">20</div>
<div class="question-card"><h2 id="question-text">تحميل السؤال...</h2></div>
<div class="options-grid" id="options-container"></div>
<button class="btn btn-outline" id="withdraw-btn" onclick="withdrawFromGame()" style="border-color:#EF4444;color:#FCA5A5;margin-top:1rem">🚪 انسحاب من اللعبة</button>
</div>

<div id="screen-result" class="screen">
<h1>النتيجة النهائية</h1>
<div class="winner-display" id="winner-text">بانتظار النتيجة...</div>
<div class="prize-wheel" id="prize-number">?</div>
<button class="btn" id="claim-prize-btn" onclick="claimPrize()" style="display: none;">استلام الجائزة!</button>
</div>
</div>

<script>
const questionBank = [
{cat:"السودان",type:"جغرافيا",q:"ما عاصمة السودان؟",options:["الخرطوم","بورتسودان","كسلا","الأبيض"],a:0},
{cat:"السودان",type:"جغرافيا",q:"أي مدينة سودانية تقع على ساحل البحر الأحمر؟",options:["نيالا","بورتسودان","سنار","الدمازين"],a:1},
{cat:"السودان",type:"جغرافيا",q:"ما النهران اللذان يلتقيان في الخرطوم؟",options:["النيل الأزرق والنيل الأبيض","النيل والعطبرة","الرهد والدندر","النيل والبحر الأحمر"],a:0},
{cat:"السودان",type:"جغرافيا",q:"في أي ولاية تقع أهرامات مروي؟",options:["ولاية نهر النيل","ولاية الجزيرة","ولاية كسلا","ولاية البحر الأحمر"],a:0},
{cat:"السودان",type:"جغرافيا",q:"بماذا تشتهر كسلا في منظرها الطبيعي؟",options:["جبل التاكا","جبل مرة","جبل البركل","جبل أولياء"],a:0},
{cat:"السودان",type:"جغرافيا",q:"أين تقع محمية الدندر؟",options:["شرق السودان","شمال دارفور","ولاية الخرطوم","غرب كردفان"],a:0},
{cat:"السودان",type:"جغرافيا",q:"أي مدينة سودانية تشتهر بالميناء البحري الرئيسي؟",options:["بورتسودان","الأبيض","كوستي","سنجة"],a:0},
{cat:"السودان",type:"صح أم خطأ",q:"صح أم خطأ: سواكن مدينة تاريخية على ساحل البحر الأحمر.",options:["صح","خطأ"],a:0},
{cat:"التراث",type:"مطبخ سوداني",q:"ما اسم الخبز السوداني الرقيق المصنوع غالباً من الذرة؟",options:["الكسرة","الفتة","الرقاق","التميس"],a:0},
{cat:"التراث",type:"مشروبات",q:"ما المشروب المعروف بلونه الأحمر ويُحضّر من الكركديه؟",options:["الحلو مر","الكركدي","الآبري","التبلدي"],a:1},
{cat:"التراث",type:"عادات",q:"ما اسم أداة تحضير القهوة السودانية؟",options:["الجبنة","البراد","الدلو","المصفاة"],a:0},
{cat:"التراث",type:"مطبخ سوداني",q:"أي مما يلي من أشهر أكلات الفطور السوداني؟",options:["الفول","السوشي","الباييلا","التاكو"],a:0},
{cat:"التراث",type:"تراث",q:"ما اسم رقصة شعبية سودانية معروفة في جبال النوبة؟",options:["الكمبلا","الدبكة","الفلامنكو","السالسا"],a:0},
{cat:"التراث",type:"صح أم خطأ",q:"صح أم خطأ: الجبنة اسم لأداة تحضير القهوة في السودان.",options:["صح","خطأ"],a:0},
{cat:"التاريخ",type:"تاريخ",q:"في أي عام نال السودان استقلاله؟",options:["1956","1945","1969","1972"],a:0},
{cat:"التاريخ",type:"حضارة",q:"ما اسم المملكة القديمة المرتبطة بأهرامات مروي؟",options:["مملكة كوش","مملكة سبأ","مملكة الأنباط","مملكة قرطاج"],a:0},
{cat:"التاريخ",type:"تاريخ",q:"ما اسم السلطنة التاريخية التي اتخذت سنار مركزاً لها؟",options:["سلطنة الفونج","سلطنة عُمان","الدولة الأموية","الدولة الفاطمية"],a:0},
{cat:"التاريخ",type:"حضارة",q:"أي موقع أثري سوداني يرتبط بالملك تهارقا؟",options:["جبل البركل","أهرامات الجيزة","البتراء","قرطاج"],a:0},
{cat:"التاريخ",type:"تاريخ",q:"ما اسم الثورة التي ارتبطت بالإمام محمد أحمد المهدي؟",options:["الثورة المهدية","الثورة الفرنسية","الثورة الصناعية","ثورة 1919"],a:0},
{cat:"التاريخ",type:"صح أم خطأ",q:"صح أم خطأ: استقل السودان عام 1956.",options:["صح","خطأ"],a:0},
{cat:"الرياضة",type:"كرة قدم",q:"في أي عام فاز السودان بكأس الأمم الإفريقية لكرة القدم؟",options:["1970","1986","1998","2008"],a:0},
{cat:"الرياضة",type:"كرة قدم",q:"ما الناديان المعروفان بالتنافس الكروي الكبير في أم درمان؟",options:["الهلال والمريخ","الأهلي والزمالك","ليفربول ومانشستر","برشلونة وريال مدريد"],a:0},
{cat:"الرياضة",type:"كرة قدم",q:"كم لاعباً يبدأ به فريق كرة القدم داخل الملعب؟",options:["11","9","10","12"],a:0},
{cat:"الرياضة",type:"صح أم خطأ",q:"صح أم خطأ: فاز السودان بكأس الأمم الإفريقية عام 1970.",options:["صح","خطأ"],a:0},
{cat:"الفن",type:"موسيقى",q:"من الفنان السوداني المعروف بلقب فنان أفريقيا؟",options:["محمد وردي","عبد الحليم حافظ","صباح فخري","فريد الأطرش"],a:0},
{cat:"الفن",type:"موسيقى",q:"من صاحب أغنية «إزيكم كيفنكم» المشهورة؟",options:["سيد خليفة","محمد الأمين","الكابلي","أبو عركي البخيت"],a:0},
{cat:"الفن",type:"موسيقى",q:"أي فرقة سودانية نسائية اشتهرت باسم البلابل؟",options:["البلابل","الأصدقاء","العقد الفريد","طيور الجنة"],a:0},
{cat:"اللغة",type:"كلام سوداني",q:"في الكلام السوداني الدارج، كلمة «زول» تعني غالباً:",options:["شخص أو إنسان","شارع","طعام","سيارة"],a:0},
{cat:"اللغة",type:"كلام سوداني",q:"ما المقصود بكلمة «هسع» في اللهجة السودانية؟",options:["الآن","غداً","أمس","بعد سنة"],a:0},
{cat:"اللغة",type:"كلام سوداني",q:"ماذا تعني كلمة «كدي» في استعمال سوداني شائع؟",options:["من فضلك/لحظة أو جرّب","بعيد جداً","مستحيل","انتهى الأمر"],a:0},
{cat:"اللغة",type:"مثل",q:"أكمل المثل: «الماعندو قديم…»",options:["ما عندو جديد","ما عندو بيت","ما عندو طريق","ما عندو كلام"],a:0},
{cat:"ألغاز",type:"لغز",q:"شيء كلما أخذت منه كبر، ما هو؟",options:["الحفرة","البحر","الظل","الكتاب"],a:0},
{cat:"ألغاز",type:"لغز",q:"له أسنان ولا يعض، ما هو؟",options:["المشط","الأسد","التمساح","المنشار"],a:0},
{cat:"ألغاز",type:"لغز",q:"ما الشيء الذي يكتب ولا يقرأ؟",options:["القلم","الطالب","المعلم","الكتاب"],a:0},
{cat:"ألغاز",type:"لغز",q:"ما العدد التالي: 2، 4، 8، 16، ؟",options:["32","24","18","20"],a:0},
{cat:"معلومات",type:"علوم",q:"كم عدد ألوان قوس قزح التقليدية؟",options:["7","5","6","8"],a:0},
{cat:"معلومات",type:"علوم",q:"ما الكوكب المعروف بالكوكب الأحمر؟",options:["المريخ","الزهرة","زحل","عطارد"],a:0},
{cat:"معلومات",type:"علوم",q:"ما العضو الذي يضخ الدم في جسم الإنسان؟",options:["القلب","الرئة","الكبد","المعدة"],a:0},
{cat:"معلومات",type:"جغرافيا",q:"ما أكبر محيط على سطح الأرض؟",options:["المحيط الهادئ","الأطلسي","الهندي","المتجمد الشمالي"],a:0},
{cat:"معلومات",type:"صح أم خطأ",q:"صح أم خطأ: النحل يساعد في تلقيح كثير من النباتات.",options:["صح","خطأ"],a:0},
{cat:"السودان",type:"جغرافيا",q:"ما عاصمة ولاية الجزيرة؟",options:["ود مدني","سنار","كسلا","ربك"],a:0},
{cat:"السودان",type:"جغرافيا",q:"أي مدينة تُعرف بمدينة الحديد والنار؟",options:["عطبرة","دنقلا","الأبيض","الجنينة"],a:0},
{cat:"السودان",type:"جغرافيا",q:"في أي ولاية تقع مدينة دنقلا؟",options:["الشمالية","نهر النيل","كسلا","النيل الأبيض"],a:0},
{cat:"السودان",type:"جغرافيا",q:"ما اسم الجبل البركاني الشهير في دارفور؟",options:["جبل مرة","جبل التاكا","جبل البركل","جبل أولياء"],a:0},
{cat:"السودان",type:"جغرافيا",q:"أي مدينة تقع عند ملتقى النيلين؟",options:["الخرطوم","شندي","مدني","سنار"],a:0},
{cat:"السودان",type:"مناطق",q:"مدينة الدمازين هي عاصمة أي ولاية؟",options:["النيل الأزرق","سنار","القضارف","الجزيرة"],a:0},
{cat:"السودان",type:"جغرافيا",q:"ما الولاية السودانية التي تشتهر بإنتاج السمسم؟",options:["القضارف","البحر الأحمر","الشمالية","الخرطوم"],a:0},
{cat:"السودان",type:"جغرافيا",q:"أين تقع مدينة نيالا؟",options:["جنوب دارفور","شمال كردفان","النيل الأبيض","كسلا"],a:0},
{cat:"السودان",type:"جغرافيا",q:"أي مدينة سودانية تقع على النيل الأبيض؟",options:["كوستي","بورتسودان","كسلا","حلفا"],a:0},
{cat:"التراث",type:"مطبخ سوداني",q:"ما المكوّن الأساسي للعصيدة السودانية في صورتها الشائعة؟",options:["دقيق الذرة أو الدخن","الأرز","البطاطس","القمح الكامل فقط"],a:0},
{cat:"التراث",type:"مشروبات",q:"ما اسم المشروب السوداني التقليدي المرتبط بشهر رمضان ويُحضّر من الذرة؟",options:["الحلو مُر","السوبيا","التمر هندي","السحلب"],a:0},
{cat:"التراث",type:"عادات",q:"ماذا يُقدَّم غالباً للضيف في القهوة السودانية؟",options:["القهوة مع التمر أو الحلويات","الشوربة","الخبز فقط","العصير المثلج فقط"],a:0},
{cat:"التراث",type:"أكلات",q:"ما الاسم الشائع لطبق سوداني من اللحم المجفف؟",options:["الشَرموط","الكشري","المندي","المقلوبة"],a:0},
{cat:"التراث",type:"أدوات",q:"ما الأداة التقليدية التي تُستخدم لدق البن في السودان؟",options:["الفندك","الرحاية","المنخل","الكانون"],a:0},
{cat:"التراث",type:"عادات",q:"ما الاسم الذي يُطلق على مجلس القهوة السوداني التقليدي؟",options:["الجبنة","الديوان","المندرة","الليوان"],a:0},
{cat:"التراث",type:"صح أم خطأ",q:"صح أم خطأ: التبلدي من الأشجار المعروفة في السودان.",options:["صح","خطأ"],a:0},
{cat:"التراث",type:"أكلات",q:"أي من هذه الأطعمة يُصنع غالباً من الذرة المخمرة؟",options:["الكسرة","السمبوسة","المعكرونة","الفطائر"],a:0},
{cat:"التاريخ",type:"تاريخ",q:"ما اسم العاصمة التاريخية لمملكة الفونج؟",options:["سنار","مروي","دنقلا","سواكن"],a:0},
{cat:"التاريخ",type:"حضارة",q:"ما الحضارة القديمة التي ارتبطت بمدينة كرمة؟",options:["حضارة كرمة","الحضارة الرومانية","الحضارة الإغريقية","حضارة قرطاج"],a:0},
{cat:"التاريخ",type:"آثار",q:"أين يقع معبد النقعة الأثري؟",options:["ولاية نهر النيل","ولاية الجزيرة","ولاية كسلا","ولاية الخرطوم"],a:0},
{cat:"التاريخ",type:"تاريخ",q:"من القائد المرتبط بتحرير الخرطوم في التاريخ السوداني؟",options:["الإمام المهدي","محمد علي باشا","رابح الزبير","عثمان دقنة"],a:0},
{cat:"التاريخ",type:"تاريخ",q:"ما اسم الميناء التاريخي المعروف على ساحل البحر الأحمر؟",options:["سواكن","سنار","الأبيض","الرهد"],a:0},
{cat:"التاريخ",type:"حضارة",q:"ما الاسم الذي أُطلق على ملوك مملكة كوش في بعض الفترات؟",options:["ملوك كوش","الفراعنة البطالمة","القياصرة","الأكاسرة"],a:0},
{cat:"التاريخ",type:"صح أم خطأ",q:"صح أم خطأ: مملكة كوش من الممالك القديمة التي قامت في أرض السودان الحالي.",options:["صح","خطأ"],a:0},
{cat:"الرياضة",type:"كرة قدم",q:"ما اللقب الشائع لنادي الهلال السوداني؟",options:["سيد البلد","الزعيم الأحمر","العميد","الملكي"],a:0},
{cat:"الرياضة",type:"كرة قدم",q:"ما اللقب الشائع لنادي المريخ السوداني؟",options:["الزعيم","سيد البلد","النسور","الفهود"],a:0},
{cat:"الرياضة",type:"كرة قدم",q:"ما اسم الملعب الشهير الذي يستضيف مباريات كبيرة في أم درمان؟",options:["استاد الهلال","استاد بورتسودان","استاد كسلا","استاد دنقلا"],a:0},
{cat:"الرياضة",type:"رياضة عامة",q:"كم شوطاً في مباراة كرة القدم؟",options:["شوطان","ثلاثة أشواط","أربعة أشواط","شوط واحد"],a:0},
{cat:"الرياضة",type:"رياضة عامة",q:"كم دقيقة زمن المباراة الأصلية في كرة القدم دون الوقت بدل الضائع؟",options:["90 دقيقة","80 دقيقة","100 دقيقة","60 دقيقة"],a:0},
{cat:"الرياضة",type:"صح أم خطأ",q:"صح أم خطأ: يمكن للاعب أن يسجل هدفاً مباشرة من ركلة ركنية.",options:["صح","خطأ"],a:0},
{cat:"الفن",type:"موسيقى",q:"من الفنان السوداني المعروف بأغنية «الطير المهاجر»؟",options:["محمد وردي","سيد خليفة","إبراهيم الكاشف","أحمد المصطفى"],a:0},
{cat:"الفن",type:"موسيقى",q:"من الفنان السوداني الملقب بالعندليب الأسمر؟",options:["أحمد المصطفى","محمد الأمين","الكابلي","عبد الكريم الكابلي"],a:0},
{cat:"الفن",type:"موسيقى",q:"أي آلة موسيقية وترية تُعد من الآلات السودانية التقليدية؟",options:["الطمبور","البيانو","الأكورديون","التشيلو"],a:0},
{cat:"الفن",type:"موسيقى",q:"من الفنان المعروف بأغنية «سال من شعرها الذهب»؟",options:["إبراهيم الكاشف","محمد وردي","سيد خليفة","أبو عركي البخيت"],a:0},
{cat:"الفن",type:"صح أم خطأ",q:"صح أم خطأ: البلابل فرقة غنائية سودانية.",options:["صح","خطأ"],a:0},
{cat:"اللغة",type:"كلام سوداني",q:"ماذا تعني كلمة «كعب» في استعمال سوداني شائع؟",options:["سيئ أو غير جيد","جميل جداً","سريع","بعيد"],a:0},
{cat:"اللغة",type:"كلام سوداني",q:"ماذا تعني كلمة «ياخ» في اللهجة السودانية؟",options:["أداة نداء أو تعبير دارج","اسم طعام","نوع لباس","اسم مدينة"],a:0},
{cat:"اللغة",type:"كلام سوداني",q:"ما معنى «بَس» في كثير من السياقات السودانية؟",options:["فقط أو كفاية","غداً","كثيراً","مبكراً"],a:0},
{cat:"اللغة",type:"مثل",q:"أكمل المثل السوداني: «الضايق عضّة…»",options:["الدبيب بخاف من جر الحبل","ما بخاف من المطر","بنسى الطعم","ما بعرف الطريق"],a:0},
{cat:"اللغة",type:"مثل",q:"أكمل: «اليد الواحدة…»",options:["ما بتصفق","بتكتب","بتاكل","بتسافر"],a:0},
{cat:"اللغة",type:"كلام سوداني",q:"ماذا تعني كلمة «زاتو» في كلام سوداني شائع؟",options:["نفسه أو بعينه","غداً","بعيداً","قليلاً"],a:0},
{cat:"ألغاز",type:"لغز",q:"ما الشيء الذي له رقبة وليس له رأس؟",options:["الزجاجة","الإنسان","الحصان","الشجرة"],a:0},
{cat:"ألغاز",type:"لغز",q:"ما الشيء الذي يسمع بلا أذن ويتكلم بلا لسان؟",options:["الصدى","الكتاب","القلم","الساعة"],a:0},
{cat:"ألغاز",type:"لغز",q:"إذا كان معك 3 تفاحات وأخذتَ اثنتين، كم تفاحة أصبحت معك؟",options:["2","1","3","5"],a:0},
{cat:"ألغاز",type:"لغز",q:"ما العدد الذي إذا ضربته في نفسه ثم أضفت إليه نفسه كان الناتج 12؟",options:["3","2","4","6"],a:0},
{cat:"ألغاز",type:"لغز",q:"شيء يوجد في القرن مرة وفي الدقيقة مرتين ولا يوجد في الساعة، ما هو؟",options:["حرف القاف","حرف الراء","حرف النون","حرف السين"],a:0},
{cat:"ألغاز",type:"لغز",q:"ما الشيء الذي كلما زاد نقص؟",options:["العمر المتبقي","العلم","المال","الضوء"],a:0},
{cat:"معلومات",type:"علوم",q:"ما الغاز الذي تحتاجه معظم الكائنات الحية للتنفس؟",options:["الأكسجين","النيتروجين","الهيدروجين","الهيليوم"],a:0},
{cat:"معلومات",type:"علوم",q:"كم عدد كواكب المجموعة الشمسية المعترف بها حالياً؟",options:["8","7","9","10"],a:0},
{cat:"معلومات",type:"جغرافيا",q:"ما أكبر قارة في العالم من حيث المساحة؟",options:["آسيا","أفريقيا","أوروبا","أستراليا"],a:0},
{cat:"معلومات",type:"علوم",q:"ما أقرب نجم إلى الأرض؟",options:["الشمس","الشعرى اليمانية","سيريوس","النسر الواقع"],a:0},
{cat:"معلومات",type:"علوم",q:"ما وحدة قياس شدة التيار الكهربائي؟",options:["الأمبير","الفولت","الواط","الأوم"],a:0},
{cat:"معلومات",type:"علوم",q:"ما الجزء المسؤول عن معالجة المعلومات في جسم الإنسان؟",options:["الدماغ","القلب","الكبد","المعدة"],a:0},
{cat:"معلومات",type:"جغرافيا",q:"ما عاصمة اليابان؟",options:["طوكيو","أوساكا","كيوتو","هيروشيما"],a:0},
{cat:"معلومات",type:"علوم",q:"ما المعدن السائل في درجة حرارة الغرفة؟",options:["الزئبق","الحديد","النحاس","الألومنيوم"],a:0},
{cat:"معلومات",type:"صح أم خطأ",q:"صح أم خطأ: الضوء أسرع من الصوت.",options:["صح","خطأ"],a:0},
{cat:"معلومات",type:"جغرافيا",q:"ما المحيط الذي يقع بين أفريقيا وأستراليا؟",options:["المحيط الهندي","المحيط الأطلسي","المحيط الهادئ","المحيط المتجمد"],a:0}
];

let currentRoomCode = null;
let isHost = false;
let myTeam = '';
let oppTeam = '';
let myScore = 0;
let oppScore = 0;
let currentQuestionIndex = -1;
let unsubscribe = null;
let timerInterval = null;
let soundCtx = null;
let isAnswered = false;
let activeQuestions = [];
const QUESTIONS_PER_MATCH = 15;
function shuffled(list){
 const copy=[...list];
 for(let i=copy.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[copy[i],copy[j]]=[copy[j],copy[i]];}
 return copy;
}
function makeQuestionSet(){
 const category=document.getElementById('quiz-category')?.value||'all';
 const pool=category==='all'?questionBank:questionBank.filter(q=>q.cat===category);
 const key='darb_used_questions_v2_'+category;
 let used=[];
 try{used=JSON.parse(localStorage.getItem(key)||'[]');if(!Array.isArray(used))used=[];}catch(e){used=[];}
 let fresh=pool.filter(q=>!used.includes(q.q));
 // لا نكرر الأسئلة السابقة ما دام هناك عدد كافٍ؛ وعند استهلاك الفئة نبدأ دورة جديدة.
 if(fresh.length<Math.min(QUESTIONS_PER_MATCH,pool.length)){
   used=[];
   fresh=pool.slice();
 }
 const chosen=shuffled(fresh).slice(0,Math.min(QUESTIONS_PER_MATCH,fresh.length));
 const updated=[...used,...chosen.map(q=>q.q)];
 try{localStorage.setItem(key,JSON.stringify(updated));}catch(e){}
 return chosen;
}

function initAudio() {
if (!soundCtx) soundCtx = new (window.AudioContext || window.webkitAudioContext)();
}

function playTick(freq = 800) {
initAudio();
const osc = soundCtx.createOscillator();
const gain = soundCtx.createGain();
osc.connect(gain);
gain.connect(soundCtx.destination);
osc.type = 'square';
osc.frequency.setValueAtTime(freq, soundCtx.currentTime);
gain.gain.setValueAtTime(0.1, soundCtx.currentTime);
gain.gain.exponentialRampToValueAtTime(0.01, soundCtx.currentTime + 0.1);
osc.start();
osc.stop(soundCtx.currentTime + 0.1);
}

function playBell() {
initAudio();
const osc = soundCtx.createOscillator();
const gain = soundCtx.createGain();
osc.connect(gain);
gain.connect(soundCtx.destination);
osc.type = 'sine';
osc.frequency.setValueAtTime(523.25, soundCtx.currentTime);
gain.gain.setValueAtTime(0.3, soundCtx.currentTime);
gain.gain.exponentialRampToValueAtTime(0.01, soundCtx.currentTime + 1.5);
osc.start();
osc.stop(soundCtx.currentTime + 1.5);
}

function showScreen(screenId) {
document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
document.getElementById(screenId).classList.add('active');
}

function generateCode() {
return Math.floor(1000 + Math.random() * 9000).toString();
}

async function createRoom() {
myTeam = document.getElementById('host-name').value.trim();
if (!myTeam) return alert('أدخل اسم فريقك');

isHost = true;
activeQuestions = makeQuestionSet();
currentRoomCode = generateCode();
document.getElementById('display-code').innerText = currentRoomCode;
showScreen('screen-waiting');

try {
await db.collection('rooms').doc(currentRoomCode).set({
hostName: myTeam,
hostScore: 0,
joinerScore: 0,
hostAnswered: false,
joinerAnswered: false,
questionIndex: 0,
quizQuestions: activeQuestions,
status: 'waiting',
turn: 'host'
});

listenToGame();
} catch (e) {
console.error(e);
alert('حدث خطأ في إنشاء الغرفة');
}
}

async function copyCode() {
try {
await navigator.clipboard.writeText(currentRoomCode);
alert('تم نسخ الكود!');
} catch (error) {
alert('كود الغرفة: ' + currentRoomCode);
}
}

async function joinRoom() {
myTeam = document.getElementById('join-name').value.trim();
currentRoomCode = document.getElementById('room-code-input').value.trim();
if (!myTeam || !currentRoomCode) return alert('أدخل الاسم والكود');

isHost = false;

try {
const doc = await db.collection('rooms').doc(currentRoomCode).get();
if (!doc.exists) return alert('الغرفة غير موجودة');
if (doc.data().status !== 'waiting' || doc.data().joinerName) return alert('الغرفة ممتلئة أو بدأت المسابقة بالفعل');

oppTeam = doc.data().hostName;
await db.collection('rooms').doc(currentRoomCode).update({
joinerName: myTeam,
joinerScore: 0,
joinerAnswered: false,
hostAnswered: false,
status: 'playing'
});

showScreen('screen-quiz');
listenToGame();
} catch (e) {
console.error(e);
alert('حدث خطأ في الانضمام');
}
}

function listenToGame() {
if (unsubscribe) unsubscribe();

unsubscribe = db.collection('rooms').doc(currentRoomCode).onSnapshot(doc => {
const data = doc.data();
if (!data) return;
if (Array.isArray(data.quizQuestions) && data.quizQuestions.length) activeQuestions = data.quizQuestions;

myScore = (isHost ? data.hostScore : data.joinerScore) || 0;
oppScore = (isHost ? data.joinerScore : data.hostScore) || 0;

document.getElementById('my-score').innerText = myScore;
document.getElementById('opp-score').innerText = oppScore;

if (isHost && data.joinerName && data.status === 'waiting') {
db.collection('rooms').doc(currentRoomCode).update({ status: 'playing' });
}

if (data.status === 'playing' && data.questionIndex !== currentQuestionIndex) {
currentQuestionIndex = data.questionIndex;
if (currentQuestionIndex >= 0 && currentQuestionIndex < activeQuestions.length) displayQuestion();
}
if (data.status === 'finished') showResults(data);
});
}

function displayQuestion() {
isAnswered = false;
showScreen('screen-quiz');

const qObj = activeQuestions[currentQuestionIndex];
document.getElementById('question-text').innerText = qObj.q;
document.getElementById('question-counter').innerText = `السؤال ${currentQuestionIndex+1} من ${activeQuestions.length}`;
document.getElementById('question-category').innerText = `${qObj.cat} • ${qObj.type}`;

const container = document.getElementById('options-container');
container.innerHTML = '';

qObj.options.forEach((opt, idx) => {
const btn = document.createElement('button');
btn.className = 'option-btn';
btn.innerText = opt;
btn.onclick = () => {
 if(isAnswered)return;
 container.querySelectorAll('button').forEach(b=>b.disabled=true);
 btn.style.borderColor='#F6C85F';
 btn.style.background='#24463D';
 submitAnswer(idx);
};
container.appendChild(btn);
});

startTimer();
}

function startTimer() {
clearInterval(timerInterval);
let timeLeft = 20;
const timerEl = document.getElementById('timer');
timerEl.innerText = timeLeft;
timerEl.className = '';

timerInterval = setInterval(() => {
timeLeft--;
timerEl.innerText = timeLeft;

if (timeLeft <= 10 && timeLeft > 0) {
timerEl.classList.add('warning');
playTick(400);
} else if (timeLeft <= 0) {
clearInterval(timerInterval);
timerEl.classList.remove('warning');
playBell();
handleTimeOut();
} else {
playTick(800);
}
}, 1000);
}

async function submitAnswer(selectedIndex) {
if (isAnswered) return;
isAnswered = true;
clearInterval(timerInterval);
document.getElementById('question-text').innerText = 'تم تسجيل إجابتك! انتظر الفريق المنافس…';
await recordAnswer(selectedIndex === activeQuestions[currentQuestionIndex].a);
}

async function handleTimeOut() {
if (isAnswered) return;
isAnswered = true;
await recordAnswer(false);
}

// يسجل إجابة كل فريق، ولا ينتقل للسؤال التالي إلا بعد إجابة الفريقين أو انتهاء الوقت.
async function recordAnswer(correct) {
const roomRef = db.collection('rooms').doc(currentRoomCode);
const answerField = isHost ? 'hostAnswered' : 'joinerAnswered';
const scoreField = isHost ? 'hostScore' : 'joinerScore';
try {
await db.runTransaction(async transaction => {
const snap = await transaction.get(roomRef);
if (!snap.exists) throw new Error('الغرفة غير موجودة');
const data = snap.data();
if (data.status !== 'playing' || data.questionIndex !== currentQuestionIndex || data[answerField]) return;
const update = {};
update[answerField] = true;
if (correct) update[scoreField] = (data[scoreField] || 0) + 10;
const otherAnswered = isHost ? data.joinerAnswered : data.hostAnswered;
if (otherAnswered) {
const nextIndex = data.questionIndex + 1;
update.questionIndex = nextIndex;
update.hostAnswered = false;
update.joinerAnswered = false;
if (nextIndex >= activeQuestions.length) update.status = 'finished';
}
transaction.update(roomRef, update);
});
} catch (error) {
console.error(error);
alert('تعذر تسجيل الإجابة. تحقق من اتصال الإنترنت وقواعد Firestore.');
}
}

async function withdrawFromGame(){
 if(!currentRoomCode || !confirm(`متأكد إنك عايز تنسحب؟\nبانسحابك يُعلَن فوز الفريق المنافس.`)) return;
 clearInterval(timerInterval);
 const roomRef=db.collection('rooms').doc(currentRoomCode);
 const side=isHost?'host':'joiner';
 try{
   await db.runTransaction(async transaction=>{
     const snap=await transaction.get(roomRef);
     if(!snap.exists) throw new Error('الغرفة غير موجودة');
     const data=snap.data();
     if(data.status!=='playing') return;
     transaction.update(roomRef,{
       status:'finished',
       resignedBy:side,
       resignedName:myTeam,
       finishedReason:'withdrawal'
     });
   });
 }catch(error){
   console.error(error);
   alert('تعذر تسجيل الانسحاب. تحقق من اتصال الإنترنت وحاول مرة أخرى.');
 }
}

function showResults(data) {
clearInterval(timerInterval);
showScreen('screen-result');
const hostScore = data.hostScore || 0;
const joinerScore = data.joinerScore || 0;
let winner = 'تعادل!';
if(data.finishedReason==='withdrawal'){
 const resigned=data.resignedBy==='host'?data.hostName:data.joinerName;
 const winnerName=data.resignedBy==='host'?data.joinerName:data.hostName;
 winner=`انسحب فريق ${resigned || 'أحد الفريقين'} 🏳️\nمبروك! فاز فريق ${winnerName || 'المنافس'} بالانسحاب`;
}else if (hostScore > joinerScore) winner = `مبروك! فاز فريق ${data.hostName}`;
else if (joinerScore > hostScore) winner = `مبروك! فاز فريق ${data.joinerName}`;
else winner = `تعادل بين ${data.hostName} و${data.joinerName}`;
document.getElementById('winner-text').innerText = winner;
if (isHost) document.getElementById('claim-prize-btn').style.display = 'block';
}

function claimPrize() {
document.getElementById('claim-prize-btn').style.display = 'none';
const randomDeg = Math.floor(360 + Math.random() * 720);
const wheel = document.getElementById('prize-number');
wheel.style.transform = `rotate(${randomDeg}deg)`;

setTimeout(() => {
const prize = Math.floor(Math.random() * 10) + 1;
wheel.innerText = prize;
confetti({
particleCount: 150,
spread: 70,
origin: { y: 0.6 }
});
}, 3000);
}
</script>

<script>
// Reliable mobile button wiring: keep the main-screen navigation responsive.
document.addEventListener('DOMContentLoaded', function () {
  const home = document.getElementById('screen-home');
  const join = document.getElementById('screen-join');
  if (!home || !join) return;
  const buttons = home.querySelectorAll('button.btn');
  if (buttons[0]) {
    buttons[0].removeAttribute('onclick');
    buttons[0].addEventListener('click', function () {
      if (typeof window.createRoom === 'function') window.createRoom();
      else alert('تعذر تشغيل اللعبة. أعد تحميل الصفحة.');
    });
  }
  if (buttons[1]) {
    buttons[1].removeAttribute('onclick');
    buttons[1].addEventListener('click', function () {
      document.querySelectorAll('.screen').forEach(function (el) { el.classList.remove('active'); });
      join.classList.add('active');
    });
  }
  const joinButtons = join.querySelectorAll('button.btn');
  if (joinButtons[0]) {
    joinButtons[0].removeAttribute('onclick');
    joinButtons[0].addEventListener('click', function () {
      if (typeof window.joinRoom === 'function') window.joinRoom();
      else alert('تعذر تشغيل الانضمام. أعد تحميل الصفحة.');
    });
  }
  if (joinButtons[1]) {
    joinButtons[1].removeAttribute('onclick');
    joinButtons[1].addEventListener('click', function () {
      document.querySelectorAll('.screen').forEach(function (el) { el.classList.remove('active'); });
      home.classList.add('active');
    });
  }
});
</script>

</body>
</html>

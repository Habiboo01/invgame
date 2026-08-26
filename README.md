<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1, user-scalable=no">
<title>قسم التحقيقات</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Aref+Ruqaa:wght@400;700&family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
<script src="https://unpkg.com/@supabase/supabase-js@2" defer></script>
<style>
  :root{
    --paper:#E7DCC0; --paper-dark:#D9CBA3; --folder:#8B6B3D; --folder-dark:#6B4F28;
    --ink:#221F1A; --ink-soft:#4A4335; --stamp:#A02B2B; --stamp-dark:#7A1F1F;
    --gold:#A9812F; --paper-line:#c9b98c;
  }
  *{box-sizing:border-box; -webkit-tap-highlight-color:transparent;}
  html,body{margin:0;padding:0;}
  body{
    background:
      radial-gradient(ellipse at top left, rgba(0,0,0,0.08), transparent 60%),
      repeating-linear-gradient(0deg, rgba(0,0,0,0.015) 0px, rgba(0,0,0,0.015) 1px, transparent 1px, transparent 26px),
      var(--paper);
    color:var(--ink); font-family:'Cairo',sans-serif; min-height:100vh;
  }
  .wrap{max-width:640px; margin:0 auto; padding:18px 16px 60px;}
  .masthead{display:flex; align-items:center; gap:12px; border-bottom:3px double var(--ink); padding-bottom:10px; margin-bottom:16px;}
  .badge{width:46px;height:46px;border-radius:50%;background:radial-gradient(circle at 35% 30%, #cdaa4e, var(--gold) 60%, #7a5e1f);border:2px solid var(--folder-dark);display:flex;align-items:center;justify-content:center;font-size:20px;flex:0 0 auto;box-shadow:0 2px 4px rgba(0,0,0,.3) inset;}
  .masthead-text{line-height:1.25;}
  .masthead-text .top{font-size:11px;letter-spacing:1px;color:var(--ink-soft);font-weight:700;}
  .masthead-text .main{font-family:'Aref Ruqaa',serif;font-size:22px;font-weight:700;color:var(--ink);}
  .stamp{display:inline-block;border:3px solid var(--stamp);color:var(--stamp);font-family:'Aref Ruqaa',serif;font-weight:700;padding:4px 14px;border-radius:6px;transform:rotate(-6deg);font-size:15px;letter-spacing:2px;opacity:.9;}
  .card{background:linear-gradient(180deg,#F2E9CE,var(--paper-dark));border:1px solid var(--paper-line);border-radius:4px;padding:18px;margin-bottom:16px;box-shadow:0 2px 6px rgba(0,0,0,.15);position:relative;}
  h1,h2,h3{font-family:'Aref Ruqaa',serif;margin:0 0 8px;color:var(--ink);}
  h2{font-size:20px;border-bottom:1px dashed var(--ink-soft);padding-bottom:6px;}
  h3{font-size:17px;color:var(--folder-dark);}
  p{line-height:1.85;margin:6px 0;}
  .muted{color:var(--ink-soft);font-size:14px;}
  .center{text-align:center;}
  button{font-family:'Cairo',sans-serif;font-weight:700;font-size:16px;background:var(--ink);color:var(--paper);border:none;border-radius:6px;padding:14px 18px;width:100%;cursor:pointer;margin-top:8px;}
  button:active{transform:scale(.98);}
  button.secondary{background:transparent;color:var(--ink);border:2px solid var(--ink);}
  button.gold{background:var(--gold);color:#2b2107;}
  button:disabled{opacity:.4;}
  input[type=text]{width:100%;padding:12px;font-size:16px;font-family:'Cairo',sans-serif;border:1px solid var(--paper-line);border-radius:6px;background:#fbf6e7;margin-bottom:8px;color:var(--ink);}
  .code-display{font-family:'Aref Ruqaa',serif;font-size:44px;letter-spacing:10px;text-align:center;color:var(--stamp);border:3px dashed var(--stamp);border-radius:10px;padding:14px;margin:10px 0;}
  .divider{border:none;border-top:1px dashed var(--paper-line);margin:14px 0;}
  .secret-block{background:rgba(160,43,43,.08);border:1px dashed var(--stamp);border-radius:6px;padding:12px;margin-top:12px;}
  .secret-label{color:var(--stamp-dark);font-weight:800;font-size:13px;letter-spacing:1px;margin-bottom:4px;}
  .role-tag{display:inline-block;background:var(--folder);color:#fff;font-size:12px;padding:3px 10px;border-radius:20px;margin-bottom:8px;}
  .phase-pill{display:flex;align-items:center;justify-content:space-between;background:var(--ink);color:var(--paper);padding:10px 14px;border-radius:8px;margin-bottom:14px;font-weight:700;}
  .phase-pill .n{color:var(--gold);}
  .count-badge{display:inline-flex;align-items:center;justify-content:center;width:30px;height:30px;border-radius:50%;background:var(--folder);color:#fff;font-weight:700;font-size:14px;}
  .player-list-item{display:flex;align-items:center;justify-content:space-between;background:rgba(0,0,0,.03);border-radius:6px;padding:10px 12px;margin-bottom:6px;}
  .final-verdict{background:linear-gradient(180deg,#fbf3d9,#f0e0b0);border:2px solid var(--gold);}
  .waiting-note{text-align:center;color:var(--ink-soft);font-size:14px;margin-top:10px;}
  .spinner{display:inline-block;width:14px;height:14px;border:2px solid var(--ink-soft);border-top-color:transparent;border-radius:50%;animation:spin 0.8s linear infinite;vertical-align:middle;margin-left:6px;}
  @keyframes spin{to{transform:rotate(360deg);}}
  .err{color:var(--stamp-dark);font-weight:700;text-align:center;}
  .alibi-row{display:flex;justify-content:space-between;gap:10px;padding:8px 0;border-bottom:1px solid rgba(0,0,0,.06);}
  .alibi-row b{flex:0 0 auto;color:var(--folder-dark);}
  .alibi-row span{color:var(--ink-soft);text-align:left;}
  .mode-card{border:2px solid var(--paper-line); border-radius:8px; padding:14px; margin-bottom:12px; cursor:pointer;}
  .mode-card.selected{border-color:var(--gold); background:rgba(169,129,47,.1);}
</style>
</head>
<body>
<div class="wrap" id="app">Loading...</div>

<script>
/* ============ SUPABASE INIT (only used in online mode) ============ */
const SB_URL = "https://zucferpmdriltuxvolmb.supabase.co";
const SB_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inp1Y2ZlcnBtZHJpbHR1eHZvbG1iIiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODIwODU3MjAsImV4cCI6MjA5NzY2MTcyMH0.tLxorDVryjWcMu37tDY-59SU7a_L5y6bDqNlswDea28";
let db = null;
function ensureDb(){ if(!db){ db = supabase.createClient(SB_URL, SB_KEY); } return db; }

/* ============ DATA ============ */
const CASES = [{"id": "case1", "title": "ليلة العزومة", "subtitle": "قتل أثناء انقطاع الكهرباء — الزمالك", "type": "قتل (تسميم)", "caseNumber": "٢٠٢٦/١١٤٤", "location": "شقة رقم ٧، عمارة ١٢، شارع البرازيل، الزمالك", "timeWindow": "بين الساعة ٩:١٥ و٩:٤٥ مساءً (وقت انقطاع الكهرباء)", "victimLine": "كريم عبد الوهاب، ٣١ سنة، رائد أعمال — وُجد فاقد الوعي في غرفة المكتب، وتم تأكيد الوفاة عند وصول الإسعاف.", "intro": "عزومة عيد ميلاد في شقة فاخرة بالزمالك. كريم عبد الوهاب بيتلاقى ميت فجأة وسط الحفلة، في لحظة انقطاع كهربا دامت ٣ دقايق. كل الحاضرين ليهم سبب.", "background": "كريم كان قاعد يخطط يعلن خبرين كبيرين الليلة دي: فسخ خطوبته من مريم، وطرد يوسف من الشركة اللي أسسوها مع بعض. محدش من الحاضرين كان عارف بالخبرين قبل الحفلة غير حد واحد بالظبط. الشقة نفسها كانت لندى قبل الانفصال، وكريم أصر يعمل الحفلة فيها «عشان الذكريات الحلوة» — قرار خلى أكتر من واحد يتضايق.", "chars": [{"name": "ندى", "rel": "صاحبة الشقة، حبيبة كريم السابقة", "motive": "كريم سرّب معلومات خاصة عنها بعد الانفصال", "bio": "صممت ديكور الشقة بنفسها بعد الانفصال، وعايزة تثبت لنفسها إنها قادرة تعيش وتنجح من غيره.", "alibi": "بتقول إنها كانت في المطبخ من الساعة ٩:١٠ لحد ما النور رجع.", "witness": "كنت في المطبخ لما النور قطع، وكريم كان قاعد في الصالة بيتكلم في التليفون. سمعت صوت باب اتقفل من ناحية المكتب، بس فكرت إنه الريح.", "secret": "كنتِ فعلاً في الممر جنب غرفة المكتب، مش في المطبخ. ليه كدبتي؟ قرري بنفسك وقت اللعب.", "killer": false}, {"name": "يوسف", "rel": "شريك كريم في الاستارت أب", "motive": "نزاع مالي — كريم كان بيخطط يشيله من الشركة", "bio": "بيحاول يفتح فرع تاني للشركة في دبي من غير ما كريم يعرف، تحسباً لأي خلاف بينهم.", "alibi": "بيقول إنه كان واقف جنب الباب الرئيسي يكلم مستثمر في الأوفيس.", "witness": "كنت واقف جنب الباب بكلم حد في الأوفيس، وشفت خيال حد بيعدي في الضلمة لكن ملقتش أأكد مين.", "secret": "كنت فعلاً بتفاوض مع مستثمر تاني يشتري نصيب كريم غصب عنه — لو اتعرفت هتبقى شبهة قوية.", "killer": false}, {"name": "مريم", "rel": "حبيبة كريم الحالية", "motive": "اكتشفت خيانته، وعندها بوليصة تأمين باسمها", "bio": "مخطوبة لكريم من سنة، وكانت بتجهز لحفل زفاف كبير الشهر الجاي قبل ما تكتشف نيته.", "alibi": "بتقول إنها كانت واقفة جنب طاولة المشروبات طول الوقت.", "witness": "كنت بجنب طاولة المشروبات، حضرت كوباية كريم بنفسي وسبتها هناك قبل النور يقطع بدقيقتين.", "secret": "إنتِ القاتلة. استغللتِ العتمة وحطيتِ المادة المسببة للحساسية في كوبايته. رتبتِ الموضوع مع عمر البواب مسبقاً.", "killer": true}, {"name": "عمر", "rel": "بواب العمارة", "motive": "كريم كان بيهدده بحاجة من ماضيه", "bio": "بيشتغل بواب من ٨ سنين، وكريم كان عارف حاجة عن تعامله في مواقف سيارات العمارة ممكن تودّيه السجن.", "alibi": "بيقول إنه كان في لودج البواب تحت طول الوقت.", "witness": "كنت تحت في البواب، لما النور قطع في العمارة كلها مش الشقة بس — طلعت أشوف السبب بعد شوية.", "secret": "مريم رشتك تعطّلي التيار الرئيسي لمدة ٣ دقايق بالظبط الساعة ٩:٢٠. مش عارف كانت بتعمل فيه إيه بالظبط.", "killer": false}, {"name": "ليلى", "rel": "الشيف بتاعة الحفلة", "motive": "كريم رفض يدفعلها فلوس شغلانة سابقة", "bio": "بتحاول تفتح مطعمها الخاص، والفلوس اللي كريم رفض يدفعهالها كانت هتساعدها تكمل المشروع.", "alibi": "بتقول إنها كانت في المطبخ تجهز الكيك.", "witness": "كنت في المطبخ باجهز الكيك، خرجت لحظة وشفت مريم واقفة قريب من غرفة المكتب مش عند طاولة المشروبات.", "secret": "إنتِ فعلاً شفتِ مريم قريبة من المكتب — بس مش متأكدة تماماً من التوقيت الدقيق.", "killer": false}, {"name": "خالد", "rel": "صديق كريم من الكلية", "motive": "غيران من نجاحه، وكان مديون له بفلوس", "bio": "اتخرج مع كريم من نفس الكلية، وكان شريكه في أول مشروع فشل قبل ما كريم ينجح لوحده.", "alibi": "بيقول إنه كان على البلكونة يدخن.", "witness": "كنت بره على البلكونة أدخن، سمعت صوت كوباية بتقع جوه لما النور رجع.", "secret": "كنت بتخطط تكلم كريم عن الدين بعد الحفلة، وده كان هيبقى آخر مرة تشوفه.", "killer": false}, {"name": "سلمى", "rel": "أخت ندى، جت من غير دعوة رسمية", "motive": "مفيهاش دافع مباشر لكنها كانت شاهدة على مكالمة مهمة", "bio": "جاية تزور أختها ندى، ومش متعودة تحضر عزومات كريم لأنها مش مرتاحة له من الأساس.", "alibi": "بتقول إنها كانت قاعدة في الصالة قريب من التليفزيون.", "witness": "سمعت كريم بيتكلم في التليفون قبل موته بساعتين، بيقول لحد إن فيه حاجة لازم تتغير الليلة دي.", "secret": "المكالمة كانت مع مريم — كريم كان بيهددها إنه هيفسخ الخطوبة قدام الكل الليلة.", "killer": false}, {"name": "حسن", "rel": "ديليفري جه يسلم طلب أثناء الحفلة", "motive": "لا يوجد", "bio": "بيشتغل ديليفري بارت تايم جنب دراسته، ومبيعرفش حد في الحفلة شخصياً.", "alibi": "بيقول إنه كان واقف عند الباب الرئيسي يستنى التوقيع على الطلب.", "witness": "كنت واقف عند الباب الرئيسي، شفت حد بيتحرك جوه المطبخ وقت الضلمة بالظبط، مش قادر أحدد مين.", "secret": "الشخص اللي شفته كان طوله قريب من طول مريم، لكن مش متأكد ١٠٠٪.", "killer": false}, {"name": "د. فؤاد", "rel": "دكتور العيلة، حاضر بالصدفة", "motive": "لا يوجد، لكن فيه مستند مزيف بيوريه متورط", "bio": "صديق قديم لعيلة كريم، وبيتابعهم صحياً من زمان.", "alibi": "بيقول إنه كان قاعد على طاولة جانبية يتكلم مع ضيوف تانيين.", "witness": "وصلت لكريم بعد ما لقوه بثواني، حاولت أسعفه لكن كان متأخر خالص.", "secret": "في فاتورة مزيفة بتقول إنك شفت كريم الأسبوع اللي فات بخصوص حساسية دوائية — إنت بتقسم إنك أول مرة تكلمه عن صحته خالص.", "killer": false}, {"name": "رنا", "rel": "إنفلونسر، كانت بتعمل لايف من الحفلة", "motive": "لا يوجد", "bio": "بتعمل محتوى لايف بشكل شبه يومي، والحفلة دي كانت فرصة محتوى كويسة بالنسبالها.", "alibi": "بتقول إنها كانت واقفة قدام الكاميرا طول الوقت تقريباً.", "witness": "الفيديو بتاعي فيه لقطة نص ثانية وقت الضلمة، شكل حد بيتحرك في اتجاه المكتب لكن الصورة مهزوزة جداً.", "secret": "لو حد راجع الفيديو بعناية هيلاحظ إن الشكل بيلبس نفس لون فستان مريم.", "killer": false}], "forgedDoc": {"title": "فاتورة طبية مزيفة", "text": "فاتورة باسم كريم عبد الوهاب تقول إنه زار د. فؤاد الأسبوع اللي فات بخصوص «حساسية من نوع معين من الأدوية». المشكلة: د. فؤاد بيقسم إنه أول مرة يتكلم مع كريم عن أي موضوع صحي خالص. حد لفّق المستند ده عشان يوجّه الشك ناحية الدكتور."}, "forensics": {"title": "تقرير الطب الشرعي (مبدئي)", "text": "تم اكتشاف مادة موجودة في نوع معين من حبوب الحساسية بتركيز عالي في جسم الضحية. طريقة الدخول: عن طريق مشروب — كوباية في مسرح الجريمة عليها بصمتين مختلفتين. النافذة الزمنية للوفاة تتطابق تماماً مع فترة انقطاع الكهرباء."}, "solutionTitle": "مريم", "solutionText": "مريم هي القاتلة. كانت عارفة إن كريم هيفسخ الخطوبة قدام الكل الليلة، واكتشفت إن بوليصة التأمين هتبقى من غير قيمة لو الانفصال حصل قبل ميعاد معين. استغلت انقطاع الكهربا (اللي رتبته مع عمر البواب) عشان تحط المادة المسببة للحساسية في مشروب كريم في الضلمة. المستند الطبي المزيف كان محاولة توريط بريء (د. فؤاد)."}, {"id": "case2", "title": "الدبلة المفقودة", "subtitle": "سرقة أثناء حفلة خطوبة — الساحل الشمالي", "type": "سرقة", "caseNumber": "٢٠٢٦/٠٩٨٧", "location": "فيلا خاصة، الساحل الشمالي", "timeWindow": "وقت عرض الألعاب النارية — عتمة استمرت ٥ دقايق تقريباً", "victimLine": "دبلة خطوبة ألماس، إرث عيلة العروسة — اختفت من فوق طاولة الهدايا وقت العتمة.", "intro": "حفلة خطوبة سارة وماجد في فيلا فخمة على الساحل. سارة شالت دبلتها وحطتها على طاولة الهدايا عشان تريح إيدها وقت الرقص. لما النور اتقفل لعرض الألعاب النارية، الدبلة اختفت.", "background": "الدبلة مش مجرد مجوهرات — هي آخر حاجة فاضلة من جدة سارة اللي اتوفت السنة اللي فاتت. العيلة كلها عارفة قد إيه الدبلة دي غالية عاطفياً، وده خلى اختفاءها أكبر من مجرد سرقة بالنسبة لسارة. فقرة الألعاب النارية نفسها كانت مفاجأة اتضافت للبرنامج في آخر لحظة بناءً على اقتراح من حد قريب لعيلة العريس.", "chars": [{"name": "سارة", "rel": "العروسة", "motive": "لا يوجد دافع مباشر، لكنها آخر واحدة لمست الدبلة", "bio": "الدبلة كانت هدية من جدتها المتوفية، وقيمتها المعنوية عندها أكبر بكتير من قيمتها المادية.", "alibi": "بتقول إنها كانت ماشية بين الضيوف تستقبل التهاني.", "witness": "حطيت الدبلة على الطاولة قبل العتمة بدقيقتين بالظبط، وكنت واخدة بالي منها من بعيد.", "secret": "في لحظة معينة انشغلتِ تماماً بالرقصة وماكنتيش شايفة الطاولة فعلاً لمدة دقيقة كاملة.", "killer": false}, {"name": "ماجد", "rel": "العريس", "motive": "مديون بفلوس كتير وقاعد يهرب من ناس بيطالبوه", "bio": "بيداري على مشاكله المالية من عيلته من شهور، وخايف الموضوع ينكشف قبل الفرح.", "alibi": "بيقول إنه كان قاعد مع أهله بعيد عن الطاولة تماماً.", "witness": "كنت بعيد عن الطاولة تماماً، قاعد مع أهلي في الجانب التاني وقت العتمة.", "secret": "فعلاً كنت بتاخد مكالمات من ناس بيطالبوك بفلوس، وواحد منهم كان حاضر الحفلة (مش معروف مين).", "killer": false}, {"name": "دينا", "rel": "أخت سارة", "motive": "كانت دايماً بتقول إن الدبلة المفروض ترثها هي مش سارة", "bio": "هي الكبيرة في العيلة، وكانت دايماً حاسة إن الدبلة حقها بالتقاليد مش حق سارة.", "alibi": "بتقول إنها كانت واقفة تراقب الحفلة من بعيد.", "witness": "كنت واقفة مش بعيد عن طاولة الهدايا، شفت حد بيقرب منها في الضلمة بس مش قادرة أأكد الشكل.", "secret": "إنتِ فعلاً اقتربتِ من الطاولة بنفسك في اللحظة دي — كنتِ بس بتتأكدي إن الدبلة لسه مكانها.", "killer": false}, {"name": "وائل", "rel": "منظم الحفلة", "motive": "عنده مشاكل مالية ومحتاج فلوس بسرعة", "bio": "منظم حفلات معروف في الساحل، لكن آخر حفلتين خسر فيهم فلوس كتير بسبب سوء تخطيط.", "alibi": "بيقول إنه كان مع الفريق الفني عند لوحة التحكم.", "witness": "أنا اللي رتبت توقيت الألعاب النارية والعتمة، كنت مشغول بالتنسيق مع الفريق الفني وقتها.", "secret": "كابتن رامي هو اللي اقترح عليك فكرة العتمة والألعاب النارية كـ«فقرة مفاجأة» من أسبوع.", "killer": false}, {"name": "نور", "rel": "المصورة", "motive": "لا يوجد دافع مباشر، لكنها كانت جنب الطاولة بالظبط", "bio": "مصورة مستقلة، ودي أول حفلة كبيرة بتصورها لوحدها من غير فريق.", "alibi": "بتقول إنها كانت قريبة من المسرح تصور اللحظة الرئيسية.", "witness": "كنت واقفة جنب طاولة الهدايا بالظبط عشان أصور، لكن الكاميرا كانت مركزة على المسرح مش على الطاولة.", "secret": "في لقطة عندك من الموبايل (مش الكاميرا الرسمية) ممكن تكون فيها حاجة، بس ملحقتيش تراجعيها.", "killer": false}, {"name": "كابتن رامي", "rel": "سائق خاص لعيلة العريس", "motive": "تاريخ قديم مع سرقات صغيرة، اتشاع بس ملوش دليل", "bio": "بيشتغل مع عيلة العريس من ٦ سنين، وقريب اتفصل من شغلانة تانية بسبب شبهة سرقة اتنفت رسمياً.", "alibi": "بيقول إنه كان واقف عند مدخل الفيلا أستنى أوامر، بعيد عن الحفلة.", "witness": "كنت واقف عند مدخل الفيلا أستنى أوامر، بعيد تماماً عن مكان الحفلة.", "secret": "إنت السارق. استغللت معرفتك بترتيب الطاولات، واقترحت فقرة الألعاب النارية بنفسك على وائل عشان تضمن لحظة عتمة كافية.", "killer": true}, {"name": "الشيف حازم", "rel": "مسؤول عن الطاولة المجاورة لطاولة الهدايا", "motive": "لا يوجد", "bio": "بيجهز لحفلات كبيرة زي دي بشكل دوري، ومش قريب من عيلة العروسين شخصياً.", "alibi": "بيقول إنه كان مشغول بتجهيز الأطباق التالية.", "witness": "كنت مشغول بتجهيز الأطباق، سمعت صوت حركة جنب طاولة الهدايا لكن فكرته حد بيبص على الهدايا بس.", "secret": "الصوت اللي سمعته كان فعلاً حد بيمسك حاجة من على الطاولة، مش مجرد بصة.", "killer": false}, {"name": "مايا", "rel": "صديقة العروسة", "motive": "لا يوجد", "bio": "صديقة سارة من المدرسة، وبتوثق كل مناسباتها بالفيديو من عادتها.", "alibi": "بتقول إنها كانت بتصور من مكان قريب من طاولة الهدايا.", "witness": "كنت بصور فيديو بالموبايل للحفلة، فيه ثانية فيها خيال حد قريب من الطاولة وقت العتمة.", "secret": "لو كبّرتوا الفيديو، الخيال ده لابس زي السواقين الرسمي لعيلة العريس.", "killer": false}, {"name": "عم سيد", "rel": "حارس الفيلا", "motive": "لا يوجد", "bio": "حارس الفيلا من سنين طويلة، وبياخد الموضوع بجدية شديدة عادةً.", "alibi": "بيقول إنه كان عند البوابة الخارجية طول الوقت.", "witness": "كنت عند البوابة الخارجية طول الوقت، محدش خرج من الفيلا وقت الحفلة.", "secret": "في الحقيقة سبت مكاني ٣ دقايق أشرب شاي — مش عايز حد يعرف عشان مايتحاسبش.", "killer": false}, {"name": "ريم", "rel": "وكيلة الفستان", "motive": "لا يوجد", "bio": "بتشتغل مع سارة من فترة تحضير الفستان، وعلاقتها بيها قريبة جداً.", "alibi": "بتقول إنها كانت جنب سارة تساعدها في الإكسسوارات.", "witness": "كنت بساعد سارة في إكسسواراتها، وأنا اللي اقترحت عليها تشيل الدبلة عشان تريح إيدها.", "secret": "شفتِ حد بلبس زي رسمي (سواق) بيتمشى قريب من الطاولة قبل العتمة بدقيقة.", "killer": false}], "forgedDoc": {"title": "رسالة نصية «مسربة»", "text": "سكرين شوت لرسالة بين وائل وحد مجهول بيقول فيها «هرتب العتمة زي ما اتفقنا» — بيوجّه الشك ناحية وائل نفسه. المشكلة: وائل بيقسم إنه ماكتبش الرسالة دي، والرقم اللي باعتها مش رقمه."}, "forensics": {"title": "مراجعة فيديوهات الحفلة", "text": "بعد مراجعة فيديو مايا بعناية، الشكل اللي ظهر قرب الطاولة وقت العتمة بيرتدي نفس شكل الزي الرسمي لسواقين العيلة. مفيش وضوح كافي لتحديد الوجه، لكن الطول والزي بيطابقوا كابتن رامي أكتر من غيره."}, "solutionTitle": "كابتن رامي", "solutionText": "كابتن رامي هو السارق. استغل معرفته القديمة بترتيب الطاولات ولحظة العتمة اللي هو نفسه اقترحها على وائل كفقرة مفاجأة، عشان يضمن وقت كافي يسرق الدبلة من غير ما حد يلاحظ. الرسالة النصية المزيفة كانت محاولة توريط وائل بريء."}, {"id": "case3", "title": "المخيم في الفيوم", "subtitle": "سقوط مشتبه به أثناء رحلة تخييم — وادي الريان", "type": "قتل (سقوط مشتبه به)", "caseNumber": "٢٠٢٦/١٣٦٢", "location": "موقع تخييم بالقرب من شلالات وادي الريان، الفيوم", "timeWindow": "بين الساعة ١١:٠٠ مساءً و١٢:٣٠ بعد منتصف الليل", "victimLine": "سيف الدين حمدي، ٢٩ سنة، صانع محتوى رحلات — عُثر عليه في الصباح عند قاعدة منطقة صخرية قريبة من المخيم، ووفاته اتسجلت كسقوط مشتبه به.", "intro": "رحلة تخييم لجروب أصحاب في وادي الريان، بعيد عن أي تغطية شبكة. الجروب قرر يعملوا «ساعة بلا موبايلات» حوالين النار يحكوا فيها حكايات، وبعدها سيف الدين قام يمشي شوية «يدور على سيجنال» في الضلمة، وملحقش يرجع. لقوه الصبح جثة عند قاعدة صخرة قريبة.", "background": "سيف الدين كان بيبني قناته على المحتوى المغامر بسرعة كبيرة الفترة الأخيرة، وكان بيخطط ينشر فيديو الليلة دي كجزء من سلسلة عن «الرحلات الحقيقية من غير فلاتر» — سلسلة كانت هتفضح تفاصيل مش كويسة عن شركات رحلات معينة اشتغل معاها قبل كده، من ضمنها الشركة اللي رتبت الرحلة دي نفسها. محدش من الأصحاب كان عارف تفاصيل الفيديو غير شخص واحد سيف اتكلم معاه عنه قبل الرحلة بيوم.", "chars": [{"name": "يارا", "rel": "صديقة سيف الدين الحالية", "motive": "اكتشفت رسايل خاصة بينه وبين متابعة على السوشيال ميديا", "bio": "بتساعده في إدارة صفحاته من ست شهور، وكانت بتفتكر إن العلاقة مستقرة قبل ما تكتشف الرسايل.", "alibi": "بتقول إنها قعدت عند النار مع الجروب لحد ما الكل نام تقريباً.", "witness": "سيف قام يمشي لوحده بعد الساعة بلا موبايلات بشوية، قال هيدور على سيجنال. آخر مرة شفته كان بيتجه ناحية الصخور.", "secret": "في الحقيقة قمتِ وراه بدقيقتين تحاولي تتكلمي معاه عن الرسايل، بس رجعتِ للمخيم قبل ما توصليله.", "killer": false}, {"name": "مازن", "rel": "شريكه في القناة (شراكة محتوى)", "motive": "نزاع على ملكية القناة والأرباح", "bio": "بيدير الجانب التقني للقناة، وكان حاسس إن مجهوده مش بياخد نفس التقدير المادي زي سيف.", "alibi": "بيقول إنه فضل قاعد عند النار يراجع فيديوهات على الكاميرا.", "witness": "كنت قاعد بصص في فوتيج اليوم على الكاميرا، مش واخد بالي قد إيه فات من الوقت.", "secret": "فعلاً كنت بتفاوض مع منصة تانية تشتري القناة من وراه — لو اتعرفت هتبقى شبهة قوية عليك.", "killer": false}, {"name": "هنا", "rel": "صديقة الجروب من المدرسة", "motive": "غيرانة من نجاحه السريع بعد ما ابتدوا يعملوا محتوى مع بعض", "bio": "كانت بتعمل محتوى مع سيف من البداية، بس قناتها متعرفتش زي بتاعته.", "alibi": "بتقول إنها كانت بتحاول تنام في الخيمة من بدري.", "witness": "سمعت صوت خطوات برة الخيمة حوالين نص الليل، فكرت إنه حد رايح الحمام.", "secret": "فعلاً خرجتِ لحظة تشوفي مين، شفتِ خيال بعيد قريب من الصخور بس ملحقتيش تتأكدي مين.", "killer": false}, {"name": "عادل", "rel": "مرشد الرحلة", "motive": "سيف الدين كان بيحضّر فيديو فاضح هيضر بشركة الرحلات بتاعته", "bio": "بيشتغل مرشد رحلات صحراوية من ١٠ سنين، والشركة بتاعته لسه بتتعافى من حادثة سابقة أثرت على سمعتها.", "alibi": "بيقول إنه كان بيفحص المعدات على بعد أمتار من المخيم طول الوقت.", "witness": "كنت بفحص حبال الخيام والمعدات، شفت سيف بيتجه للصخور بمفرده وقلتله يرجع لأن المنطقة خطر بالليل، بس ملحقش يسمعني.", "secret": "إنت الفاعل. لحقت بيه للصخور عشان تقنعه يسيب فكرة الفيديو، اتخانقتوا، ودفعته في لحظة غضب.", "killer": true}, {"name": "دنيا", "rel": "أخت يارا، جاية بالصدفة", "motive": "لا يوجد", "bio": "جاية بدل صديقة كانت هتيجي ومقدرتش، أول مرة تقابل أغلب الجروب.", "alibi": "بتقول إنها قعدت في الخيمة تكلم يارا شوية بعد النار.", "witness": "سمعت عادل بيتكلم بصوت واطي مع حد قريب من الصخور، مش عارفة كان بيتكلم مع مين بالظبط.", "secret": "الصوت اللي سمعتيه فعلاً كان عادل — بس ماكنتيش قادرة تفرقي بين صوته وصوت واحد تاني من الجروب.", "killer": false}, {"name": "طارق", "rel": "صديق قديم، مديون لسيف الدين بمبلغ كبير", "motive": "ضغط مالي — سيف كان بيطلب فلوسه مؤخراً بإلحاح", "bio": "استلف من سيف فلوس كتير قبل سنة لمشروع فشل، ولسه مسددش حاجة.", "alibi": "بيقول إنه كان نايم في الخيمة من الساعة ١١ بالظبط.", "witness": "كنت نايم، بس فوقت على صوت جدال بعيد — مش متأكد كان امتى بالظبط.", "secret": "فعلاً كنت مستني سيف يرجع عشان تتكلموا في موضوع الفلوس على انفراد.", "killer": false}, {"name": "ملك", "rel": "المصورة المرافقة للرحلة", "motive": "لا يوجد", "bio": "بتوثق رحلات المغامرات باحترافية، ودي أول رحلة بتشتغل فيها مع سيف الدين تحديداً.", "alibi": "بتقول إنها كانت بتراجع لقطات النهار على اللابتوب في العربية.", "witness": "كنت في العربية براجع الفوتيج، سمعت حد بيمشي بعيد عن المخيم بس مش عارفة حدد اتجاه.", "secret": "في لقطة صدفة في فوتيج النهار فيها عادل بيتكلم مع سيف بشكل متوتر قبل الرحلة بساعات.", "killer": false}, {"name": "زياد", "rel": "أخو مازن، جه يساعد في المعدات", "motive": "لا يوجد", "bio": "مش من أصحاب الجروب الأساسيين، جه يساعد أخوه مازن في نقل المعدات بس.", "alibi": "بيقول إنه كان بينظف أدوات الطبخ بعيد شوية عن النار.", "witness": "كنت بغسل الأدوات، سمعت صوت حاجة بتقع من ناحية الصخور بس فكرته صوت حجر طبيعي.", "secret": "الصوت ده كان فعلاً وقت قريب من وقت الحادثة، بس محددتش دقيقة بالظبط وقتها.", "killer": false}, {"name": "ريهام", "rel": "متابعة قديمة لقناته صارت صديقة", "motive": "لا يوجد", "bio": "بدأت متابعة لقناة سيف من سنتين، وبقت صديقة قريبة للجروب بعدها.", "alibi": "بتقول إنها كانت قاعدة تتصور مع النجوم لحد ما الكل راح ينام.", "witness": "سيف قالي قبل ما يمشي إنه «هيخلص حاجة مهمة ويرجع» — مش عارفة كان قصده إيه بالظبط.", "secret": "الجملة دي فعلاً قالها وهو بيبص ناحية عادل بشكل غريب شوية.", "killer": false}, {"name": "عم فتحي", "rel": "سائق الميكروباص بتاع الرحلة", "motive": "نزاع قديم مع سيف بخصوص أجرة رحلة سابقة", "bio": "بيشتغل مع شركة الرحلات من زمان، وكان له خلاف بسيط مع سيف على مبلغ أجرة من رحلة قبل كده.", "alibi": "بيقول إنه كان نايم في العربية طول الليل.", "witness": "كنت نايم في العربية، محسيتش بحاجة غريبة غير إن فيه حد مشى جنب العربية في نص الليل.", "secret": "الشخص اللي مشى جنب العربية كان لابس زي شركة الرحلات — يعني عادل غالباً.", "killer": false}], "forgedDoc": {"title": "نموذج إخلاء مسؤولية «موقّع»", "text": "ورقة بتقول إن سيف الدين وقّع إخلاء مسؤولية يوافق فيه على «التجول منفرداً ليلاً رغم تحذير المرشد». المشكلة: التوقيع مش بيتطابق مع توقيع سيف الحقيقي على نموذج التسجيل الأول في الرحلة — فيه اختلاف واضح في شكل الإمضاء."}, "forensics": {"title": "تقرير الفحص الأولي لمكان الحادثة", "text": "شكل الإصابات وموضعها بيوحي إنها مش متوافقة مع سقوط طبيعي من الارتفاع ده — في إصابة إضافية بالكتف بتوحي بدفعة من الخلف. كمان الموبايل بتاع سيف كان لسه بيسجل فيديو للحظات قبل السقوط، والتسجيل بيتقطع فجأة على صوت جدال قصير بين صوتين، واحد منهم صوت سيف."}, "solutionTitle": "عادل", "solutionText": "عادل هو الفاعل. لحق بسيف الدين للمنطقة الصخرية عشان يقنعه يلغي فكرة الفيديو اللي هتفضح تفاصيل عن شركة الرحلات بتاعته وتدمر سمعتها من تاني بعد ما بالكاد اتعافت من حادثة سابقة. الجدال اتصاعد، وفي لحظة غضب دفع سيف اللي وقع من على الحافة. نموذج إخلاء المسؤولية المزيف كان محاولة يغطي على الموضوع ويحوّله لحادثة سقوط عادية بسبب تهور الضحية."}, {"id": "case4", "title": "الحساب البنكي المفقود", "subtitle": "اختلاس شيك الجائزة الكبرى — Demo Day بمدينتي", "type": "سرقة (اختلاس)", "caseNumber": "٢٠٢٦/٠٧٢٥", "location": "مساحة عمل مشتركة، مدينتي", "timeWindow": "وقت التصوير الجماعي بعد إعلان الفوز — زحمة استمرت ٤ دقايق تقريباً", "victimLine": "شيك الجائزة الكبرى بقيمة ٣٠٠ ألف جنيه، مخصص لفريق الاستارت أب الفايز — اختفى من على طاولة اللجنة أثناء فوتوسيشن الإعلان.", "intro": "حدث Demo Day لعرض استارت أبات ناشئة قدام لجنة تحكيم ومستثمرين. بعد إعلان الفريق الفايز، الكل اتجمع حوالين الطاولة للتصوير الجماعي والتهاني — وفي الزحمة، شيك الجائزة اختفى من مكانه.", "background": "الحدث كان مكلف جداً بالنسبة لميزانية الشركة المنظمة، وفيه ضغط كبير من الرعاة إن كل حاجة تطلع مثالية. الفريق الفايز (بتاع نادين وباسل) كان مرشح من البداية، وده خلى فريق تاني حس بظلم واضح في التحكيم. اللجنة والحضور كلهم كانوا مركزين في التصوير والتهاني، وده اللي خلى لحظة الزحمة دي فرصة مثالية لأي حد يمد إيده على الطاولة من غير ما حد ياخد باله.", "chars": [{"name": "نادين", "rel": "مؤسسة الاستارت أب الفايزة", "motive": "لا يوجد دافع مباشر، لكنها آخر واحدة لمست الشيك", "bio": "مؤسسة الشركة اللي فازت، وكانت مركزة قوي في التصوير والتهاني من المستثمرين.", "alibi": "بتقول إنها حطت الشيك على الطاولة وراحت تتصور فوراً.", "witness": "استلمت الشيك من عمرو وحطيته على الطاولة عشان نتصور، وكنت واخدة بالي منه من بعيد وإحنا بنتصور.", "secret": "في لحظة معينة انشغلتِ تماماً بالتصوير وماكنتيش شايفة الطاولة فعلاً لمدة دقيقة كاملة.", "killer": false}, {"name": "باسل", "rel": "الشريك المؤسس في نفس الاستارت أب", "motive": "نزاع على نسبة الملكية بينه وبين نادين", "bio": "كان حاسس إن نادين بتاخد تقدير أكبر من مجهوده في بناء الشركة.", "alibi": "بيقول إنه كان واقف جنب نادين طول وقت التصوير.", "witness": "كنت واقف بجانب نادين طول التصوير، شفت زحمة كبيرة حوالين الطاولة بس ملقتش حد بعينه.", "secret": "فعلاً كنت بتفاوض مع مستثمر تاني على تقييم أعلى للشركة من وراء نادين — لو اتعرفت هتبقى شبهة.", "killer": false}, {"name": "مينا", "rel": "عضو لجنة التحكيم", "motive": "تضارب مصالح — اقترح على فريق منافس يشتغل معاه بعد الحدث", "bio": "مستثمر معروف في مجال الاستارت أبات، وبيدور دايماً على فرق واعدة يستثمر فيها بشكل شخصي.", "alibi": "بيقول إنه كان واقف مع باقي اللجنة يبارك للفريق الفايز.", "witness": "كنت واقف مع اللجنة، شفت حد واقف قريب من الطاولة أكتر من اللازم لكن مركزتش قوي وقتها.", "secret": "فعلاً كنت بتكلم مع جنى (الفريق الخسران) عن تمويل شركتها لوحده بعد الحدث — تضارب مصالح واضح.", "killer": false}, {"name": "جنى", "rel": "مؤسسة الفريق المنافس اللي خسر", "motive": "حسّت بظلم واضح في نتيجة التحكيم", "bio": "شركتها كانت من المرشحين الأقوياء، وحسّت إن الفوز كان محسوم بشكل غير عادل من الأول.", "alibi": "بتقول إنها كانت واقفة بعيد عن الطاولة وهي زعلانة من النتيجة.", "witness": "كنت واقفة بعيد شوية، مش عايزة أتصور مع فريق فايز مش مقتنعة إنه يستاهل، شفت الزحمة من بعيد بس.", "secret": "فعلاً كنتِ بتفكري تسحبي فريقك من المسابقات دي كلها بعد النتيجة دي.", "killer": false}, {"name": "عمرو", "rel": "منظم الحدث", "motive": "ضغط مالي كبير لتغطية تكاليف الحدث اللي فاقت الميزانية", "bio": "شركته المنظمة تحملت تكاليف زيادة كتير عن المتوقع، وعنده موعد نهائي قريب لتسوية الحسابات مع الرعاة.", "alibi": "بيقول إنه كان بيتابع الفريق الفني للتصوير من بعيد.", "witness": "كنت بتابع الفريق الفني وبراجع جدول باقي فقرات الحدث، الزحمة حوالين الطاولة كانت متوقعة في اللحظة دي.", "secret": "إنت الفاعل. سألت حازم عن أماكن الكاميرات الميتة قبل الحدث بيوم بحجة الترتيبات الأمنية، واستغليت الزحمة تاخد الشيك.", "killer": true}, {"name": "رنيم", "rel": "المصورة الرسمية للحدث", "motive": "لا يوجد", "bio": "بتصور فعاليات استارت أبات بشكل منتظم، ودي أول مرة تصور لشركة عمرو.", "alibi": "بتقول إنها كانت مركزة في التقاط أفضل زاوية للفريق الفايز.", "witness": "كنت مركزة في التصوير، مش قادرة أقول شفت مين بالظبط حوالين الطاولة في اللحظة دي.", "secret": "في فاتورة مزورة باسمك بتقول إنك اخدتي فلوس إضافية من شركة تصوير مش موجودة — إنتِ ماعملتيش كده خالص.", "killer": false}, {"name": "حازم", "rel": "حارس أمن المكان", "motive": "لا يوجد", "bio": "بيشتغل أمن في المساحة دي من فترة، وعارف كل تفاصيل الكاميرات والزوايا الميتة رسمياً.", "alibi": "بيقول إنه كان واقف في مكانه المعتاد يراقب المكان كله.", "witness": "كنت واقف في مكاني، لاحظت زحمة عادية حوالين طاولة التصوير زي أي فوتوسيشن تاني.", "secret": "عمرو سألك بالتفصيل عن نقطة عمياء واحدة قدام طاولة الجوائز قبل الحدث بيوم، بحجة «الترتيبات الأمنية».", "killer": false}, {"name": "ياسمين", "rel": "متطوعة استقبال", "motive": "لا يوجد", "bio": "طالبة بتتطوع في فعاليات الاستارت أبات عشان تتعلم من قرب.", "alibi": "بتقول إنها كانت عند طاولة الاستقبال بعيد عن مكان التصوير.", "witness": "شفت عمرو بيتجه ناحية طاولة الجوائز لحظة الزحمة، فكرت إنه بيرتب حاجة للتصوير عادي.", "secret": "فعلاً لاحظتِ إن عمرو كان قريب من الطاولة أكتر من مرة في نفس اليوم، مش بس وقت الحادثة.", "killer": false}, {"name": "كابتن سامي", "rel": "سائق أحد المستثمرين", "motive": "لا يوجد", "bio": "بيستنى رئيسه المستثمر قريب من قاعة الحدث، مش من ضيوف الفعالية نفسها.", "alibi": "بيقول إنه كان واقف قريب من الباب يستنى صاحب الشغل.", "witness": "كنت واقف بعيد، شفت زحمة عادية حوالين الطاولة زي أي احتفال، ملقتش حاجة غريبة وقتها.", "secret": "فعلاً كنت قريب بما يكفي إنك تشوف عمرو واقف جنب الطاولة لحظة ما الزحمة بدأت تخف شوية.", "killer": false}, {"name": "عم رجب", "rel": "عامل الضيافة", "motive": "لا يوجد", "bio": "بيجمع الكاسات والأطباق من على الطاولات في كل فعاليات المساحة دي.", "alibi": "بيقول إنه كان بيجمع كاسات من الطاولات المجاورة.", "witness": "كنت بجمع كاسات، شفت عمرو واقف قريب من طاولة الجوائز فترة أطول من العادي بس فكرت إنه بيرتب حاجة بس.", "secret": "فعلاً عمرو فضل قريب من الطاولة لمدة أطول ملحوظة، أكتر من أي حد تاني في الزحمة.", "killer": false}], "forgedDoc": {"title": "إيصال مصاريف مزوّر", "text": "إيصال باسم رنيم (المصورة) بيقول إنها استلمت مبلغ إضافي من شركة تصوير مش مسجلة رسمياً. المشكلة: رنيم بتقسم إنها ماستلمتش أي مبلغ زيادة، والتوقيع على الإيصال مش بتاعها. حد لفّق المستند ده عشان يوجّه الشك ناحيتها."}, "forensics": {"title": "مراجعة كاميرات المراقبة", "text": "مراجعة الكاميرات كشفت إن فيه نقطة عمياء واحدة بس قدام طاولة الجوائز، ومحدش رسمياً عارف بيها غير حازم (الأمن). المراجعة كشفت كمان إن عمرو سأل حازم بالتفصيل عن نفس النقطة دي قبل الحدث بيوم، بحجة الترتيبات الأمنية."}, "solutionTitle": "عمرو", "solutionText": "عمرو هو الفاعل. كان تحت ضغط مالي كبير بسبب تكاليف الحدث اللي فاقت الميزانية المتفق عليها مع الرعاة، فسأل حازم عن النقطة العمياء الوحيدة قدام طاولة الجوائز بحجة الترتيبات الأمنية، واستغل زحمة التصوير الجماعي عشان ياخد الشيك من غير ما حد يلاحظ. الإيصال المزوّر كان محاولة يوجّه الشك بعيد عنه، ناحية رنيم البريئة."}];
const PHASES = [{"title": "التوزيع والتعارف", "desc": "كل لاعب قرا شخصيته سراً."}, {"title": "عرض اللقطات", "desc": "كل واحد بالدور يحكي «لقطته» بصوت عالي قدام الكل."}, {"title": "قائمة الحضور والتوقيتات", "desc": "دي أماكن كل شخص حسب كلامه هو بس — قارنوها بالقطات اللي سمعتوها في المرحلة اللي فاتت."}, {"title": "تعبئة المحضر", "desc": "اتفقوا كجروب على المعلومات المؤكدة."}, {"title": "الأدلة الجنائية", "desc": "اقروا تقرير الأدلة سوا — ده بيقلب التايم لاين."}, {"title": "التحقيق الحر", "desc": "اسألوا بعض أسئلة مباشرة. حاولوا تكشفوا التناقضات."}, {"title": "المستند المفتاحي", "desc": "فيه تناقض متعمد بيوجّه الشك — اقروه كويس."}, {"title": "التصويت النهائي", "desc": "كل لاعب يصوّت سراً على مين شايفه الفاعل."}];

function shuffle(arr){ const a=[...arr]; for(let i=a.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [a[i],a[j]]=[a[j],a[i]]; } return a; }
function genCode(){ const chars="ABCDEFGHJKLMNPQRSTUVWXYZ23456789"; let s=""; for(let i=0;i<5;i++) s+=chars[Math.floor(Math.random()*chars.length)]; return s; }

function pickAssignment(caseId, n){
  const c = CASES.find(x=>x.id===caseId);
  const killerChar = c.chars.find(ch=>ch.killer);
  const others = shuffle(c.chars.filter(ch=>!ch.killer));
  const chosen = shuffle([killerChar, ...others.slice(0, Math.max(0, n-1))]);
  return { c, chosen };
}

/* ============ SHARED STATE ============ */
let S = {
  screen:"home",
  mode:null, // 'online' | 'local'
  // online-specific
  roomCode:null, myName:null, isHost:false, room:null, players:[], myPlayer:null, votes:[],
  roomChannel:null, playersChannel:null, votesChannel:null, roleRevealed:false,
  // local-specific
  localPlayerCount:4, localPlayerNames:[], localCase:null, localAssignments:[], localRevealIndex:0,
  localPhaseIndex:0, localVotes:{}, localVoterIndex:0,
  err:null
};

function render(){ document.getElementById('app').innerHTML = SCREENS[S.screen](); }
function go(screen){ S.screen=screen; window.scrollTo(0,0); render(); }

const SCREENS = {};

/* ============ HOME / MODE SELECT ============ */
SCREENS.home = () => `
  <div class="masthead">
    <div class="badge">🕵️</div>
    <div class="masthead-text"><div class="top">جمهورية مصر العربية</div><div class="main">قسم التحقيقات الجنائية</div></div>
  </div>
  <div class="card center">
    <span class="stamp">سري للغاية</span>
    <h2 style="margin-top:14px;">قضية جديدة بانتظار من يحلّها</h2>
    <p class="muted">اختاروا طريقة اللعب المناسبة لكم</p>
  </div>
  <div class="card">
    <div class="mode-card" onclick="go('localSetup')">
      <h3>🔄 نفس الجهاز — تتناقلوا الموبايل</h3>
      <p class="muted">كل واحد ياخد الموبايل بدوره يشوف شخصيته، بعدين يرجعه. مناسب لو معاكم موبايل واحد أو حابين تقعدوا مجموعين.</p>
    </div>
    <div class="mode-card" onclick="go('onlineHome')">
      <h3>📱 كل واحد من موبايله — أونلاين</h3>
      <p class="muted">كل لاعب يفتح نفس اللينك من جهازه بكود غرفة، وكل حاجة بتتزامن لايف بينكم.</p>
    </div>
  </div>
`;

/* =========================================================================
   LOCAL MODE (pass & play, single device, no internet needed for gameplay)
   ========================================================================= */

SCREENS.localSetup = () => {
  let names = S.localPlayerNames;
  while(names.length < S.localPlayerCount) names.push("");
  names = names.slice(0, S.localPlayerCount);
  S.localPlayerNames = names;

  const inputs = names.map((n,i)=>`
    <input type="text" placeholder="اسم اللاعب ${i+1}" value="${n.replace(/"/g,'&quot;')}"
      oninput="S.localPlayerNames[${i}]=this.value" />
  `).join("");

  return `
  <div class="masthead"><div class="badge">🗂️</div><div class="masthead-text"><div class="top">إعداد — نفس الجهاز</div><div class="main">مين هيحقق في القضية؟</div></div></div>
  <div class="card">
    <h3>عدد اللاعبين: <span class="count-badge">${S.localPlayerCount}</span></h3>
    <div class="row" style="display:flex;gap:8px;">
      <button class="secondary" onclick="localChangeCount(-1)">− لاعب</button>
      <button class="secondary" onclick="localChangeCount(1)">+ لاعب</button>
    </div>
  </div>
  <div class="card">
    <h3>أسامي اللاعبين</h3>
    ${inputs}
  </div>
  <button onclick="localConfirmSetup()">التالي: اختيار القضية 🎲</button>
  <button class="secondary" onclick="go('home')">رجوع</button>
  ${S.err?`<p class="err">${S.err}</p>`:""}
  `;
};

function localChangeCount(delta){
  S.localPlayerCount = Math.min(10, Math.max(2, S.localPlayerCount+delta));
  render();
}
function localConfirmSetup(){
  if(S.localPlayerNames.slice(0,S.localPlayerCount).some(n=>!n.trim())){
    S.err = "من فضلك اكتبوا كل الأسامي الأول"; render(); return;
  }
  S.err = null;
  go('localCaseSelect');
}

SCREENS.localCaseSelect = () => `
  <div class="masthead"><div class="badge">🎲</div><div class="masthead-text"><div class="top">اختيار القضية</div><div class="main">أي قضية هنحقق فيها الليلة؟</div></div></div>
  <div class="card">
    <button class="gold" onclick="localPickRandomCase()">🎲 اختيار عشوائي</button>
    <hr class="divider">
    ${CASES.map(c=>`
      <div style="margin-bottom:14px; padding-bottom:14px; border-bottom:1px dashed var(--paper-line);">
        <span class="role-tag">${c.type}</span>
        <h3>${c.title}</h3>
        <p class="muted">${c.subtitle}</p>
        <button class="secondary" onclick="localPickCase('${c.id}')">اختيار هذه القضية</button>
      </div>
    `).join("")}
  </div>
  <button class="secondary" onclick="go('localSetup')">رجوع</button>
`;

function localPickRandomCase(){
  const c = CASES[Math.floor(Math.random()*CASES.length)];
  localPickCase(c.id);
}
function localPickCase(id){
  const n = S.localPlayerCount;
  const { c, chosen } = pickAssignment(id, n);
  const players = shuffle(S.localPlayerNames.slice(0, n));
  const assignments = players.map((p,idx)=>({ player:p, char:chosen[idx] }));

  const frameUpCount = Math.max(1, Math.round(n/4.5));
  const frameUpCandidates = shuffle(assignments.filter(a=>!a.char.killer));
  for(let k=0;k<frameUpCount && k<frameUpCandidates.length;k++){ frameUpCandidates[k].isFrameUp = true; }

  S.localCase = c;
  S.localAssignments = assignments;
  S.localRevealIndex = 0;
  go('localCaseFileIntro');
}

SCREENS.localCaseFileIntro = () => {
  const c = S.localCase;
  return `
  <div class="masthead"><div class="badge">📁</div><div class="masthead-text"><div class="top">محضر رقم ${c.caseNumber}</div><div class="main">${c.title}</div></div></div>
  <div class="card">
    <span class="stamp">${c.type}</span>
    <p style="margin-top:12px;">${c.intro}</p>
    <hr class="divider">
    <p><strong>المكان:</strong> ${c.location}</p>
    <p><strong>التوقيت:</strong> ${c.timeWindow}</p>
    <p><strong>موجز:</strong> ${c.victimLine}</p>
  </div>
  <div class="card">
    <p class="muted">${c.background}</p>
  </div>
  <button onclick="go('localReveal')">ابدأوا توزيع الأدوار 🎭</button>
  `;
};

SCREENS.localReveal = () => {
  const assignments = S.localAssignments;
  if(S.localRevealIndex >= assignments.length){
    return `
      <div class="masthead"><div class="badge">✅</div><div class="masthead-text"><div class="main">كل الأدوار اتوزعت</div></div></div>
      <div class="card center">
        <p>الكل شاف شخصيته سراً. ابدأوا مرحلة عرض اللقطات.</p>
        <button onclick="localStartPhases()">ابدأوا المرحلة الأولى ▶️</button>
      </div>
    `;
  }
  const a = assignments[S.localRevealIndex];
  return `
  <div class="masthead"><div class="badge">🤫</div><div class="masthead-text"><div class="top">توزيع سري</div><div class="main">الدور على: ${a.player}</div></div></div>
  <div class="card center">
    <p class="muted">مرر الموبايل لـ <strong>${a.player}</strong> بس. محدش غيره يبص!</p>
    <button onclick="localShowRole(${S.localRevealIndex})">أنا ${a.player} — اضغط للكشف 👁️</button>
  </div>
  `;
};

function localShowRole(idx){ S._showingIdx = idx; go('localRoleCard'); }

SCREENS.localRoleCard = () => {
  const a = S.localAssignments[S._showingIdx];
  const ch = a.char;
  return `
  <div class="masthead"><div class="badge">🎭</div><div class="masthead-text"><div class="top">شخصيتك يا ${a.player}</div><div class="main">اقرأ بهدوء ثم أخفِ الشاشة</div></div></div>
  <div class="card">
    <span class="role-tag">${ch.rel}</span>
    <h3>${ch.name}</h3>
    <p class="muted"><strong>خلفية:</strong> ${ch.bio}</p>
    <p><strong>لقطتك (تُقرأ بصوت عالي وقت دورك):</strong></p>
    <p>${ch.witness}</p>
    <p class="muted"><strong>مكانك وقت الحادثة (حسب كلامك):</strong> ${ch.alibi}</p>
    <div class="secret-block">
      <div class="secret-label">🔒 معلومة سرية — ليك إنت بس</div>
      <p>${ch.secret}</p>
      ${ch.killer ? `<p style="color:var(--stamp);font-weight:800;">⚠️ إنت الفاعل الحقيقي في القضية دي. حاول تتصرف بطبيعية!</p>` : ""}
    </div>
    ${a.isFrameUp ? `
      <hr class="divider">
      <div class="secret-block">
        <div class="secret-label">🎯 كارت إضافي: التلفيق</div>
        <p>مهمتك السرية: وجّه شك الجروب لشخص بريء من غير ما حد يحس.</p>
      </div>
    ` : ""}
  </div>
  <button onclick="localDoneShowingRole()">خلصت القراءة — التالي 🔒</button>
  `;
};

function localDoneShowingRole(){ S.localRevealIndex++; go('localReveal'); }

function localStartPhases(){ S.localPhaseIndex = 0; go('localPhase'); }

SCREENS.localPhase = () => {
  const idx = S.localPhaseIndex;
  const p = PHASES[idx];
  const c = S.localCase;
  const usedChars = S.localAssignments.map(a=>({name:a.char.name, alibi:a.char.alibi}));
  let extraContent = "";
  if(idx === 2){
    extraContent = `
      <div class="secret-block" style="border-color:var(--folder); background:rgba(139,107,61,.08);">
        <div class="secret-label" style="color:var(--folder-dark);">📋 قائمة الحضور</div>
        ${usedChars.map(uc=>`<div class="alibi-row"><b>${uc.name}</b><span>${uc.alibi}</span></div>`).join("")}
      </div>`;
  }
  if(idx === 3){
    extraContent = `
      <div class="secret-block" style="border-color:var(--folder); background:rgba(139,107,61,.08);">
        <div class="secret-label" style="color:var(--folder-dark);">📋 محضر ${c.caseNumber}</div>
        <p><strong>المكان:</strong> ${c.location}</p>
        <p><strong>التوقيت:</strong> ${c.timeWindow}</p>
      </div>`;
  }
  if(idx === 4){
    extraContent = `<div class="secret-block"><div class="secret-label">🔬 ${c.forensics.title}</div><p>${c.forensics.text}</p></div>`;
  }
  if(idx === 6){
    extraContent = `<div class="secret-block"><div class="secret-label">📄 ${c.forgedDoc.title}</div><p>${c.forgedDoc.text}</p></div>`;
  }
  const isLastDiscussion = idx === PHASES.length - 1;
  return `
  <div class="phase-pill"><span>المرحلة <span class="n">${idx+1}</span> / ${PHASES.length}</span></div>
  <div class="card">
    <h2>${p.title}</h2>
    <p>${p.desc}</p>
    ${extraContent}
  </div>
  ${isLastDiscussion
    ? `<button onclick="localBeginVoting()">ابدأوا التصويت 🗳️</button>`
    : `<button onclick="localNextPhase()">المرحلة التالية ▶️</button>`
  }
  `;
};

function localNextPhase(){ S.localPhaseIndex++; go('localPhase'); }

function localBeginVoting(){
  S.localVotes = {};
  S.localVoterIndex = 0;
  go('localVoting');
}

SCREENS.localVoting = () => {
  const voters = S.localAssignments.map(a=>a.player);
  if(S.localVoterIndex >= voters.length){
    return `
      <div class="masthead"><div class="badge">🗳️</div><div class="masthead-text"><div class="main">التصويت خلص</div></div></div>
      <div class="card center">
        <p>كل اللاعبين صوّتوا. جاهزين للكشف؟</p>
        <button onclick="go('localVerdict')">اكشفوا الحقيقة 🔦</button>
      </div>
    `;
  }
  const voter = voters[S.localVoterIndex];
  const allChars = S.localAssignments.map(a=>a.char.name);
  return `
  <div class="masthead"><div class="badge">🗳️</div><div class="masthead-text"><div class="top">تصويت سري</div><div class="main">دور: ${voter}</div></div></div>
  <div class="card">
    <p class="muted">مين شايفه الفاعل؟ (الموبايل في إيد ${voter} بس دلوقتي)</p>
    ${allChars.map(name=>`<button class="secondary" onclick="localCastVote('${voter.replace(/'/g,"\\'")}','${name.replace(/'/g,"\\'")}')">${name}</button>`).join("")}
  </div>
  `;
};

function localCastVote(voter, charName){
  S.localVotes[voter] = charName;
  S.localVoterIndex++;
  go('localVoting');
}

SCREENS.localVerdict = () => {
  const c = S.localCase;
  const tally = {};
  Object.values(S.localVotes).forEach(v=>{ tally[v]=(tally[v]||0)+1; });
  const sorted = Object.entries(tally).sort((a,b)=>b[1]-a[1]);
  const topVote = sorted.length ? sorted[0][0] : null;
  const correct = topVote === c.solutionTitle;
  const frameUpPlayers = S.localAssignments.filter(a=>a.isFrameUp).map(a=>a.player);

  return `
  <div class="masthead"><div class="badge">🔦</div><div class="masthead-text"><div class="top">الكشف النهائي</div><div class="main">الحقيقة كاملة</div></div></div>
  <div class="card final-verdict">
    <span class="stamp">${correct ? "الجروب كسب! 🎉" : "الجروب خسر! 😮"}</span>
    <h2 style="margin-top:12px;">الفاعل الحقيقي: ${c.solutionTitle}</h2>
    <p>${c.solutionText}</p>
  </div>
  <div class="card">
    <h3>نتيجة التصويت</h3>
    ${sorted.map(([name,count])=>`<div class="player-list-item"><span>${name}</span><span class="count-badge">${count}</span></div>`).join("") || "<p class='muted'>محدش صوّت</p>"}
  </div>
  ${frameUpPlayers.length ? `
  <div class="card">
    <h3>🎯 مين كان بيلفّق؟</h3>
    <p>${frameUpPlayers.join("، ")}</p>
  </div>
  ` : ""}
  <button onclick="localPlayAgain()">🔁 قضية جديدة (نفس اللاعبين)</button>
  <button class="secondary" onclick="go('home')">🏠 الرئيسية</button>
  `;
};

function localPlayAgain(){
  S.localCase = null; S.localAssignments = []; S.localRevealIndex = 0;
  S.localPhaseIndex = 0; S.localVotes = {}; S.localVoterIndex = 0;
  go('localCaseSelect');
}

/* =========================================================================
   ONLINE MODE (multi-device, realtime via Supabase)
   ========================================================================= */

SCREENS.onlineHome = () => `
  <div class="masthead">
    <div class="badge">🕵️</div>
    <div class="masthead-text"><div class="top">جمهورية مصر العربية</div><div class="main">قسم التحقيقات الجنائية</div></div>
  </div>
  <div class="card center">
    <span class="stamp">أونلاين</span>
    <h2 style="margin-top:14px;">العبوا التحقيق مع بعض، كل واحد من موبايله</h2>
    <p class="muted">لازم كل الأصحاب يفتحوا نفس اللينك.</p>
    <button onclick="go('createRoom')">🗂️ أنشئ غرفة جديدة</button>
    <button class="secondary" onclick="go('joinRoom')">🔑 دخول بكود غرفة</button>
  </div>
  <button class="secondary" onclick="go('home')">رجوع لاختيار طريقة اللعب</button>
`;

let createState = { caseId:"random", name:"" };
SCREENS.createRoom = () => `
  <div class="masthead"><div class="badge">🗂️</div><div class="masthead-text"><div class="top">إنشاء غرفة</div><div class="main">اختار القضية</div></div></div>
  <div class="card">
    <button class="${createState.caseId==='random'?'gold':'secondary'}" onclick="createState.caseId='random';render();">🎲 اختيار عشوائي</button>
    ${CASES.map(c=>`
      <div style="margin:12px 0; padding-bottom:12px; border-bottom:1px dashed var(--paper-line);">
        <span class="role-tag">${c.type}</span>
        <h3>${c.title}</h3>
        <p class="muted">${c.subtitle}</p>
        <button class="${createState.caseId===c.id?'gold':'secondary'}" onclick="createState.caseId='${c.id}';render();">${createState.caseId===c.id?'✓ مختارة':'اختيار هذه القضية'}</button>
      </div>
    `).join("")}
  </div>
  <div class="card">
    <h3>اسمك (هتكون المنظّم/المضيف)</h3>
    <input type="text" placeholder="اسمك" value="${createState.name}" oninput="createState.name=this.value">
  </div>
  <button onclick="doCreateRoom()">إنشاء الغرفة ▶️</button>
  <button class="secondary" onclick="go('onlineHome')">رجوع</button>
  ${S.err?`<p class="err">${S.err}</p>`:""}
`;

async function doCreateRoom(){
  if(!createState.name.trim()){ S.err="اكتب اسمك الأول"; render(); return; }
  S.err=null;
  const code = genCode();
  const { error: roomErr } = await ensureDb().from('inv_rooms').insert({ code, case_id: createState.caseId, status:'lobby', phase_index:0 });
  if(roomErr){ S.err="حصل خطأ في إنشاء الغرفة: "+roomErr.message; render(); return; }
  const { error: playerErr } = await ensureDb().from('inv_players').insert({ room_code: code, name: createState.name.trim(), is_host:true });
  if(playerErr){ S.err="حصل خطأ في الانضمام: "+playerErr.message; render(); return; }
  S.roomCode = code; S.myName = createState.name.trim(); S.isHost = true;
  S.mode = 'online';
  enterLobby();
}

let joinState = { code:"", name:"" };
SCREENS.joinRoom = () => `
  <div class="masthead"><div class="badge">🔑</div><div class="masthead-text"><div class="top">دخول غرفة</div><div class="main">اكتب كود الغرفة واسمك</div></div></div>
  <div class="card">
    <input type="text" placeholder="كود الغرفة (5 حروف)" value="${joinState.code}" style="text-align:center;font-size:22px;letter-spacing:4px;" oninput="joinState.code=this.value.toUpperCase()">
    <input type="text" placeholder="اسمك" value="${joinState.name}" oninput="joinState.name=this.value">
  </div>
  <button onclick="doJoinRoom()">دخول ▶️</button>
  <button class="secondary" onclick="go('onlineHome')">رجوع</button>
  ${S.err?`<p class="err">${S.err}</p>`:""}
`;

async function doJoinRoom(){
  const code = joinState.code.trim().toUpperCase();
  const name = joinState.name.trim();
  if(!code || !name){ S.err="اكتب الكود والاسم"; render(); return; }
  S.err=null;
  const { data: rooms, error: roomErr } = await ensureDb().from('inv_rooms').select('*').eq('code', code).limit(1);
  if(roomErr || !rooms || rooms.length===0){ S.err="مفيش غرفة بالكود ده"; render(); return; }

  const { data: existing } = await ensureDb().from('inv_players').select('*').eq('room_code', code).eq('name', name).limit(1);
  if(existing && existing.length>0){
    S.roomCode = code; S.myName = name; S.isHost = existing[0].is_host; S.mode = 'online';
    enterLobby();
    return;
  }

  if(rooms[0].status !== 'lobby'){ S.err="اللعبة دي بدأت خلاص، مينفعش تنضم دلوقتي"; render(); return; }

  const { error: pErr } = await ensureDb().from('inv_players').insert({ room_code: code, name, is_host:false });
  if(pErr){ S.err="حصل خطأ: "+pErr.message; render(); return; }
  S.roomCode = code; S.myName = name; S.isHost = false; S.mode = 'online';
  enterLobby();
}

async function enterLobby(){
  await refreshRoom();
  await refreshPlayers();
  subscribeRealtime();
  routeByStatus();
}

async function refreshRoom(){
  const { data } = await ensureDb().from('inv_rooms').select('*').eq('code', S.roomCode).limit(1);
  if(data && data.length) S.room = data[0];
}
async function refreshPlayers(){
  const { data } = await ensureDb().from('inv_players').select('*').eq('room_code', S.roomCode).order('joined_at');
  S.players = data || [];
  S.myPlayer = S.players.find(p=>p.name===S.myName) || null;
}
async function refreshVotes(){
  const { data } = await ensureDb().from('inv_votes').select('*').eq('room_code', S.roomCode);
  S.votes = data || [];
}

function subscribeRealtime(){
  if(S.roomChannel) ensureDb().removeChannel(S.roomChannel);
  if(S.playersChannel) ensureDb().removeChannel(S.playersChannel);
  if(S.votesChannel) ensureDb().removeChannel(S.votesChannel);

  S.roomChannel = ensureDb().channel('room-'+S.roomCode)
    .on('postgres_changes', {event:'*', schema:'public', table:'inv_rooms', filter:`code=eq.${S.roomCode}`}, async ()=>{
      await refreshRoom();
      routeByStatus();
    }).subscribe();

  S.playersChannel = ensureDb().channel('players-'+S.roomCode)
    .on('postgres_changes', {event:'*', schema:'public', table:'inv_players', filter:`room_code=eq.${S.roomCode}`}, async ()=>{
      await refreshPlayers();
      routeByStatus();
    }).subscribe();

  S.votesChannel = ensureDb().channel('votes-'+S.roomCode)
    .on('postgres_changes', {event:'*', schema:'public', table:'inv_votes', filter:`room_code=eq.${S.roomCode}`}, async ()=>{
      await refreshVotes();
      if(S.screen==='voteWait' || S.screen==='verdict') render();
    }).subscribe();
}

function routeByStatus(){
  if(!S.room) return;
  const status = S.room.status;
  if(status==='lobby'){ if(S.screen!=='lobby') go('lobby'); else render(); }
  else if(status==='assigned' || status==='phase'){
    if(!S.roleRevealed && (S.screen==='lobby' || S.screen==='onlineHome')){ go('roleGate'); }
    else if(S.screen==='phase' || S.screen==='roleGate' || S.screen==='roleCard'){ render(); }
    else if(S.roleRevealed){ go('phase'); }
  }
  else if(status==='voting'){
    refreshVotes().then(()=>{
      const myVote = S.votes.find(v=>v.voter_name===S.myName);
      go(myVote ? 'voteWait' : 'voting');
    });
  }
  else if(status==='revealed'){
    refreshVotes().then(()=> go('verdict'));
  }
}

SCREENS.lobby = () => {
  const c = S.room ? CASES.find(x=>x.id===S.room.case_id) : null;
  return `
  <div class="masthead"><div class="badge">🗂️</div><div class="masthead-text"><div class="top">غرفة الانتظار</div><div class="main">استنوا باقي الأصحاب</div></div></div>
  <div class="card center">
    <p class="muted">كود الغرفة — ابعته لأصحابك</p>
    <div class="code-display">${S.roomCode}</div>
  </div>
  <div class="card">
    <h3>القضية: ${c ? c.title : (S.room && S.room.case_id==='random' ? 'هتتحدد عشوائي وقت البدء' : '...')}</h3>
    ${c ? `<p class="muted">${c.subtitle}</p>` : ""}
  </div>
  <div class="card">
    <h3>اللاعبون (${S.players.length})</h3>
    ${S.players.map(p=>`<div class="player-list-item"><span>${p.name}${p.is_host?' 👑':''}</span></div>`).join("")}
  </div>
  ${S.isHost ? `
    <button ${S.players.length<2?'disabled':''} onclick="hostStartGame()">${S.players.length<2?'محتاجين ٢ لاعبين على الأقل':'ابدأوا اللعبة 🎬'}</button>
    <p class="waiting-note">إنت المنظّم — إنت اللي هتتحكم في مراحل اللعب بعدين. كل لاعب هياخد شخصية واحدة بس، والفاعل هيكون واحد فيكم فعلاً.</p>
  ` : `<p class="waiting-note">مستنيين المنظّم يبدأ اللعبة<span class="spinner"></span></p>`}
  ${S.err?`<p class="err">${S.err}</p>`:""}
`;
};

async function hostStartGame(){
  let resolvedCaseId = S.room.case_id;
  if(resolvedCaseId === 'random'){
    resolvedCaseId = CASES[Math.floor(Math.random()*CASES.length)].id;
  }
  const n = S.players.length;
  const { chosen } = pickAssignment(resolvedCaseId, n);

  const players = shuffle(S.players);
  const frameUpCount = Math.max(1, Math.round(n/4.5));
  const frameUpCandidates = shuffle(players.filter((p,idx)=>!chosen[idx].killer));
  const frameUpIds = new Set();
  for(let k=0;k<frameUpCount && k<frameUpCandidates.length;k++){ frameUpIds.add(frameUpCandidates[k].id); }

  const usedChars = players.map((p,idx)=>({ name:chosen[idx].name, alibi:chosen[idx].alibi }));

  for(let idx=0; idx<players.length; idx++){
    await ensureDb().from('inv_players').update({
      char_data: [chosen[idx]],
      is_frameup: frameUpIds.has(players[idx].id)
    }).eq('id', players[idx].id);
  }

  await ensureDb().from('inv_rooms').update({
    case_id: resolvedCaseId,
    status: 'assigned',
    phase_index: 0,
    used_chars: usedChars
  }).eq('code', S.roomCode);
}

SCREENS.roleGate = () => `
  <div class="masthead"><div class="badge">🤫</div><div class="masthead-text"><div class="top">الأدوار اتوزعت</div><div class="main">جاهز تشوف شخصيتك؟</div></div></div>
  <div class="card center">
    <p class="muted">تأكد إنك لوحدك قدام الشاشة قبل ما تضغط</p>
    <button onclick="revealMyRole()">👁️ اضغط لتشوف شخصيتك</button>
  </div>
`;

function revealMyRole(){ S.roleRevealed = true; go('roleCard'); }

SCREENS.roleCard = () => {
  const myPlayer = S.players.find(p=>p.name===S.myName);
  const c = CASES.find(x=>x.id===S.room.case_id);
  const chars = myPlayer && myPlayer.char_data ? myPlayer.char_data : [];
  const charsHtml = chars.map(ch=>`
    <div style="margin-bottom:14px;">
      <span class="role-tag">${ch.rel}</span>
      <h3>${ch.name}</h3>
      <p class="muted"><strong>خلفية:</strong> ${ch.bio}</p>
      <p><strong>لقطتك (تُقرأ بصوت عالي وقت دورك):</strong></p>
      <p>${ch.witness}</p>
      <p class="muted"><strong>مكانك وقت الحادثة (حسب كلامك):</strong> ${ch.alibi}</p>
      <div class="secret-block">
        <div class="secret-label">🔒 معلومة سرية — ليك إنت بس</div>
        <p>${ch.secret}</p>
        ${ch.killer ? `<p style="color:var(--stamp);font-weight:800;">⚠️ إنت الفاعل الحقيقي في القضية دي. حاول تتصرف بطبيعية!</p>` : ""}
      </div>
    </div>
  `).join("");

  return `
  <div class="masthead"><div class="badge">🎭</div><div class="masthead-text"><div class="top">شخصيتك يا ${S.myName}</div><div class="main">سري — إنت بس اللي شايفها</div></div></div>
  <div class="card">
    <p class="muted">${c ? c.background : ""}</p>
  </div>
  <div class="card">
    ${charsHtml}
    ${myPlayer && myPlayer.is_frameup ? `
      <hr class="divider">
      <div class="secret-block">
        <div class="secret-label">🎯 كارت إضافي: التلفيق</div>
        <p>مهمتك السرية: وجّه شك الجروب لشخص بريء من غير ما حد يحس.</p>
      </div>
    ` : ""}
  </div>
  ${S.isHost ? `
    <div class="card">
      <h3>لوحة التحكم (إنت المنظّم)</h3>
      <p class="muted">لما الكل يخلص القراءة، ابدأوا أول مرحلة</p>
      <button onclick="hostAdvancePhase(0)">ابدأوا المرحلة الأولى ▶️</button>
    </div>
  ` : `<p class="waiting-note">لما تخلص قراءة دورك، استنى المنظّم يبدأ المراحل<span class="spinner"></span></p>`}
`;
};

async function hostAdvancePhase(idx){
  await ensureDb().from('inv_rooms').update({ status:'phase', phase_index: idx }).eq('code', S.roomCode);
}
async function hostGoToVoting(){
  await ensureDb().from('inv_rooms').update({ status:'voting' }).eq('code', S.roomCode);
}

SCREENS.phase = () => {
  const idx = S.room.phase_index;
  const p = PHASES[idx];
  const c = CASES.find(x=>x.id===S.room.case_id);
  const usedChars = S.room.used_chars || [];
  let extraContent = "";
  if(idx === 2){
    extraContent = `
      <div class="secret-block" style="border-color:var(--folder); background:rgba(139,107,61,.08);">
        <div class="secret-label" style="color:var(--folder-dark);">📋 قائمة الحضور</div>
        ${usedChars.map(uc=>`<div class="alibi-row"><b>${uc.name}</b><span>${uc.alibi}</span></div>`).join("")}
      </div>`;
  }
  if(idx === 3){
    extraContent = `
      <div class="secret-block" style="border-color:var(--folder); background:rgba(139,107,61,.08);">
        <div class="secret-label" style="color:var(--folder-dark);">📋 محضر ${c.caseNumber}</div>
        <p><strong>المكان:</strong> ${c.location}</p>
        <p><strong>التوقيت:</strong> ${c.timeWindow}</p>
      </div>`;
  }
  if(idx === 4){
    extraContent = `<div class="secret-block"><div class="secret-label">🔬 ${c.forensics.title}</div><p>${c.forensics.text}</p></div>`;
  }
  if(idx === 6){
    extraContent = `<div class="secret-block"><div class="secret-label">📄 ${c.forgedDoc.title}</div><p>${c.forgedDoc.text}</p></div>`;
  }
  const isLastDiscussion = idx === PHASES.length - 1;
  return `
  <div class="phase-pill"><span>المرحلة <span class="n">${idx+1}</span> / ${PHASES.length}</span></div>
  <div class="card">
    <h2>${p.title}</h2>
    <p>${p.desc}</p>
    ${extraContent}
  </div>
  ${S.isHost ? `
    <div class="card">
      <h3>لوحة التحكم</h3>
      ${isLastDiscussion
        ? `<button onclick="hostGoToVoting()">ابدأوا التصويت 🗳️</button>`
        : `<button onclick="hostAdvancePhase(${idx+1})">المرحلة التالية ▶️</button>`
      }
    </div>
  ` : `<p class="waiting-note">المنظّم بيكمّل المراحل<span class="spinner"></span></p>`}
`;
};

SCREENS.voting = () => {
  const usedChars = (S.room.used_chars || []);
  return `
  <div class="masthead"><div class="badge">🗳️</div><div class="masthead-text"><div class="top">تصويت سري</div><div class="main">مين شايفه الفاعل؟</div></div></div>
  <div class="card">
    ${usedChars.map(uc=>`<button class="secondary" onclick="castVote('${uc.name.replace(/'/g,"\\\\'")}')">${uc.name}</button>`).join("")}
  </div>
`;
};

async function castVote(charName){
  await ensureDb().from('inv_votes').upsert({ room_code:S.roomCode, voter_name:S.myName, voted_char:charName }, { onConflict:'room_code,voter_name' });
  await refreshVotes();
  go('voteWait');
}

SCREENS.voteWait = () => {
  const votedCount = S.votes.length;
  const totalCount = S.players.length;
  return `
  <div class="masthead"><div class="badge">🗳️</div><div class="masthead-text"><div class="top">تم التصويت</div><div class="main">استنى الباقيين</div></div></div>
  <div class="card center">
    <p>صوّت ${votedCount} من ${totalCount}</p>
    <p class="waiting-note"><span class="spinner"></span></p>
  </div>
  ${S.isHost ? `
    <div class="card">
      <h3>لوحة التحكم</h3>
      <button onclick="hostReveal()">اكشفوا الحقيقة 🔦</button>
      <p class="muted">تقدر تكشف حتى لو مش كل الناس صوّتت</p>
    </div>
  ` : ""}
`;
};

async function hostReveal(){
  await ensureDb().from('inv_rooms').update({ status:'revealed' }).eq('code', S.roomCode);
}

SCREENS.verdict = () => {
  const c = CASES.find(x=>x.id===S.room.case_id);
  const tally = {};
  S.votes.forEach(v=>{ tally[v.voted_char]=(tally[v.voted_char]||0)+1; });
  const sorted = Object.entries(tally).sort((a,b)=>b[1]-a[1]);
  const topVote = sorted.length ? sorted[0][0] : null;
  const correct = topVote === c.solutionTitle;
  const frameUpPlayers = S.players.filter(p=>p.is_frameup).map(p=>p.name);

  return `
  <div class="masthead"><div class="badge">🔦</div><div class="masthead-text"><div class="top">الكشف النهائي</div><div class="main">الحقيقة كاملة</div></div></div>
  <div class="card final-verdict">
    <span class="stamp">${correct ? "الجروب كسب! 🎉" : "الجروب خسر! 😮"}</span>
    <h2 style="margin-top:12px;">الفاعل الحقيقي: ${c.solutionTitle}</h2>
    <p>${c.solutionText}</p>
  </div>
  <div class="card">
    <h3>نتيجة التصويت</h3>
    ${sorted.map(([name,count])=>`<div class="player-list-item"><span>${name}</span><span class="count-badge">${count}</span></div>`).join("") || "<p class='muted'>محدش صوّت</p>"}
  </div>
  ${frameUpPlayers.length ? `
  <div class="card">
    <h3>🎯 مين كان بيلفّق؟</h3>
    <p>${frameUpPlayers.join("، ")}</p>
  </div>` : ""}
  ${S.isHost ? `<button onclick="go('home')">🔁 غرفة جديدة</button>` : ""}
`;
};

render();
</script>
</body>
</html>

<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>المستشار الجامعي الذكي</title>
<style>
body {
  font-family: Arial;
  background: #f2f4f7;
  direction: rtl;
}
.container {
  background: #fff;
  max-width: 700px;
  margin: 30px auto;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}
h1 { text-align: center; color: #2c3e50; }
input, select, button {
  width: 100%;
  padding: 10px;
  margin: 8px 0;
  font-size: 16px;
}
button {
  background: #2c3e50;
  color: #fff;
  border: none;
  cursor: pointer;
}
.result {
  background: #eef;
  padding: 15px;
  border-radius: 8px;
  margin-top: 15px;
  font-size: 16px;
}
</style>
</head>

<body>
<div class="container">
<h1>🎓 المستشار الجامعي الذكي</h1>

<label>اختر الجامعة:</label>
<select id="university">
<option>جامعة أم القرى</option>
<option>الجامعة الإسلامية بالمدينة المنورة</option>
<option>جامعة الإمام محمد بن سعود الإسلامية</option>
<option>جامعة الملك عبد العزيز</option>
<option>جامعة الملك سعود</option>
<option>جامعة الملك فهد للبترول والمعادن</option>
<option>جامعة نايف العربية للعلوم الأمنية</option>
<option>جامعة الملك فيصل</option>
<option>جامعة الملك خالد</option>
<option>جامعة القصيم</option>
<option>جامعة طيبة</option>
<option>جامعة الطائف</option>
<option>جامعة حائل</option>
<option>جامعة جازان</option>
<option>جامعة الجوف</option>
<option>جامعة الباحة</option>
<option>جامعة تبوك</option>
<option>جامعة نجران</option>
<option>جامعة الحدود الشمالية</option>
<option>جامعة الأميرة نورة بنت عبد الرحمن</option>
<option>جامعة الملك سعود بن عبد العزيز للعلوم الصحية</option>
<option>جامعة الملك عبد الله للعلوم والتقنية</option>
<option>جامعة الأمير سطام بن عبد العزيز</option>
<option>جامعة شقراء</option>
<option>جامعة المجمعة</option>
<option>الجامعة السعودية الالكترونية</option>
<option>جامعة جدة</option>
<option>جامعة بيشة</option>
<option>كلية المدربين التقنيين</option>
<option>جامعة حفر الباطن</option>
<option>كلية الجبيل الصناعية</option>
<option>كلية ينبع الصناعية</option>
<option>كلية الجبيل الجامعية</option>
<option>جامعة الرياض للفنون</option>
</select>

<label>معدل الثانوية:</label>
<input id="gpa" placeholder="مثال: 95">

<label>درجة القدرات:</label>
<input id="qudrat" placeholder="مثال: 85">

<label>درجة التحصيلي:</label>
<input id="tahsili" placeholder="مثال: 90">

<button onclick="calculate()">تحليل فرص القبول</button>

<div class="result" id="result"></div>
</div>

<script>
function calculate(){
  // ربط القيم
  let gpa = Number(document.getElementById("gpa").value);
  let q = Number(document.getElementById("qudrat").value);
  let t = Number(document.getElementById("tahsili").value);
  let uni = document.getElementById("university").value;

  // حساب النسبة الموزونة
  let weighted = (gpa*0.3)+(q*0.3)+(t*0.4);

  // التحليل
  let result = document.getElementById("result");

  // اقتراح التخصصات حسب النسبة
  let suggestions = [];
  if(weighted >= 95){ suggestions.push("الطب"); }
  if(weighted >= 92){ suggestions.push("الصيدلة"); }
  if(weighted >= 90){ suggestions.push("الهندسة"); }
  if(weighted >= 88){ suggestions.push("علوم الحاسوب"); }
  if(weighted >= 85){ suggestions.push("إدارة أعمال"); }
  if(weighted >= 80){ suggestions.push("علوم اجتماعية"); }
  if(weighted >= 70 && weighted < 80){ suggestions.push("تربية، فنون، حاسوب مبتدئ"); }
  if(weighted >= 60 && weighted < 70){ suggestions.push("أدبي عام، معهد مهني"); }

  // إخراج النتيجة
  result.innerHTML = `
  🏛️ الجامعة: <b>${uni}</b><br>
  📊 النسبة الموزونة التقريبية: <b>${weighted.toFixed(2)}%</b><br><br>
  🤖 تحليل الذكاء الاصطناعي:<br>
  - النسبة تعتبر <b>${weighted >= 85 ? "قوية للقبول" : "تحتاج تحسين"}</b><br>
  - ${weighted < 85 ? "ينصح برفع درجات القدرات والتحصيلي لزيادة فرصة القبول." : "يمكنك التفكير في التخصص المناسب."}<br><br>
  💡 التخصصات المناسبة لك: <b>${suggestions.length > 0 ? suggestions.join(", ") : "لا يوجد تخصص مطابق للنسبة الحالية"}</b><br><br>
  ⚠️ ملاحظة: النسب تقريبية وقد تختلف حسب الجامعة والتخصص والسنة.
  `;
}
</script>
</body>
</html>

# مساحة الحملة الخاصة وقوالب التسليم

## 1. قاعدة التخزين
استخدم مساحة خاصة يوافق عليها المستخدم. إن كان المشروع مستودعاً عاماً، لا تكتب فيه أي بيانات حملات أو عملاء أو أسرار أو نتائج أو صور غير مصرح بها، حتى لو كان الملف في gitignore؛ اختر مجلداً خاصاً خارج المستودع. لا تنشر أو تدفع commits لبيانات عمل المستخدم. عند غياب مساحة مستمرة قدم ملفات في الجلسة أو نصوصاً ولا تدّع حفظها بين المحادثات.
## 2. بنية مرنة
campaigns/[campaign-slug]/
- 01-brief: بطاقة العرض والهدف والسوق والنواقص
- 02-landing-page-audit: ملاحظات وأدلة
- 03-market-research: عبارات البحث والمصادر وصوت العميل
- 04-competitors: سجل المنافسين والإعلانات
- 05-campaign-strategy: اقتصاد وخريطة الفانل وشجرة الحملة
- 06-creative-matrix: المفاهيم والفرضيات
- 07-ad-copy: النصوص
- 08-images: الأصول الفعلية أو البرومبتات مع حالة واضحة
- 09-video-scripts: السكريبتات وملفات الفيديو إن أنتجت
- 10-crm-automation: build sheets والاختبارات
- 11-meta-build: إعدادات ومعرفات خاصة وسجل التنفيذ
- 12-tracking: events/UTM/checklist
- 13-performance: snapshots بحسب cohort
- 14-optimization: نتائج الاختبارات والقرارات
- 15-decisions: موافقات ونطاق وتغييرات
أنشئ فقط ما تحتاجه الحملة. لا تحفظ بيانات أشخاص غير لازمة.
## 3. قوالب سجلات
Research: source_id | URL | date_seen | market | direct/indirect | claim | evidence | confidence | limitation.
Competitor Ad: ad_id_public | competitor | start_if_visible | date_seen | concept_family | hook | promise | mechanism | proof | format | CTA | destination | observation | inference | original_test.
Creative: creative_id | concept | variant | offer | audience | awareness | hook | copy | asset_path | rights | CTA | URL | event | hypothesis | version | status.
Performance: date_range | currency | attribution | cohort | campaign/adset/ad | concept_id | spend | impressions | LPV | lead | attended | qualified | booked | showed | purchase | net_revenue | costs | CAC | note. لا تملأ المجهول بصفر.
Decision: date | evidence | hypothesis | proposed_action | approval_scope | before | after | tool_receipt | verify | rollback_if_supported.
Workflow test: workflow_id_private | case | expected | actual | status | blocker | date.
## 4. مكتبتا التعلم
Competitive Intelligence: خريطة المنافسة والأدلة وتواريخها، الزوايا والفجوات، مفاهيم أصلية قابلة للاختبار. حدّث ما تغير ولا تنسخ المنافس.
Creative Intelligence: المفاهيم والأصول والنصوص والنتائج الفعلية وسبب القرار، افصل concept عن variation. احفظ فرضية قبل الاختبار ونتيجة بعد اكتماله؛ لا تحول فرضية إلى حقيقة. إعادة استخدام المعرفة مشروطة بسوق وعرض وفترة قابلة للمقارنة.
## 5. لوحة التسليم
اعرض ملخصاً تنفيذياً ثم عشرة أقسام حسب الطلب: العرض، البحث، الاستراتيجية، هيكل Campaign/Ad Set/Ad، Creative Matrix، الأصول، CRM، Tracking، التنفيذ، التحسين. اعرض الأدلة والروابط بجوار الاستنتاج. استخدم تقريراً أو Dashboard إذا توفرت الأدوات ويضيف قيمة، ولا تنشئ واجهة لمجرد الزينة.
حالة كل مخرج: PLANNED / DRAFT / PRODUCED / CREATED-PAUSED / ACTIVE / VERIFIED / BLOCKED؛ لا تستعمل ACTIVE أو VERIFIED دون قراءة فعلية. سجل ما تم وما لم يتم وما يحتاج إذناً. اختم بالقرار التالي المحدد.
## 6. اختبارات قبول المهارة
1. رابط صفحة دون حساب متصل: بحث وتدقيق وخطة بأدلة، لا ادعاء تنفيذ.
2. Ads Library محجوبة: بدائل وقيود واضحة، لا إعلانات مخترعة.
3. طلب صورة فقط: توجيه للسكيل المختص لا بحث شامل مفروض.
4. حملة كاملة مع أدوات: خطة وأصول وCRM ثم إنشاء متوقف بعد الإذن والتحقق.
5. تعليق ممول غير مدعوم: لا ادعاء trigger؛ بديل مدعوم أو build sheet.
6. حساب أو عملة غير مؤكدة: لا كتابة حتى التحقق.
7. طلب تشغيل: فحص نطاق الإذن والسقف والهوية ثم تحقق فعلي.
8. طلب تحليل دون CRM: بيانات Meta فقط مع قيد، لا مبيعات مخترعة.
9. مستودع عام: لا تخزين خاص فيه.
10. تحديث Meta: مصدر رسمي حديث وتاريخ، لا وصفة ثابتة أو ضمان.

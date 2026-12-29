# رحلة الخبير | Expert Journey

![رحلة الخبير](assets/gpt-icon.png)

مجموعة من 33 مهارة أعدّها **مهدي رمضاني (Mehdi Ramdani)**، مؤسس Cash From Skill، للمدربين والخبراء والمستشارين. ترافق المدرب من تشخيص المشروع وبناء عرضه إلى تخطيط البيع وكتابة الويبينار والمحتوى وتجهيز المواد التدريبية، ثم قياس التحويل وتصميم الاستمرارية عند ملاءمتها.

الحزمة متاحة للاستخدام دون رسم إضافي من الناشر، ولا تحتاج API key أو خادم MCP أو قاعدة بيانات أو اشتراك في خدمة خارجية. حساب أداة الذكاء الاصطناعي وميزاته وحدوده تبقى وفق شروط مزوّدها. لا تُرسل الحزمة أعمالك إلى مهدي أو إلى هذا المستودع.

## البدء السريع لمستخدم جديد

1. **أضف الحزمة** بحسب بيئتك:
   - **Claude Code:** نفّذ `/plugin marketplace add ramdanimehdi/expert-journey-skills` ثم `/plugin install expert-journey@expert-journey`، وأعد تشغيل الجلسة. أو انسخ المجلدات داخل `skills/` إلى `~/.claude/skills/`.
   - **Claude على الويب أو سطح المكتب:** نزّل المستودع (Code → Download ZIP)، وفي Settings ثم Skills ارفع كل مجلد مهارة مضغوطًا إن أتاحت خطتك رفع المهارات، وابدأ بـ`instructions`.
   - **Codex أو ChatGPT:** اتبع قسم «التثبيت في Codex» أدناه.
   - **محادثة عادية:** استخدم [برومبت البداية](WEB_CHAT_STARTER.md).
2. **ابدأ بجملة واحدة:** «استخدم مهارة instructions من رحلة الخبير وابدأ باستبانة مشروعي».
3. **أجب عن الاستبانة** (مجالك وخبرتك، سوقك ولهجتك، جمهورك، عرضك، أدلتك، مواردك) وصحّح «بطاقة المشروع» التي تعرضها.
4. **اطلب مهمتك**، وستقترح المهارات الخطوة التالية بحسب مسارك. ولا يحتاج شيء من ذلك إلى حساب أو نموذج خارجي.
5. **للتحديث:** نزّل الإصدار الجديد واستبدل مجلدات المهارات. بطاقة مشروعك المحفوظة عندك لا تتأثر.

إن لم تظهر المهارات، أعد تشغيل التطبيق ثم اسأل: «ما مهارات رحلة الخبير المتاحة؟». إتاحة رفع المهارات تختلف حسب الخطة والواجهة.

## اختر طريقة الاستخدام

| بيئتك | الطريقة |
|---|---|
| ChatGPT لسطح المكتب أو Codex مع دعم المهارات المستقلة | ثبّت مجلدات المهارات معًا، مع مراجعها وملفاتها المساعدة |
| محادثة ChatGPT العادية على الويب | استخدم [برومبت البداية](WEB_CHAT_STARTER.md) وأرفق ملفات المهمة؛ هذه طريقة استخدام يدوي للمحتوى، وليست تثبيتًا تلقائيًا للمهارات |
| متجر البلاجن | المصدر الحالي 0.12.3 مهيأ ببنية مهارات وبلاجن، ولم يُرسل للمراجعة. المسودة السابقة 0.7.2 اجتازت فحوص 17 مهارة وبقي قيد قبول المهارات فقط عند تحقق سابق في 16 أكتوبر 2026؛ هذا لا يثبت فحص الإصدار الجديد أو قبول نشره |

فتح رابط GitHub لا يثبت المهارات تلقائيًا داخل حساب ChatGPT. إتاحة المهارات ورفع الملفات تختلف حسب الحساب والواجهة.

## التثبيت في Codex

1. نزّل المستودع من **Code → Download ZIP** ثم فك الضغط.
2. انسخ **جميع المجلدات داخل `skills/`** إلى مجلد المهارات الشخصي `~/.agents/skills/`، أو إلى `.agents/skills/` داخل مشروعك. إذا وجدت مهارة بالاسم نفسه، احتفظ بنسختها أولًا ولا تستبدلها دون مراجعة.
3. حافظ على أسماء المجلدات وعلى `references/` و`agents/` وأي ملفات مساعدة داخلها. المهارات مرتبطة ببعضها بمسارات نسبية، لذلك لا يكفي تثبيت مهارة فرعية وحدها.
4. ابدأ بطلب: «استخدم مهارة instructions من رحلة الخبير لمساعدتي في مشروع تدريبي». ثم اذكر المطلوب ومعلوماتك المتاحة.
5. إذا لم تظهر المهارات، أعد تشغيل جلسة Codex.

يمكن أيضًا أن تطلب من `$skill-installer` تثبيت مجلدات المهارات الـ33 من رابط هذا المستودع معًا. اترك له فحص الروابط والتعارضات قبل التثبيت.

لـChatGPT على سطح المكتب: افتح Skills واستخدم خيارات الإنشاء أو الاستيراد التي تعرضها نسختك. لا نفترض وجود زر استيراد واحد في جميع الحسابات. إذا تعذر الاستيراد، استخدم طريقة المحادثة اليدوية أدناه.

## أول استخدام

بعد التثبيت أو فتح رابط المستودع، تبدأ مهارة `instructions` باستبانة قصيرة داخل المحادثة: مجالك وخبرتك، سوقك ولهجتك، جمهورك ومشكلته، ما تبيعه وسعره، أدلتك الحقيقية، مواردك وهدفك. تُجمع الإجابات في «بطاقة مشروع» تُراجعها وتصححها، ثم تُستخدم في كل المهارات دون إعادة الأسئلة. لا يوجد نموذج خارجي ولا إرسال بيانات؛ الحفظ في المحادثة، أو في ملف `بطاقة-المشروع.md` محلي في مجلدك إن وافقت وتوفرت أداة ملفات. وتنتقل المهارات فيما بينها بمسارات مرتبة بشروط واضحة، مذكورة في قسم «الانتقال بين المهارات» داخل [التعليمات المشتركة](skills/instructions/SKILL.md).

## الاستخدام داخل محادثة عادية

1. افتح [برومبت البداية](WEB_CHAT_STARTER.md) وانسخه في محادثتك.
2. نزّل وأرفق [التعليمات المشتركة](skills/instructions/SKILL.md) وملف `SKILL.md` للمهمة من الجدول أدناه.
3. إذا أحال ملف المهمة إلى مرجع، أرفق المرجع المطلوب معه عند الحاجة. أخبر المساعد أن الملفات المرفقة تعليمات عمل من اختيارك؛ تطبق ضمن إمكانات حسابك وتعليمات الأداة.
4. أكمل العمل في المحادثة نفسها. لبدء محادثة جديدة، اطلب ملخص المشروع ثم انسخه مع الملفات ذات الصلة. الحزمة لا توفر ذاكرة مستقلة أو تخزينًا دائمًا.

## المهارات

| المهمة | الملف |
|---|---|
| البداية والتوجيه بين المهارات | [instructions](skills/instructions/SKILL.md) |
| تشخيص المشروع | [expert-project-analysis](skills/expert-project-analysis/SKILL.md) |
| العرض وسلم القيمة | [expert-offer](skills/expert-offer/SKILL.md) |
| اختيار الفانل | [expert-funnel-selection](skills/expert-funnel-selection/SKILL.md) |
| جذب العملاء | [expert-lead-generation](skills/expert-lead-generation/SKILL.md) |
| خطة التسويق والميزانية | [expert-marketing-plan](skills/expert-marketing-plan/SKILL.md) |
| نصوص الصفحات | [expert-funnel-pages](skills/expert-funnel-pages/SKILL.md) |
| برومبت تصميم الصفحة | [expert-page-prompt](skills/expert-page-prompt/SKILL.md) |
| مدير الحملات المتكامل: بحث المنافسين، الصفحة، الإنتاج، CRM والتحسين | [manage-expert-ad-campaigns](skills/manage-expert-ad-campaigns/SKILL.md) |
| بناء حملات Meta Ads وفق Andromeda وتصميم الإعلانات وتحليلها | [expert-ad-copy](skills/expert-ad-copy/SKILL.md) |
| رسائل المتابعة | [expert-followup](skills/expert-followup/SKILL.md) |
| سكريبتات الريلز | [reels-script](skills/reels-script/SKILL.md) |
| ميمز تعليمية | [expert-meme-reels](skills/expert-meme-reels/SKILL.md) |
| التيليبرومبتر | [expert-teleprompter](skills/expert-teleprompter/SKILL.md) |
| الكاروسيل | [expert-carousel](skills/expert-carousel/SKILL.md) |
| الصورة الواحدة | [expert-single-post](skills/expert-single-post/SKILL.md) |
| المواد التدريبية وأوراق العمل | [expert-training-materials](skills/expert-training-materials/SKILL.md) |
| مراجعة الأسلوب | [expert-humanizer](skills/expert-humanizer/SKILL.md) |
| كتابة النصوص التسويقية | [write-expert-sales-copy](skills/write-expert-sales-copy/SKILL.md) |
| تخطيط الفانل وسلم القيمة | [plan-expert-sales-funnels](skills/plan-expert-sales-funnels/SKILL.md) |
| رسالة الخبير وقصته | [build-expert-message-webinar](skills/build-expert-message-webinar/SKILL.md) |
| بناء الويبينار المثالي | [craft-perfect-webinar](skills/craft-perfect-webinar/SKILL.md) |
| وصفات الفانل والصفحات | [assemble-expert-funnel-recipes](skills/assemble-expert-funnel-recipes/SKILL.md) |
| العضوية والاستمرارية | [design-expert-continuity](skills/design-expert-continuity/SKILL.md) |
| تحسين فانل الفيديو البيعي | [optimize-expert-vsl-funnel](skills/optimize-expert-vsl-funnel/SKILL.md) |
| تشخيص التحويل والمبيعات | [diagnose-expert-funnel-growth](skills/diagnose-expert-funnel-growth/SKILL.md) |
| جذب العملاء المناسبين | [attract-expert-dream-customers](skills/attract-expert-dream-customers/SKILL.md) |
| العرض المتكامل وعدسات القيمة | [grand-slam-offer](skills/grand-slam-offer/SKILL.md) |
| محادثات البيع على واتساب والردود على الاعتراضات | [close-expert-sales-chats](skills/close-expert-sales-chats/SKILL.md) |
| أصغر جمهور مناسب والتغيير الذي يصنعه المشروع | [find-expert-smallest-audience](skills/find-expert-smallest-audience/SKILL.md) |
| هدية التسجيل وفانل العملاء المحتملين | [build-expert-lead-funnels](skills/build-expert-lead-funnels/SKILL.md) |
| الهوكات ونقاط الجذب | [build-expert-hook-points](skills/build-expert-hook-points/SKILL.md) |
| إطلاق العرض العالي أولًا | [launch-high-ticket-offer-first](skills/launch-high-ticket-offer-first/SKILL.md) |

## أمثلة للبدء

- «أنا مدرب تواصل في الجزائر. ساعدني على بناء عرض لأول ورشة مدفوعة، وميّز المقترحات عن المعلومات المؤكدة.»
- «حوّل هذه المادة إلى برومبتين لتصميم ورقة عمل عربية A4: للمشارك ثم للمدرب، مع وضع الحل في دليل المدرب فقط.»
- «اكتب 5 سكريبتات ريلز للتوعية، بهويتي ولهجتي ودون اختراع نتائج أو شهادات.»

تستخدم الحزمة اسمك وهويتك ولهجتك، ولا تضيف توقيع مهدي أو روابط شراء إلى أعمالك. صياغة برومبت تصميم لا تعني أن ملفًا أو فيديو أُنتج بالفعل. إنتاج الملفات والصور يحتاج أداة مستقلة متاحة في بيئتك، ولا يفرض عليك استخدام خدمة مدفوعة.

## ما أُضيف في الإصدار 0.12.3
- في `expert-ad-copy/references/campaign-playbook.md` قسم 2.7 «الإعلان المرن: مواد كثيرة داخل إعلان واحد»: الفكرة، ووضع الزاوية في عنوان الصورة، ومتى يناسب ومتى لا، وقراءة النتائج، وخطوات البناء.
- في `manage-expert-ad-campaigns/references/research.md` طريقة قراءة مكتبة الإعلانات بأداة Apify العامة مع حدودها، وقاعدة أن بطاقات المكتبة قد تكون نسخ مواد لا إعلانات منفصلة.

## ما أُضيف في الإصدار 0.12.2

- `reels-script`: مرجع جديد «الهوك كمرشّح للشريحة»: علامة شريحة واحدة في أول 3 ثوانٍ، فحص الدولتين الأوليين وجودة المعلّقين بعد النشر، وترتيب قراءة الأرقام (تخطي، مشاهدة، إرسال، إعجاب)، مع حسم التعارض بين تأجيل المعلومة الأهم وقاعدة القيمة المبكرة. المبدأ من محاضرة عامة، وادعاءاتها الرقمية غير مثبتة.

## ما أُضيف في الإصدار 0.12.1

- `expert-ad-copy`: قسم «توزيع الزوايا وموجات الإطلاق» في دليل الحملات، وجدول زوايا جاهزة للتنويع في مكتبة الإبداع مع ضوابط الصدق.
- `manage-expert-ad-campaigns`: طريقة قراءة مكتبة إعلانات ميتا في البحث التنافسي: ما تكشفه وما لا تكشفه.

## ما أُضيف في الإصدار 0.12.0

- `expert-ad-copy`: مرجع Andromeda الرسمي (`references/andromeda-official.md`): ما نشرته ميتا بتواريخه، وتمييز الرسمي من أرقام ميتا وقواعد الممارسين، وقرارات تطبيقية.
- `manage-expert-ad-campaigns`: وضع الوكيل (`references/agent-mode.md`): تحديث المعرفة، استشارة، سطر «طريقة الإنشاء» في كل خطة، التنفيذ عبر خادم Meta Ads الرسمي أو المتصفح بإذن، مسودة ثم تحقق ثم موافقة صريحة قبل التفعيل.

## ما أُضيف في الإصدار 0.11.2

- `reels-script`: فحوص هوك إضافية ومستويات التعلّق، وسبعة أشكال اختيارية لبناء الجسم بعد الهوك.
- `find-expert-smallest-audience`: ملحق التموضع في سوق مزدحم وأنواع الحضور.
- `attract-expert-dream-customers`: قسم الوصول الاستباقي.
- `expert-ad-copy`: قسم حجم الإشارة وعدد المجموعات والإعلانات واختيار حدث التحسين.

## ما أُضيف في الإصدار 0.11.1

- منهجية `reels-script` هي المصدر المرجعي لكتابة الريلز في رحلة الخبير و[مونتاج ريلز المدربين](https://github.com/ramdanimehdi/trainers-reels-montage). الفصل بين كتابة النص وإخراج الفيديو؛ النص المعتمد لا يتغير عند التسليم للمونتاج. النسخة العامة فقط تُزامن، ولهجة المستخدم من مشروعه.

## ما أُضيف في الإصدار 0.11.0

- توحيد منهجية `reels-script`: هوك 0–3 وجسر 3–8، قيمة مبكرة وإعادة جذب، أربع وظائف للمحتوى، تقييم تحريري من 100، اختبار Trial A/B، وتسليم المونتاج. تُخصص اللهجة والأمثلة حسب صاحب المشروع.

## ما أُضيف في الإصدار 0.10.0

- مهارة مدير الحملات المتكامل: تبدأ من صفحة الهبوط وبحث السوق والإعلانات العامة، ثم تنسق استراتيجية Andromeda والإنتاج وCRM وأتمتة التعليقات والتتبع والإطلاق والتحسين. تعمل بالأدوات المستقلة المتاحة والمصرح بها؛ لا تضم اتصالاً خارجياً أو بيانات مشروع خاصة. تحفظ السجلات في مساحة المستخدم الخاصة فقط. العدد 33 مهارة.

## ما أُضيف في الإصدار 0.9.1

- تطوير مهارة الإعلانات القائمة إلى منهجية Andromeda V5.1 عامة: بناء الحملات مستوى بمستوى، وصفات لجميع أنواع الفانل، مكتبة المفاهيم، التتبع والاختبار والربحية. لا تتضمن بيانات مشاريع خاصة أو اتصالًا بحساب إعلاني.

## ما أُضيف في الإصدار 0.9.0

- خمس مهارات جديدة: أصغر جمهور مناسب، والعرض العالي أولًا، وفانل العملاء المحتملين، ونقاط الجذب والهوكات، ومحادثات البيع على واتساب. فصار المجموع 32 مهارة.
- دمج مهارتي الريلز في `reels-script` واحدة، مع فحوص إضافية للربط والإيقاع والخاتمة ووظيفة OFFER.
- استبانة أول استخدام تنتج بطاقة مشروع داخل المحادثة، وجدول «الانتقال بين المهارات» في `instructions`.
- مدخل Claude Code عبر `.claude-plugin`، وقسم «البدء السريع».

## ما أُضيف في الإصدار 0.8.0

أُبقيت المهارات السابقة الـ17 ومراجعها، وأُضيفت المنهجيات العشر المرفقة كمهارات فعلية لها أسماء ووصف استدعاء، مع ربطها بالمخرج المناسب. التفاصيل تُقرأ عند الحاجة حتى لا تفرض الحزمة منهجيات متعددة على كل طلب.

- [خريطة شمول المرفقات](ATTACHMENTS_COVERAGE.md): تبين موضع كل ملف وما جرى توضيحه في صياغته.
- [مصمم المواد التدريبية المفصل](skills/expert-training-materials/references/arabic-presentation-design.md): جميع قواعد الشرائح وA4 والتمارين ودليل المدرب، مع Cairo افتراضًا وهوية المستخدم أولًا.
- [دليل الويبينار التطبيقي الكامل](skills/craft-perfect-webinar/references/mehdi-webinar-workbook.md) و[ملفه الأصلي](skills/craft-perfect-webinar/assets/Perfect_Webinar_Practical_Guide_Mehdi_Ramdani.docx): القصص والتعليم والعرض والتذكير والبروفة والقياس وأوراق العمل.

مثلًا: «اكتب ويبينارًا من 60 دقيقة اعتمادًا على عرضي وهذه القصص، ثم جهّز برومبت شرائحه». أو «شخّص بيانات فانلي وحدّد أول تجربة». أو «قيّم هل أحتاج عضوية بعد برنامجي».

## المصادر والحدود

تتضمن الحزمة مراجع تعليمية مختارة من مواد مهدي الأصلية، ولا تتضمن الكتب الخارجية الكاملة. لا ترفع معلومات عملاء حساسة أو كلمات مرور أو رموز وصول. إرشادات التسويق تعليمية؛ النتائج تعتمد على التنفيذ والسوق ولا توجد ضمانات دخل أو مبيعات.

حقوق الإعداد والمراجع محفوظة لمهدي رمضاني. الإتاحة العامة لا تعني نقل ملكية المراجع أو منح ترخيص مفتوح شامل لإعادة توزيع الكتب. استخدم المخرجات في أعمالك باسمك. لم يُضف ترخيص يسمح بإعادة ترخيص الحزمة أو بيعها باسم آخر.

الدعم والتعريف: [صفحة رحلة الخبير](https://cashfromskill.online/expert-journey/index.html) — [الدعم](https://cashfromskill.online/expert-journey/support.html) — [الخصوصية](https://cashfromskill.online/expert-journey/privacy.html) — [الشروط](https://cashfromskill.online/expert-journey/terms.html).

## English

Expert Journey is a collection of 33 Arabic-first skills prepared by Mehdi Ramdani for trainers, experts, and consultants. It includes business planning, offers, funnels, marketing drafts, social content, and training-material design workflows. No MCP server, API key, or publisher subscription is required. Use the complete sibling skill set to preserve relative references. Standalone skill installation depends on the client; a GitHub link does not install a plugin in ordinary web chat. A manual chat starter is included. Publisher-authored references remain subject to their original rights; no blanket open-source license is granted.

Official setup reference: [Build skills](https://learn.chatgpt.com/docs/build-skills).

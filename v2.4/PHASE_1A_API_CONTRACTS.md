# عقود API Phase 1A — Phase 1A API Contracts v2.4

> **DRAFT NOT APPROVED** — ملحق مواصفة Phase 1A. لا تنفيذ ولا وعد توافق قبل اعتماد.

## 1. اصطلاحات

- قاعدة: `/api/v1` لمستأجر، `/api/v1/platform` لمنصة منفصلة صلاحية ومسارًا. تغيير كاسر إصدار جديد؛ حقل اختياري مضاف متوافق.
- JSON UTF-8، تواريخ RFC3339 UTC، معرفات UUID نصية، أموال مستقبلية نص Decimal لا رقم float (لا أموال 1A).
- كل استجابة `X-Request-Id`؛ جسم نجاح `{data, meta?}` وخطأ `{error:{code,message_ar,details?,request_id}}`. رسائل عربية، رموز ثابتة إنجليزية.
- ترقيم: `?limit=50&cursor=...` حد أقصى مقترح 200، فرز قائمة بيضاء لكل مورد، تصفية حقول معلنة فقط؛ مجهول يرفض 400 لا يتجاهل صامتًا.
- أخطاء: 400 `validation_failed`، 401 `unauthenticated`، 403 `permission_denied`، 404 `resource_not_found` (يشمل مورد مستأجر آخر بلا كشف)، 409 `conflict/idempotency_conflict/limit_exceeded/tenant_suspended`، 429 `rate_limited` مع `Retry-After`، 500 `internal_error` بلا تفاصيل داخلية.
- سياق: من Cookie جلسة فقط. `tenant_id/company_id` في جسم/مسار لا ينشئ سياقًا؛ اختلافه عن جلسة 404. مسارات بلا سياق محددة صراحة: دخول، استرداد، قبول دعوة، اختيار سياق، صحة.
- Idempotency: ترويسة `Idempotency-Key` إلزامية لإنشاء تجهيز/شركة/فرع/عضوية/دعوة/تصدير/منحة دعم؛ نطاقها tenant+company+عملية وبصمة حمولة.
- Audit: كل كتابة حساسة في جدول مسارات. حد معدل: عام بحسب IP+حساب/جلسة؛ قيم تصميم في ملحق أمن، وتثبت قبل pilot.
- صلاحيات 1A مغلقة: `tenant.read/update`, `company.read/create/update`, `branch.read/create/update`, `membership.read/invite/update/disable`, `role.read/create/update/assign`, `settings.read/update`, `file.read/upload/delete`, `export.create/download`, `audit.read`, `support.request/approve/read`, ومنصة: `platform.tenant.provision/suspend/reactivate`, `platform.entitlement.update`, `platform.support.grant`, `platform.ops.read`. مدير مستأجر يملك صلاحيات مستأجر افتراضيًا عدا منح دعم لنفسه واعتماد حذف.

## 2. مسارات هوية وسياق (بلا سياق أو سياق اختياري)

| Method/Route | غرض | مصادقة/صلاحية | سياق | Idem/Audit/Rate |
|---|---|---|---|---|
| POST `/auth/login` | دخول بريد/كلمة مرور (+MFA إن لزم) | لا | لا | Audit نجاح/فشل، Rate صارم |
| POST `/auth/logout` | إلغاء جلسة حالية | جلسة | أي | Audit |
| POST `/auth/password-reset/request` | طلب استرداد رد موحد | لا | لا | Rate صارم، بريد Outbox |
| POST `/auth/password-reset/confirm` | تعيين كلمة مرور برمز | رمز | لا | Audit، إلغاء جلسات |
| POST `/invitations/accept` | قبول دعوة وإنشاء/ربط هوية | رمز دعوة | لا | Audit |
| GET `/me` | هوية وعضويات وسياق حالي | جلسة | اختياري | — |
| GET `/me/contexts` | مستأجرون/شركات مسموحة للاختيار | جلسة | لا | — |
| POST `/me/context` | اختيار/تبديل مستأجر+شركة(+فرع) جلسة جديدة | جلسة+عضوية | ينشئ | Audit، Rate |
| POST `/me/mfa/enroll` `/me/mfa/confirm` `/me/mfa/disable` | MFA ذاتي بحسب قرار §4.5 مواصفة | جلسة+كلمة مرور | أي | Audit |
| GET `/health/live` `/health/ready` | صحة بلا بيانات | لا/داخلي ready | لا | Rate |

مثال تبديل سياق:

```json
// POST /api/v1/me/context
{"tenant_id":"<uuid-from-me-contexts>","company_id":"<uuid>","branch_id":null}
// 200 + Set-Cookie جلسة جديدة، القديمة ملغاة
{"data":{"tenant":{"id":"...","name":"..."},"company":{"id":"...","name":"..."},"branch":null,"permissions":["company.read"]}}
// عضوية غير موجودة أو شركة مستأجر آخر
{"error":{"code":"resource_not_found","message_ar":"السياق المطلوب غير متاح","request_id":"..."}}
```

## 3. مسارات مستأجر (سياق جلسة إلزامي)

| Method/Route | غرض | صلاحية | Idem/Audit |
|---|---|---|---|
| GET `/tenant` PATCH `/tenant` | قراءة/تحديث اسم وإعدادات هوية مستأجر | tenant.read/update | Audit تحديث |
| GET/POST `/companies` GET/PATCH `/companies/{id}` | شركات مستأجر، إنشاء بحد | company.* | Idem إنشاء، Audit |
| GET/POST `/branches` GET/PATCH `/branches/{id}` | فروع شركة سياق | branch.* | Idem إنشاء، Audit |
| GET `/memberships` POST `/memberships/invite` PATCH `/memberships/{id}` POST `/memberships/{id}/disable` | عضويات ودعوة ونطاقات وأدوار | membership.* | Idem دعوة، Audit كل تغيير |
| GET/POST `/roles` GET/PATCH `/roles/{id}` | أدوار مستأجر وصلاحيات كتالوج | role.* | Audit |
| GET `/permissions` | كتالوج صلاحيات 1A تعريف عام | جلسة سياق | — |
| GET/PATCH `/settings/tenant` GET/PATCH `/settings/company` | مفاتيح مسجلة فقط | settings.* | Audit قيمة سابقة مقنعة |
| POST `/files` GET `/files/{id}` GET `/files/{id}/download` DELETE `/files/{id}` | رفع/بيانات/تنزيل مضبوط/أرشفة ملف | file.* | Audit رفع/تنزيل/حذف، Rate رفع |
| POST `/exports` GET `/exports` GET `/exports/{id}` GET `/exports/{id}/download` | تصدير مستأجر/شركة سياق | export.* | Idem إنشاء، Audit طلب/تنزيل |
| GET `/audit-logs` | Audit مستأجر مقنع مرقم | audit.read | — |
| POST `/support-requests` GET `/support-grants` POST `/support-grants/{id}/approve` POST `/support-grants/{id}/revoke` | طلب/موافقة/إلغاء دعم قراءة فقط | support.* | Idem طلب، Audit |
| GET `/entitlements` | استحقاق وحدود فعالة قراءة | tenant.read | — |

مخططات جوهرية: إنشاء شركة `{code,name,country_code,base_currency,timezone,fiscal_year_start_month}` كلها تحقق شكل فقط في 1A بلا امتثال دولة؛ دعوة `{email,role_ids[],company_scope:{type:all|list,company_ids[]},branch_scope?}`؛ دور `{code,name,permission_codes[]}` من كتالوج فقط؛ إعدادات `{values:{key:value}}` مفاتيح مسجلة بأنواعها؛ تصدير `{scope:tenant|company}` وشركة من سياق لا جسم. استجابات تعيد `id,created_at,updated_at,version` وحقول مورد، بلا أسرار/بصمات.

## 4. مسارات منصة (Platform Admin فقط، بلا سياق مستأجر)

| Method/Route | غرض | صلاحية | Idem/Audit |
|---|---|---|---|
| POST `/platform/tenants/provision` | تجهيز مضبوط ودعوة مالك | platform.tenant.provision | Idem، Audit منصة |
| GET `/platform/tenants` GET `/platform/tenants/{id}` | قائمة/ملخص بلا بيانات أعمال | platform.ops.read | — |
| POST `/platform/tenants/{id}/suspend` `/reactivate` `/cancel` | حالة إدارية بسبب | platform.tenant.suspend/reactivate | Audit، إشعار |
| PUT `/platform/tenants/{id}/entitlements` | استحقاق/حدود أساسية | platform.entitlement.update | Audit قبل/بعد |
| POST `/platform/support-grants` POST `/platform/support-grants/{id}/end` | طلب منحة دعم وإنهاء | platform.support.grant | Idem، Audit منصة+مستأجر |
| GET `/platform/ops/health` GET `/platform/ops/jobs` GET `/platform/ops/backups` | صحة ومهام ميتة وفهرس نسخ بلا محتوى | platform.ops.read | — |
| POST `/platform/tenants/{id}/deletion-prepare` | تصدير أخير وتحضير حذف فقط | platform.tenant.suspend + اعتماد مزدوج مستقبلي | Idem، Audit |

دخول دعم فعلي ليس مسار API منصة لبيانات عميل؛ مشغّل يستعمل جلسة سياق مستأجر مقيدة بمنحة سارية قراءة فقط، وكل قراءة حساسة حدث دعم وAudit ظاهر للمستأجر. كتابة أثناء دعم 403.

## 5. قبول عقود

كل مسار كتابة له سلبيات: بلا جلسة 401، بلا صلاحية 403، مورد مستأجر/شركة آخر 404، سياق مفقود/متناقض رفض، مستأجر موقوف كتابة 409، Idempotency مكرر/متعارض، حد معدل 429. عقد بلا اختبار سلبي لا يدخل بوابة قبول.

> **DRAFT NOT APPROVED**

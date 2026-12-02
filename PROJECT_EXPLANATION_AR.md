# الدليل الشامل لشرح مشروع بوابة التدريب التعاوني (لإعداد الطلاب للمناقشة)

> [!NOTE]
> يركز هذا الدليل **حصرياً وبشكل دقيق** على **الصفحات الفعلية الشغالة والمعروضة حالياً في الموقع** وكل ما يرتبط بها من مسارات (Routes)، ومتحكمات (Controllers)، ونماذج (Models)، وقاعدة بيانات (MySQL وSeeders)، وواجهات (Blade Views)، وملفات إعدادات (Config)، وملفات جافاسكربت وتنسيق، مع إرفاق المسار الكامل لكل ملف وبنك شامل لأسئلة لجنة المناقشة.

---

## 1. نظرة عامة على المشروع والمعمارية (Architecture & Tech Stack)

**اسم المشروع:** بوابة التدريب التعاوني — التجمع الصحي الثاني بالرياض (Cooperative Training Portal).  
**الهدف من المشروع:** رقمنة رحلة التدريب التعاوني بالكامل؛ بحيث يتمكن الطالب/المتدرب من إنشاء حساب، استعراض المراكز الصحية التابعة للتجمع، تعبئة طلب التدريب التعاوني إلكترونياً، متابعة حالة طلبه، تحديث ملفه الشخصي، وطرح استفساراته عبر مساعد ذكي موثّق؛ بينما يمتلك مدير النظام لوحة مراجعة لاستعراض الطلبات واتخاذ قرار القبول أو الرفض مع إرسال بريد إلكتروني تلقائي للمتدرب.

### التقنيات المستخدمة (من ملف [composer.json](composer.json) و[package.json](package.json))
| الطبقة | التقنية / الحزمة | الوظيفة في المشروع |
| :--- | :--- | :--- |
| **الخادم الخلفي (Backend)** | **PHP 8.3+** و **Laravel 13** | بناء المسارات، المتحكمات، قواعد البيانات، التحقق، والبريد |
| **المصادقة (Authentication)** | **Laravel Fortify** | تسجيل الدخول، إنشاء الحساب، استعادة كلمة المرور، تقييد المحاولات (Rate Limiting) |
| **الواجهات (Frontend & UI)** | **Blade + Livewire 4 + Flux UI** | قوالب الصفحات ومكونات النماذج والأيقونات |
| **التنسيق والخطوط** | **Tailwind CSS v4 + IBM Plex Sans Arabic** | التصميم المتجاوب ودعم العربية (RTL) والإنجليزية (LTR) |
| **تجميع الأصول (Bundler)** | **Vite 8** | تجميع ملفات `app.css` و`app.js` |
| **قاعدة البيانات** | **MySQL** (عبر Eloquent ORM) | حفظ المستخدمين، طلبات التدريب، وقاعدة معرفة المساعد الذكي |

### مخطط المعمارية وتدفق الطلب (Request Lifecycle)

```mermaid
flowchart LR
    U["المستخدم (المتصفح)"] --> M["SetLocale Middleware"]
    M --> R["routes/web.php & Fortify"]
    R --> C["Controllers / Actions"]
    C --> V["Validation & Role Check"]
    V --> DB["Eloquent Models & Database"]
    V --> CFG["Config Catalogs (training / health-centers)"]
    C --> B["Blade Views + Tailwind/JS"]
    C --> MAIL["Mailable (TrainingApplicationDecision)"]
    B --> U
```

---

## 2. خريطة المسارات الشغالة في الموقع (Active Routes Map)

الملف الرئيسي للمسارات: [web.php](routes/web.php)  
ملف التهيئة والتسجيل للـ Middleware: [app.php](bootstrap/app.php)

| الرابط (URL) | الطريقة | الاسم البرمجي (Route Name) | الحماية (Middleware / Role) | المتحكم أو الواجهة | الوظيفة |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/` | `GET` | `entry` | عام | Redirect → `/login` | يحول أي زائر مباشرة لصفحة تسجيل الدخول |
| `/login` | `GET / POST` | `login` / `login.store` | ضيف (`guest`) + Rate Limit | Laravel Fortify + [LoginResponse.php](app/Http/Responses/LoginResponse.php) | تسجيل الدخول وتوجيه المدير للوحة الإدارة والمتدرب للرئيسية |
| `/register` | `GET / POST` | `register` / `register.store` | ضيف (`guest`) | Fortify + [CreateNewUser.php](app/Actions/Fortify/CreateNewUser.php) + [RegisterResponse.php](app/Http/Responses/RegisterResponse.php) | إنشاء حساب متدرب جديد وإعادته لتسجيل الدخول |
| `/forgot-password` | `GET / POST` | `password.request` / `password.email` | ضيف (`guest`) | Laravel Fortify | طلب رابط إعادة تعيين كلمة المرور |
| `/reset-password/{token}` | `GET / POST` | `password.reset` / `password.update` | ضيف (`guest`) | Fortify + [ResetUserPassword.php](app/Actions/Fortify/ResetUserPassword.php) | تعيين كلمة المرور الجديدة |
| `/home` | `GET` | `home` | عام (يتغير الهيدر حسب الدور) | [welcome.blade.php](resources/views/welcome.blade.php) | الصفحة الرئيسية التعريفية بالبرنامج |
| `/dashboard` | `GET` | `dashboard` | `auth`, `verified` | Closure في [web.php](routes/web.php#L25-L29) | توجيه ذكي: `admin` → لوحة الطلبات، `trainee` → `/home` |
| `/health-centers` | `GET` | `health-centers.index` | `auth`, `verified` (الجميع) | [HealthCenterController.php](app/Http/Controllers/HealthCenterController.php) | عرض وتصفية دليل المراكز الصحية (46 مركزاً) |
| `/training/application` | `GET` | `training.application` | `auth`, `verified` + `trainee` فقط | [TrainingApplicationController.php](app/Http/Controllers/TrainingApplicationController.php) (`index`) | عرض نموذج التقديم أو بطاقة متابعة الطلب |
| `/training/application` | `POST` | `training.application.store` | `auth`, `verified` + `trainee` فقط | [TrainingApplicationController.php](app/Http/Controllers/TrainingApplicationController.php) (`store`) | التحقق من البيانات وحفظ طلب التدريب |
| `/personal-profile` | `GET / PUT` | `training.profile` / `training.profile.update` | `auth`, `verified` | [ProfileController.php](app/Http/Controllers/ProfileController.php) | عرض وتحديث الملف الشخصي والصورة |
| `/admin/training-applications` | `GET` | `admin.training-applications.index` | `auth`, `verified` + `admin` فقط | [TrainingApplicationReviewController.php](app/Http/Controllers/Admin/TrainingApplicationReviewController.php) (`index`) | قائمة جميع طلبات التدريب للمدير |
| `/admin/training-applications/{id}` | `GET` | `admin.training-applications.show` | `auth`, `verified` + `admin` فقط | [TrainingApplicationReviewController.php](app/Http/Controllers/Admin/TrainingApplicationReviewController.php) (`show`) | عرض تفاصيل طلب تدريب معين |
| `/admin/training-applications/{id}/decision` | `POST` | `admin.training-applications.decide` | `auth`, `verified` + `admin` فقط | [TrainingApplicationReviewController.php](app/Http/Controllers/Admin/TrainingApplicationReviewController.php) (`decide`) | قبول أو رفض الطلب وإرسال البريد الإلكتروني |
| `/chatbot/ask` | `POST` | `chatbot.ask` | عام + `throttle:12,1` | [ChatbotController.php](app/Http/Controllers/ChatbotController.php) | نقطة نهاية JSON للمساعد الذكي |
| `/language/{locale}` | `POST` | `language.switch` | عام (`ar` أو `en`) | [LanguageController.php](app/Http/Controllers/LanguageController.php) | تبديل لغة الواجهة وحفظها في الجلسة |
| `/logout` | `POST` | `logout` | `auth` | Laravel Fortify | تسجيل الخروج وإنهاء الجلسة |

---

## 3. قاعدة البيانات والنماذج (Database Schema, Seeders & Models)

ملف إنشاء قاعدة البيانات في MySQL: [mysql_setup.sql](database/sql/mysql_setup.sql) (تُنشأ القاعدة باسم `cooperativeTraining` بترميز `utf8mb4_unicode_ci`).

### مخطط العلاقات بين الجداول (ER Diagram)

```mermaid
erDiagram
    USERS ||--o{ TRAINING_APPLICATIONS : "submits (user_id)"
    USERS ||--o{ TRAINING_APPLICATIONS : "reviews (reviewed_by)"
    USERS {
        bigint id PK
        string name
        string email UK
        string role "trainee | admin"
        string password
        string security_question
        string security_answer "hashed"
        string profile_photo_path
        string arabic_name
        string mobile
    }
    TRAINING_APPLICATIONS {
        bigint id PK
        bigint user_id FK
        string reference_number UK
        string national_id
        string student_id
        string arabic_name
        string first_name
        string middle_name
        string grandfather_name
        string last_name
        string gender
        string mobile
        string email
        string supervisor_name
        string supervisor_email
        string training_preference "onsite | remote"
        string training_type "it | business_administration"
        string country
        string university
        string degree
        string degree_major
        date training_start_date
        date training_end_date
        text note
        string status "under_review | accepted | rejected"
        bigint reviewed_by FK
        timestamp reviewed_at
        text decision_note
    }
    CHATBOT_KNOWLEDGE {
        bigint id PK
        string slug UK
        string category
        string question
        text answer
        json triggers
        string source_file
        string source_message_id
        date source_date
        boolean is_active
    }
```

### تفاصيل الجداول وملفات الأكواد المرتبطة بها

#### 1) جدول المستخدمين (`users`)
- **النموذج (Model):** [User.php](app/Models/User.php)
- **أهم ما في `User.php`:**
  - استخدام PHP 8 Attributes الحديثة في Laravel 13: `#[Fillable([...])]` و`#[Hidden([...])]` (حيث يُخفى `password` و`security_answer` و`remember_token` عند التحويل لـ JSON).
  - تشفير كلمة المرور تلقائياً عبر `'password' => 'hashed'` في `casts()`.
  - دالة `initials()` لاستخراج الحرف الأول والأخير من الاسم لعرضه كأفاتار بديل عند عدم وجود صورة شخصية.
  - علاقة `trainingApplications(): HasMany` تربط المستخدم بطلباته التدريبية.

#### 2) جدول طلبات التدريب (`training_applications`)
- **النموذج (Model):** [TrainingApplication.php](app/Models/TrainingApplication.php)
- **أهم ما في `TrainingApplication.php`:**
  - يحدد الحقول القابلة للتعبئة (`$fillable`) والتي تشمل بيانات المتدرب الشخصية والأكاديمية وبيانات المشرف وتواريخ التدريب وحالة الطلب وملاحظة القرار.
  - علاقتان في الموديل: `user()` (صاحب الطلب) و`reviewer()` (المدير الذي راجع الطلب عبر `reviewed_by`).
  - تحويل التواريخ تلقائياً إلى كائنات Carbon عبر `casts()` (`training_start_date`, `training_end_date`, `reviewed_at`).

#### 3) جدول قاعدة معرفة المساعد الذكي (`chatbot_knowledge`)
- **النموذج (Model):** [ChatbotKnowledge.php](app/Models/ChatbotKnowledge.php)
- **أهم ما في `ChatbotKnowledge.php`:**
  - عمود `triggers` من نوع `json` ويُحوّل تلقائياً لمصفوفة PHP عبر `'triggers' => 'array'`.
  - يحتوي على حقول التوثيق (`source_file`, `source_message_id`, `source_date`) لإظهار مصدر كل إجابة للمتدرب.
  - عمود `is_active` لتفعيل أو تعطيل أي معلومة دون حذفها.

#### 4) البذور البرمجية (Database Seeders)
- **ما هي البذور البرمجية (Seeders) وما فائدتها ولماذا نستخدمها؟**
  - البذور البرمجية هي ملفات PHP تُستخدم **لتعبئة قاعدة البيانات تلقائياً بالبيانات الأولية الأساسية** فور تشغيل المشروع على أي جهاز جديد، بدلاً من إدخال البيانات يدوياً في MySQL في كل مرة.
  - **لماذا نحتاجها تحديداً في هذا المشروع؟**
    1. **إنشاء حساب مدير النظام (`admin`):** شاشة التسجيل في الموقع (`/register`) تنشئ حسابات متدربين (`trainee`) فقط لأسباب أمنية، وبالتالي لا يمكن لأي شخص إنشاء حساب مدير من الواجهة؛ لذلك يقوم الـ Seeder بإنشاء حساب المدير تلقائياً في قاعدة البيانات.
    2. **تجهيز حساب تجريبي للمتدرب:** لتسهيل العرض والاختبار السريع أمام لجنة المناقشة.
    3. **تجهيز قاعدة معرفة المساعد الذكي (Chatbot):** حتى يعمل المساعد الذكي فور تشغيل الموقع بإجابات موثّقة جاهزة دون أن تكون قاعدة البيانات فارغة.
    4. **ضمان عدم التكرار وسهولة النقل:** استخدام `updateOrCreate` و`firstOrCreate` يسمح بإعادة تشغيل البذور أكثر من مرة دون تكرار السجلات أو حدوث أخطاء.
- **ملفات الـ Seeders في المشروع:**
  - [DatabaseSeeder.php](database/seeders/DatabaseSeeder.php): ينشئ حسابين افتراضيين باستخدام `updateOrCreate`:
    - **حساب المدير:** `admin@training.local` / `Admin@12345` (`role: 'admin'`)
    - **حساب متدرب تجريبي:** `test@example.com` / `Password@12345` (`role: 'trainee'`)
  - [ChatbotKnowledgeSeeder.php](database/seeders/ChatbotKnowledgeSeeder.php): يزرع 6 موضوعات أساسية موثّقة في جدول `chatbot_knowledge` (المشرفون، موقع التدريب، مشرفة تقييم المشروع الأول، مواضيع التدريب، فترة التدريب، المشاريع) باستخدام `firstOrCreate`.

---

## 4. الشرح التفصيلي لكل صفحة شغالة في الموقع وملفات الأكواد المرتبطة بها

### أولاً: منظومة المصادقة (تسجيل الدخول، إنشاء الحساب، استعادة كلمة المرور)

#### أ) صفحة تسجيل الدخول (`/login`)
- **ملف الواجهة:** [login.blade.php](resources/views/pages/auth/login.blade.php)
- **القالب الأب (Layout):** [auth.blade.php](resources/views/layouts/auth.blade.php) ← [simple.blade.php](resources/views/layouts/auth/simple.blade.php)
- **التحكم والمنطق:**
  - [FortifyServiceProvider.php](app/Providers/FortifyServiceProvider.php): يربط الواجهة بـ Fortify، ويضبط `RateLimiter::for('login')` بحد أقصى **5 محاولات في الدقيقة** لكل (بريد إلكتروني + عنوان IP) لمنع هجمات التخمين (Brute Force).
  - [LoginResponse.php](app/Http/Responses/LoginResponse.php): يخصص التوجيه بعد نجاح الدخول:
    - إذا كان `role === 'admin'` ← يوجه إلى `admin.training-applications.index`.
    - غير ذلك (`trainee`) ← يوجه إلى `home`.
  - [fortify.php](config/fortify.php): يضبط `username => 'email'` و`lowercase_usernames => true`.
- **تفاصيل مهمة في الواجهة:**
  - يوجد متغير `config('training.demo_login')` (من [training.php](config/training.php#L5)، افتراضياً `false`): يُستخدم فقط إذا أُريد تفعيل وضع المعاينة السريعة بدون مصادقة عبر `.env`.
  - تتضمن الصفحة زر تبديل اللغة `<x-language-switcher />` والمساعد الذكي `@include('partials.chatbot')`.

#### ب) صفحة إنشاء حساب جديد (`/register`)
- **ملف الواجهة:** [register.blade.php](resources/views/pages/auth/register.blade.php)
- **منطق إنشاء المستخدم:** [CreateNewUser.php](app/Actions/Fortify/CreateNewUser.php)
- **قواعد التحقق المشتركة (Traits):** [ProfileValidationRules.php](app/Concerns/ProfileValidationRules.php) و[PasswordValidationRules.php](app/Concerns/PasswordValidationRules.php)
- **استجابة ما بعد التسجيل:** [RegisterResponse.php](app/Http/Responses/RegisterResponse.php)
- **كيف تعمل خطوة بخطوة؟**
  1. يملأ المتدرب: الاسم (`name`)، البريد (`email`)، كلمة المرور وتأكيدها، **سؤال الأمان (`security_question`)**، و**إجابة الأمان (`security_answer`)**.
  2. في `CreateNewUser.php`: يتم التحقق من صحة المدخلات، ثم يُجبر الدور ليكون `'role' => 'trainee'` **في الخادم (Server-side)** لمنع أي شخص من تزوير الطلب ومنح نفسه صلاحية `admin`.
  3. تُشفّر إجابة الأمان بعد توحيد حالة الأحرف وحذف المسافات: `Hash::make(mb_strtolower(trim($input['security_answer'])))`.
  4. في `RegisterResponse.php`: بعد إنشاء الحساب، يقوم النظام بتسجيل خروج الجلسة التلقائية لـ Fortify ويوجّه المستخدم إلى `/login` مع رسالة نجاح `"Registration successful. You can now log in."` ليقوم بتسجيل الدخول بنفسه.

#### ج) صفحات استعادة كلمة المرور (`/forgot-password` و`/reset-password/{token}`)
- **ملفات الواجهة:** [forgot-password.blade.php](resources/views/pages/auth/forgot-password.blade.php) و[reset-password.blade.php](resources/views/pages/auth/reset-password.blade.php)
- **منطق التحديث:** [ResetUserPassword.php](app/Actions/Fortify/ResetUserPassword.php)
- **كيف تعمل؟** يدخل المستخدم بريده فتُرسل له Fortify رابطاً يحتوي على Token محفوظ في جدول `password_reset_tokens`، وعند فتح الرابط يدخل كلمة المرور الجديدة ليتم التحقق منها وحفظها مشفّرة.

---

### ثانياً: الصفحة الرئيسية (`/home`) والشريط العلوي المتغير حسب الصلاحية

- **ملف الواجهة:** [welcome.blade.php](resources/views/welcome.blade.php)
- **الهيدر المشترك:** [site-header.blade.php](resources/views/partials/site-header.blade.php)
- **القالب المشترك لباقي صفحات الموقع:** [site-page.blade.php](resources/views/layouts/site-page.blade.php)
- **ملف الـ `<head>` المشترك:** [head.blade.php](resources/views/partials/head.blade.php)
- **المسار:** `Route::view('/home', 'welcome')->name('home');` في [web.php](routes/web.php#L13).

#### محتويات الصفحة الرئيسية:
1. **قسم البطل (Hero Section):** العنوان الترحيبي + بطاقة تفاعلية مرئية (`journey-card`) توضح مراحل رحلة الطلب (اكتمال الملف ← اختيار الفرصة ← المراجعة ← القرار النهائي).
2. **شريط المزايا (Trust Strip):** 4 نقاط تلخص مزايا المنصة (التقديم الإلكتروني، المتابعة المباشرة، فرص متخصصة، تجربة متكاملة).
3. **قسم عن البرنامج (`#about`)** وقسم **رحلة المتدرب (`#journey`)** تُقرأ خطواته من ملف الترجمة `__('site.steps')`.
4. **قسم الفرص المختارة (`#opportunities`)** تُقرأ بطاقاته من `__('site.opportunities')`.
5. **قسم الدعوة للتسجيل (CTA - `#faq`)** والتذييل (`footer`) والمساعد الذكي (`partials.chatbot`).

#### كيف يتغير الشريط العلوي (`site-header.blade.php`) ديناميكياً؟
- **للزائر (غير مسجل):** روابط الأقسام الرئيسية + زر "تسجيل الدخول" + مبدّل اللغة.
- **للمتدرب (`role !== 'admin'`):** روابط الأقسام + رابط **"المراكز الصحية"** + رابط **"التقديم على التدريب"** + قائمة المستخدم المنسدلة (الملف الشخصي + تسجيل الخروج).
- **للمدير (`role === 'admin'`):** رابط **"المراكز الصحية"** + رابط **"طلبات التدريب"** + قائمة المستخدم (تسجيل الخروج فقط).
- كما يدعم الهيدر **قائمة جوال متجاوبة** باستخدام عنصر HTML5 الأصلي `<details class="mobile-menu">` دون الحاجة لجافاسكربت إضافي!

---

### ثالثاً: صفحة دليل المراكز الصحية (`/health-centers`)

- **المسار:** `GET /health-centers` (`health-centers.index`) — محمية بـ `auth`, `verified`.
- **المتحكم:** [HealthCenterController.php](app/Http/Controllers/HealthCenterController.php) (Single Action Invokable Controller بدالة `__invoke`).
- **مصدر البيانات:** [health-centers.php](config/health-centers.php) — يضم **46 مركزاً صحياً** موزعة على **5 نطاقات** (الأول: 8، الثاني: 8، الثالث: 9، الرابع: 13، الخامس: 8) تابعة للتجمع الصحي الثاني بالرياض.
- **ملف الواجهة:** [index.blade.php](resources/views/health-centers/index.blade.php)
- **ملفات الترجمة:** [ar/health-centers.php](lang/ar/health-centers.php) و[en/health-centers.php](lang/en/health-centers.php).
- **آلية العمل:**
  1. يستقبل المتحكم 3 فلاتر اختيارية عبر `GET`: `search` (نص البحث)، `scope` (النطاق)، `governorate` (المحافظة) ويتحقق من طولها (`max:100`).
  2. يبني مجموعة Laravel Collection مسطّحة (`flatMap`) من ملف الإعدادات `config('health-centers')`.
  3. يطبق التصفية باستخدام `mb_stripos()` للبحث غير الحساس لحالة الأحرف والداعم للغة العربية، ثم يمرر النتائج وعددها (`$centers->count()` من أصل `$total`) إلى الجدول في الواجهة.
  4. زر "إعادة تعيين" يعيد فتح الرابط بدون معلمات استعلام.

---

### رابعاً: صفحة التقديم على التدريب التعاوني (`/training/application`)

- **المسارات:**
  - `GET /training/application` (`training.application`) → `TrainingApplicationController@index`
  - `POST /training/application` (`training.application.store`) → `TrainingApplicationController@store`
- **المتحكم:** [TrainingApplicationController.php](app/Http/Controllers/TrainingApplicationController.php)
- **ملف الواجهة:** [apply.blade.php](resources/views/training/apply.blade.php)
- **المكونات القابلة لإعادة الاستخدام (Blade Components):**
  - [field.blade.php](resources/views/components/training/field.blade.php): لحقول الإدخال النصية والبريد والتاريخ (تملأ البريد تلقائياً من `auth()->user()->email` وتضبط `min` للتاريخ و`dir="ltr"` لأرقام الهوية والجوال).
  - [select.blade.php](resources/views/components/training/select.blade.php): للقوائم المنسدلة مع الاحتفاظ بالقيمة القديمة `old($field)` عند وجود خطأ تحقق.
- **مصدر القوائم المنسدلة:** [training.php](config/training.php) (يضم 42 جامعة/جهة سعودية، 6 درجات علمية، 43 تخصصاً — جميعها مترجمة بالعربية والإنجليزية).
- **تحسين تجربة التاريخ في المتصفح:** دالة `initializeTrainingDates()` في [app.js](resources/js/app.js#L85-L106) تستدعي `input.showPicker()` عند النقر أو الضغط على لوحة المفاتيح.

#### آلية العمل ومنطق الأعمال (Business Logic):
1. **التحقق من الصلاحية:** `abort_unless($request->user()->role === 'trainee', 403);` — يمنع المدير من فتح صفحة التقديم.
2. **منع التقديم المكرر:** في `store()` يفحص `if ($request->user()->trainingApplications()->exists())`؛ وفي `index()` إذا كان للمتدرب طلب سابق يعرض **بطاقة حالة الطلب** بدلاً من النموذج.
3. **التحقق الصارم (Server-side Validation):**
   - يتحقق من 22 حقلاً، منها أن الجامعة والدرجة والتخصص موجودة فعلاً ضمن مفاتيح `config('training.*')` باستخدام `Rule::in(...)`.
   - يتحقق من منطقية التواريخ: `training_start_date` يجب أن يكون `after_or_equal:today`، و`training_end_date` يجب أن يكون `after:training_start_date`.
4. **توليد الرقم المرجعي والحالة الابتدائية:**
   - يولّد النظام الرقم المرجعي تلقائياً: `'CT-' . now()->format('Y') . '-' . Str::upper(Str::random(8))` (مثال: `CT-2026-A9K4M2P1`).
   - يضبط الحالة الابتدائية `status = 'under_review'` (قيد المراجعة) دائماً من الخادم.
5. **شاشة متابعة الطلب:** بعد الحفظ، يعرض شريطاً علوياً يوضح الرقم المرجعي وشارة ملونة للحالة (أصفر `under_review`، أخضر `accepted`، أحمر `rejected`)، وملخص الطلب، وملاحظة قرار الإدارة (`decision_note`) إن وُجدت.

---

### خامساً: صفحة الملف الشخصي (`/personal-profile`)

- **المسارات:**
  - `GET /personal-profile` (`training.profile`) → `ProfileController@edit`
  - `PUT /personal-profile` (`training.profile.update`) → `ProfileController@update`
- **المتحكم:** [ProfileController.php](app/Http/Controllers/ProfileController.php)
- **ملف الواجهة:** [show.blade.php](resources/views/profile/show.blade.php)
- **آلية العمل:**
  1. يسمح بتحديث: اسم المستخدم (`name`)، البريد الإلكتروني (`email` مع قاعدة `unique:users,email,{id}` لاستثناء بريد المستخدم نفسه)، الاسم بالعربية (`arabic_name`)، رقم الجوال (`mobile`)، والصورة الشخصية (`profile_photo`).
  2. **معالجة الصورة الشخصية بأمان:**
     - يتحقق أنها صورة فعلية وحجمها لا يتجاوز 2 ميجابايت (`['nullable', 'image', 'max:2048']`).
     - إذا كانت للمستخدم صورة قديمة، يحذفها أولاً من القرص `Storage::disk('public')->delete($user->profile_photo_path)` لتجنب تراكم الملفات غير المستخدمة (Orphaned Files).
     - يحفظ الصورة الجديدة داخل `storage/app/public/profile-photos` ويخزن المسار النسبي في قاعدة البيانات.
     - في الواجهة: تُعرض الصورة عبر `Storage::disk('public')->url(...)`، وإذا لم توجد صورة تُعرض الأحرف الأولى `$user->initials()`.
     - النموذج يستخدم `enctype="multipart/form-data"` و`@method('PUT')` (Method Spoofing في Laravel).

---

### سادساً: لوحة مراجعة طلبات التدريب للمدير (`/admin/training-applications`)

- **المتحكم:** [TrainingApplicationReviewController.php](app/Http/Controllers/Admin/TrainingApplicationReviewController.php)
- **حماية جميع الدوال:** دالة خاصة `ensureAdmin()` تتحقق من `abort_unless($request->user()->role === 'admin', 403);`.

#### 1) صفحة قائمة الطلبات (`/admin/training-applications`)
- **ملف الواجهة:** [index.blade.php](resources/views/admin/training-applications/index.blade.php)
- **كيف تعمل؟**
  - تجلب الطلبات مع مستخدميها باستخدام **Eager Loading** (`TrainingApplication::with('user')->latest()->paginate(20)`) لتفادي مشكلة **N+1 Query Problem**.
  - تعرض بطاقة إجمالي الطلبات (`$applications->total()`) وجدولاً يضم: الرقم المرجعي (رابط للتفاصيل)، اسم المتدرب وبريده، الجامعة (مترجمة حسب اللغة الحالية)، فترة التدريب، شارة الحالة، وتاريخ التقديم، مع ترقيم الصفحات (Pagination).

#### 2) صفحة تفاصيل الطلب واتخاذ القرار (`/admin/training-applications/{trainingApplication}`)
- **ملف الواجهة:** [show.blade.php](resources/views/admin/training-applications/show.blade.php)
- **ملف البريد الإلكتروني (Mailable):** [TrainingApplicationDecision.php](app/Mail/TrainingApplicationDecision.php)
- **قالب رسالة البريد:** [training-decision.blade.php](resources/views/mail/training-decision.blade.php)
- **كيف تعمل؟**
  - تستخدم **Route Model Binding** (`TrainingApplication $trainingApplication`) لجلب السجل تلقائياً وإرجاع 404 إذا لم يوجد.
  - تعرض جميع الحقول الـ 21 للطلب بشكل منسق ومترجم.
  - **نموذج اتخاذ القرار:** لا يظهر إلا إذا كانت الحالة `'under_review'`.
  - عند الضغط على "قبول الطلب" (`accepted`) أو "رفض الطلب" (`rejected`) مع ملاحظة اختيارية (`decision_note`):
    1. يتحقق الخادم من `abort_unless($trainingApplication->status === 'under_review', 409);` (رمز **409 Conflict** لمنع تغيير قرار تم اتخاذه مسبقاً أو إرسال النموذج مرتين).
    2. يحدث السجل بقيم: `status`، `decision_note`، `reviewed_by` (معرّف المدير للتدقيق والمساءلة Audit Trail)، و`reviewed_at`.
    3. يرسل بريداً إلكترونياً فورياً للمتدرب عبر `Mail::to($trainingApplication->email)->send(new TrainingApplicationDecision($trainingApplication))`.

---

### سابعاً: المساعد الذكي العائم (Training Chatbot)

يظهر كزر عائم أسفل الشاشة في جميع صفحات الموقع (`welcome.blade.php` و`site-page.blade.php` و`auth/simple.blade.php`).

- **المسار:** `POST /chatbot/ask` (`chatbot.ask`) مع حماية `middleware('throttle:12,1')` (بحد أقصى 12 سؤالاً في الدقيقة لكل مستخدم لمنع الإغراق).
- **ملف الواجهة:** [chatbot.blade.php](resources/views/partials/chatbot.blade.php)
- **ملف الجافاسكربت:** `initializeTrainingChat()` في [app.js](resources/js/app.js#L1-L83)
- **المتحكم:** [ChatbotController.php](app/Http/Controllers/ChatbotController.php)
- **محرك البحث والإجابة:** [ChatbotAnswerer.php](app/Actions/ChatbotAnswerer.php)
- **البيانات:** جدول `chatbot_knowledge` والموديل [ChatbotKnowledge.php](app/Models/ChatbotKnowledge.php) والبذر [ChatbotKnowledgeSeeder.php](database/seeders/ChatbotKnowledgeSeeder.php).

#### كيف يعمل المساعد الذكي خطوة بخطوة؟
```mermaid
sequenceDiagram
    participant U as المتدرب (المتصفح)
    participant JS as app.js (Fetch API)
    participant C as ChatbotController
    participant A as ChatbotAnswerer
    participant DB as chatbot_knowledge
    U->>JS: يكتب سؤالاً أو يضغط اقتراحاً
    JS->>C: POST /chatbot/ask (JSON + X-CSRF-TOKEN)
    C->>C: Validate (min:3, max:500) + Throttle (12/min)
    C->>A: answer(question)
    A->>A: تطبيع النص العربي (normalize)
    A->>DB: جلب السجلات المفعلة (is_active = true)
    A->>A: مطابقة الكلمات المفتاحية (triggers) وحساب أعلى درجة تطابق
    A-->>C: أعلى إجابتين + بيانات المصدر
    C-->>JS: JSON { answers, fallback }
    JS-->>U: عرض الفقاعة + التوثيق (أو رسالة الاحتياط fallback)
```

- **ذكاء تطبيع اللغة العربية في `ChatbotAnswerer::normalize()`:**
  - يحوّل الأحرف الصغيرة والكبيرة (`mb_strtolower`).
  - يوحّد الألفات (`أ / إ / آ` ← `ا`)، والألف المقصورة (`ى` ← `ي`)، والتاء المربوطة (`ة` ← `ه`)، ويحذف التطويل (`ـ`).
  - يحذف التشكيل العربي بالكامل (`[\x{064B}-\x{065F}\x{0670}]`) وعلامات الترقيم.
  - يطابق الكلمات المفتاحية بحدود المسافات (`str_contains(" {$normalized} ", " {$needle} ")`)، ويعطي أولوية للعبارة الأطول (`mb_strlen($needle)`) لأنها أكثر تحديداً، ويعيد أفضل إجابتين كحد أقصى.
  - في الواجهة (`app.js`) يُستخدم `textContent` بدلاً من `innerHTML` لمنع ثغرة **XSS**.

---

### ثامناً: نظام تعدد اللغات (العربية RTL / الإنجليزية LTR)

- **المسار:** `POST /language/{locale}` (`language.switch`) محصور بـ `whereIn('locale', ['ar', 'en'])`.
- **المكون:** [language-switcher.blade.php](resources/views/components/language-switcher.blade.php)
- **المتحكم:** [LanguageController.php](app/Http/Controllers/LanguageController.php)
- **الوسيط (Middleware):** [SetLocale.php](app/Http/Middleware/SetLocale.php) — مسجّل عالمياً في [app.php](bootstrap/app.php#L18) وكذلك في [AppServiceProvider.php](app/Providers/AppServiceProvider.php#L29) (`Livewire::addPersistentMiddleware`) حتى يحافظ Livewire على اللغة في التفاعلات الديناميكية.
- **ملفات الترجمة:** مجلد [lang/ar](lang/ar) و[lang/en](lang/en) بالإضافة إلى [ar.json](lang/ar.json) و[en.json](lang/en.json).
- **أمان التوجيه في `LanguageController`:**
  - يحفظ اللغة المختارة في الجلسة (`session()->put('locale', $locale)`).
  - يفحص حقل `return_to` ليتأكد أنه مسار محلي يبدأ بـ `/` وليس `//` ولا يحتوي على `\` أو محارف تحكم، وذلك **لمنع ثغرة Open Redirect**.
  - يحذف أي `#anchor` من الرابط ويستخدم إعادة توجيه `303 See Other` ليعود المستخدم لنفس الصفحة باللغة الجديدة فوراً مع تبديل `dir="rtl"` و`dir="ltr"`.

---

## 5. بنك أسئلة المناقشة والإجابات النموذجية (Defense Q&A)

### أولاً: أسئلة التقنيات والمعمارية
1. **س: ما التقنيات المستخدمة في بناء المشروع وما قاعدة البيانات المعتمدة؟**
   - **ج:**
     - **الخادم الخلفي (Backend):** لغة **PHP 8.3+** مع إطار العمل **Laravel 13** وحزمة **Laravel Fortify** لإدارة المصادقة.
     - **الواجهات الأمامية (Frontend):** قوالب **Blade** ومكونات **Livewire 4 / Flux UI**، مع **Tailwind CSS v4** وخط **IBM Plex Sans Arabic**، وأداة **Vite 8** لتجميع ملفات CSS وJavaScript.
     - **قاعدة البيانات:** نستخدم **MySQL** فقط (قاعدة بيانات باسم `cooperativeTraining` بترميز `utf8mb4_unicode_ci` لدعم اللغة العربية بشكل كامل)، ويتم التعامل معها عبر **Eloquent ORM**.
2. **س: لماذا استخدمتم Laravel 13 مع Fortify وBlade/Livewire بدلاً من بناء نظام المصادقة يدوياً؟**
   - **ج:** لأن المصادقة من أكثر الأجزاء حساسية أمنياً؛ وFortify توفر مصادقة مجربة ومختبرة مع حماية جاهزة من هجمات التخمين (Rate Limiting)، وتشفير الجلسات، واستعادة كلمة المرور، مع إمكانية تخصيص السلوك بالكامل عبر `CreateNewUser` و`LoginResponse` و`RegisterResponse`.

### ثانياً: أسئلة الصلاحيات والأمان (Security & Authorization)
3. **س: كيف تمنعون المتدرب من الدخول إلى لوحة المدير، أو منع المدير من التقديم كمتدرب؟**
   - **ج:** الحماية تتم في **طبقتين**:
     1. في **الواجهة (`site-header.blade.php`)**: إخفاء الروابط غير المخصصة للدور.
     2. في **الخادم (Controllers)** وهو الأهم: `TrainingApplicationReviewController` يستدعي `abort_unless($request->user()->role === 'admin', 403)` في كل دالة، و`TrainingApplicationController` يستدعي `abort_unless($request->user()->role === 'trainee', 403)`. فحتى لو كتب المستخدم الرابط يدوياً في المتصفح سيحصل على خطأ **403 Forbidden**.
4. **س: هل يمكن لشخص أن يسجل حساباً جديداً ويرسل `role=admin` في الطلب (Mass Assignment Attack)؟**
   - **ج:** لا؛ لأن `CreateNewUser.php` يتجاهل أي قيمة `role` قادمة من المستخدم ويفرض `'role' => 'trainee'` بشكل ثابت داخل الكود.

### ثالثاً: أسئلة قاعدة البيانات ومنطق الأعمال
5. **س: لماذا وضعتم بيانات الجامعات والتخصصات والمراكز الصحية في ملفات `config/` بدلاً من جداول في قاعدة البيانات؟**
   - **ج:** لأنها بيانات مرجعية شبه ثابتة (Static Catalogs) لا تتغير يومياً ولا توجد لها شاشة CRUD إدارية حالياً؛ قراءتها من `config/` مع `config:cache` تكون فورية (بدون استعلامات DB إضافية) وتدعم الترجمة الثنائية بسهولة. وفي المستقبل يمكن نقلها إلى جداول DB دون تغيير الواجهات لأنها تُقرأ بمفاتيح موحدة.
6. **س: ما الفرق بين `cascadeOnDelete()` في `user_id` و`nullOnDelete()` في `reviewed_by` في جدول `training_applications`؟**
   - **ج:** `user_id` هو صاحب الطلب، فحذف حساب المتدرب يحذف طلبه (`cascadeOnDelete`). أما `reviewed_by` فهو الموظف/المدير الذي راجع الطلب؛ فإذا غادر الموظف وحُذف حسابه لا يجوز أن يُحذف سجل تدريب الطالب، بل تتحول قيمة `reviewed_by` إلى `NULL` فقط (`nullOnDelete`).
7. **س: كيف تمنعون المتدرب من تقديم أكثر من طلب تدريب؟**
   - **ج:** في `TrainingApplicationController@index` إذا وجد طلب للمتدرب نعرض شاشة المتابعة بدل النموذج، وفي `store` نتحقق مجدداً في الخادم عبر `if ($request->user()->trainingApplications()->exists())` ونعيده لصفحة المتابعة حتى لا يرسل طلباً ثانياً عبر Postman أو أدوات المطور.
8. **س: لماذا استخدمتم `TrainingApplication::with('user')` في لوحة المدير؟**
   - **ج:** لتطبيق **Eager Loading** ومنع مشكلة **N+1 Query**؛ فبدلاً من تنفيذ استعلام للطلبات ثم 20 استعلاماً إضافياً لجلب بيانات كل مستخدم، ينفذ Laravel استعلامين فقط لجميع الصفوف العشرين.
9. **س: كيف يتم حفظ الصور الشخصية وأين تُخزن فعلياً؟**
   - **ج:** في `ProfileController@update` تُحفظ الصورة في القرص `public` داخل `storage/app/public/profile-photos` ويُحفظ المسار فقط في قاعدة البيانات (وليس الملف الثنائي BLOB لتجنب تضخم قاعدة البيانات)، وتُحذف الصورة القديمة تلقائياً عند رفع صورة جديدة. وتُعرض للمتصفح عبر الرابط الرمزي `php artisan storage:link`.

### رابعاً: أسئلة المساعد الذكي (Chatbot) وتعدد اللغات
10. **س: هل يستخدم المساعد الذكي API خارجي مثل ChatGPT/Gemini؟ ولماذا؟**
    - **ج:** لا؛ صممناه ليكون **قاعدة معرفة محلية موثّقة (Verified Knowledge Base)** داخل قاعدة البيانات (`chatbot_knowledge`) مع محرك تطبيع ومطابقة نصوص عربية في `ChatbotAnswerer.php`. الميزة هنا هي **الدقة 100% وانعدام الهلوسة (Zero Hallucinations)**، والعمل بدون تكلفة API أو اعتماد على الإنترنت، مع إظهار **رقم الرسالة وتاريخ المصدر** لكل إجابة، وإرجاع رسالة احتياطية واضحة (`fallback`) لأي سؤال غير موثق.
11. **س: كيف يعالج المساعد الذكي اختلاف كتابة الكلمات العربية (مثل "أين" و"اين" أو "فترة" و"فتره")؟**
    - **ج:** عبر دالة `normalize()` التي توحد الألفات (`أ/إ/آ` ← `ا`)، والياء (`ى` ← `ي`)، والتاء المربوطة (`ة` ← `ه`)، وتحذف التشكيل وعلامات الترقيم لكل من سؤال المستخدم والكلمات المفتاحية (`triggers`) قبل المقارنة، ثم تختار أعلى تطابق حسب طول العبارة المطابقة.

---

## 6. نصيحة سريعة لترتيب العرض أمام لجنة المناقشة (Live Demo Flow)
1. **البداية من `/`** ← يظهر التحويل التلقائي إلى `/login`، اشرحوا الأمان وتبديل اللغة (عربي/إنجليزي).
2. **إنشاء حساب متدرب جديد (`/register`)** ← أظهروا حقل سؤال الأمان والتحويل لصفحة الدخول، ثم تسجيل الدخول.
3. **استعراض الصفحة الرئيسية (`/home`)** ← جولة سريعة على الأقسام وتجربة **المساعد الذكي** بسؤال موثق (مثل: "ما مواضيع التدريب؟") وسؤال غير موجود لإظهار الـ Fallback.
4. **دليل المراكز الصحية (`/health-centers`)** ← تجربة البحث بالاسم والتصفية حسب النطاق.
5. **تحديث الملف الشخصي (`/personal-profile`)** ← رفع صورة شخصية وتعديل البيانات.
6. **تقديم طلب تدريب (`/training/application`)** ← تعبئة النموذج وإظهار ظهور الرقم المرجعي `CT-YYYY-...` وتحول الصفحة إلى بطاقة المتابعة (منع التكرار).
7. **تسجيل الخروج والدخول كمدير (`admin@training.local`)** ← التوجيه التلقائي لـ `/admin/training-applications`، فتح الطلب، كتابة ملاحظة والضغط على **قبول**، ثم العودة لحساب المتدرب لإظهار تحديث الحالة والملاحظة فوراً.

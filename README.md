<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منظومة حصر التواجد بمقر العمل - نظام الصلاحيات</title>
    <!-- تحميل Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- تحميل خط Cairo العربي -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Cairo', 'system-ui', '-apple-system', 'sans-serif'],
                    }
                }
            }
        };
    </script>
    <style>
        html, body {
            overflow-x: hidden;
            overflow-y: visible;
            min-height: 100%;
            font-family: 'Cairo', system-ui, -apple-system, sans-serif;
        }

        /* إخفاء شريط التمرير الأفقي في الشريط العلوي المدمج */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* حركة اهتزاز عند فشل تسجيل الدخول */
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20%, 60% { transform: translateX(-8px); }
            40%, 80% { transform: translateX(8px); }
        }
        .animate-shake {
            animation: shake 0.4s ease-in-out;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 antialiased selection:bg-red-600 selection:text-white">

    <!-- ===================================================================== -->
    <!-- 1. شاشة تسجيل الدخول الإلزامية (Login Screen)                        -->
    <!-- ===================================================================== -->
    <div id="loginScreen" class="min-h-screen bg-[#0a0f18] flex items-center justify-center p-4 relative overflow-hidden">
        <!-- شبكة خلفية زخرفية -->
        <div class="absolute inset-0 opacity-10 pointer-events-none" style="background-image: radial-gradient(#38bdf8 1px, transparent 1px); background-size: 24px 24px;"></div>

        <div id="loginCard" class="relative z-10 w-full max-w-md bg-slate-900/95 border border-slate-700/80 rounded-2xl shadow-2xl overflow-hidden">
            <!-- شريط علوي متدرج -->
            <div class="h-1.5 w-full bg-gradient-to-l from-red-600 via-amber-500 to-sky-500"></div>

            <div class="p-6 sm:p-8">
                <!-- الشعار والعنوان -->
                <div class="text-center mb-6">
                    <div class="w-16 h-16 mx-auto mb-3 rounded-2xl bg-gradient-to-br from-red-600 to-red-800 border border-red-400/30 flex items-center justify-center shadow-lg shadow-red-600/20 text-white">
                        <svg class="w-9 h-9" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
                            <path d="m9 12 2 2 4-4"/>
                        </svg>
                    </div>
                    <h1 class="text-xl sm:text-2xl font-black text-white tracking-tight">منظومة حصر التواجد بالمقر</h1>
                    <p class="text-xs sm:text-sm font-bold text-slate-400 mt-1">تسجيل الدخول — بوابة الصلاحيات والتحكم</p>
                </div>

                <!-- صندوق رسالة الخطأ -->
                <div id="loginErrorBox" class="hidden mb-4 bg-red-950/90 border border-red-500/70 text-red-200 px-3.5 py-2.5 rounded-xl text-xs font-extrabold flex items-center gap-2">
                    <svg class="w-4 h-4 text-red-400 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                        <circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/>
                    </svg>
                    <span id="loginErrorText">اسم المستخدم أو كلمة المرور غير صحيحة</span>
                </div>

                <!-- نموذج تسجيل الدخول -->
                <form onsubmit="handleLoginSubmit(event)" class="space-y-4">
                    <div>
                        <label for="loginUsername" class="block text-xs font-extrabold text-slate-300 mb-1.5">اسم المستخدم (Username)</label>
                        <div class="relative">
                            <input type="text" id="loginUsername" dir="ltr" autocomplete="username" required placeholder="officer أو admin"
                                class="w-full bg-slate-950/90 border border-slate-700 focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20 text-white rounded-xl pl-10 pr-3.5 py-3 text-sm font-bold outline-none transition">
                            <span class="absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-500">
                                <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M19 21v-2a4 4 0 0 0-4-4H9a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/>
                                </svg>
                            </span>
                        </div>
                    </div>

                    <div>
                        <label for="loginPassword" class="block text-xs font-extrabold text-slate-300 mb-1.5">كلمة المرور (Password)</label>
                        <div class="relative">
                            <input type="password" id="loginPassword" dir="ltr" autocomplete="current-password" required placeholder="••••••••"
                                class="w-full bg-slate-950/90 border border-slate-700 focus:border-sky-500 focus:ring-2 focus:ring-sky-500/20 text-white rounded-xl pl-11 pr-3.5 py-3 text-sm font-bold outline-none transition">
                            <button type="button" onclick="togglePasswordVisibility('loginPassword')" class="absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-white p-1" title="إظهار / إخفاء كلمة المرور">
                                <svg id="loginEyeIcon" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                                    <path d="M2 12s3-7 10-7 10 7 10 7-3 7-10 7-10-7-10-7Z"/><circle cx="12" cy="12" r="3"/>
                                </svg>
                            </button>
                        </div>
                    </div>

                    <!-- خيار تذكر الجلسة -->
                    <div class="flex items-center justify-between pt-1">
                        <label class="inline-flex items-center gap-2 cursor-pointer select-none">
                            <input type="checkbox" id="rememberMeCheckbox" checked class="w-4 h-4 rounded border-slate-600 bg-slate-800 text-red-600 focus:ring-red-500">
                            <span class="text-xs font-bold text-slate-300">تذكر تسجيل الدخول على هذا الجهاز</span>
                        </label>
                    </div>

                    <button type="submit" class="w-full bg-gradient-to-l from-red-600 to-red-700 hover:from-red-500 hover:to-red-600 active:scale-[0.99] text-white font-black text-sm py-3 rounded-xl shadow-lg shadow-red-600/25 transition flex items-center justify-center gap-2 cursor-pointer mt-2">
                        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                            <path d="M15 3h4a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2h-4"/><polyline points="10 17 15 12 10 7"/><line x1="15" y1="12" x2="3" y2="12"/>
                        </svg>
                        <span>دخول المنظومة</span>
                    </button>
                </form>

                <!-- تنويه صلاحيات النظام والمزامنة -->
                <div class="mt-6 pt-4 border-t border-slate-800 text-center space-y-1">
                    <p class="text-[11px] font-semibold text-slate-500">
                        نظام محمي بصلاحيات التشغيل اليومي (<span class="text-slate-400 font-bold">Officer</span>) والإدارة الكاملة (<span class="text-amber-400/90 font-bold">Admin</span>)
                    </p>
                    <p class="text-[10px] font-bold text-sky-400/80">
                        مزامنة مباشرة مع قاعدة البيانات السحابية + حفظ محلي فوري
                    </p>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- 2. واجهة المنظومة الرئيسية                                            -->
    <!-- ===================================================================== -->
    <div id="mainAppContainer" class="hidden">

        <!-- لوحة الملخص العلوية المدمجة القابلة للطي والتوسيع -->
        <header id="mainHeader" class="relative z-20 bg-slate-900 text-white shadow-md border-b border-slate-700 w-full">

            <!-- الشريط العلوي المدمج عند الطي -->
            <div id="headerCompactBar" class="hidden max-w-7xl mx-auto px-3 sm:px-6 h-11 flex items-center justify-between gap-2">
                <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar text-[11px] sm:text-xs font-extrabold whitespace-nowrap">
                    <span class="bg-red-600 text-white px-2 py-0.5 rounded-md flex items-center gap-1">
                        <span>المقر:</span>
                        <span id="compactGrandPresent" class="font-black">0</span>/<span id="compactGrandTotal">75</span>
                    </span>
                    <span class="bg-slate-800 border border-purple-500/40 text-purple-200 px-2 py-0.5 rounded-md">
                        التشكيلات: <strong id="compactFormations" class="text-white">0/2</strong>
                    </span>
                    <span class="bg-slate-800 border border-sky-500/40 text-sky-200 px-2 py-0.5 rounded-md">
                        القادة: <strong id="compactLeaders" class="text-white">0/8</strong>
                    </span>
                    <span class="bg-slate-800 border border-amber-500/40 text-amber-200 px-2 py-0.5 rounded-md">
                        ضباط: <strong id="compactOfficers" class="text-white">0/41</strong>
                    </span>
                    <span class="bg-slate-800 border border-teal-500/40 text-teal-200 px-2 py-0.5 rounded-md">
                        معاونون: <strong id="compactAssistants" class="text-white">0/24</strong>
                    </span>
                </div>

                <div class="flex items-center gap-1.5 shrink-0">
                    <button type="button" onclick="triggerManualSync()" class="px-2 py-1 rounded-md bg-slate-800 hover:bg-slate-700 border border-slate-600 text-sky-300 text-[11px] font-bold flex items-center gap-1 transition cursor-pointer" title="مزامنة فورية الآن">
                        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16"/><path d="M16 16h5v5"/></svg>
                    </button>
                    <button type="button" onclick="copyWhatsAppReport()" class="px-2 py-1 rounded-md bg-emerald-600 hover:bg-emerald-500 text-white text-[11px] font-bold flex items-center gap-1 transition cursor-pointer" title="نسخ تقرير التمام">
                        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg>
                        <span class="hidden sm:inline">نسخ</span>
                    </button>
                    <button type="button" onclick="toggleHeaderCollapse()" class="px-2.5 py-1 rounded-md bg-slate-800 hover:bg-slate-700 border border-slate-600 text-sky-300 text-[11px] font-bold flex items-center gap-1 transition cursor-pointer">
                        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"/></svg>
                        <span>توسيع الملخص</span>
                    </button>
                    <button type="button" onclick="logoutUser()" class="px-2 py-1 rounded-md bg-red-950/80 hover:bg-red-800 border border-red-700/60 text-red-200 text-[11px] font-bold flex items-center gap-1 transition cursor-pointer" title="تسجيل الخروج">
                        <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
                    </button>
                </div>
            </div>

            <!-- الوضع الموسع للوحة الملخص -->
            <div id="headerExpandedContent" class="max-w-7xl mx-auto px-3 sm:px-6 py-2">
                <!-- الصف الأول: العنوان + الإجمالي + شارة الحساب + حالة المزامنة + أزرار التحكم -->
                <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                    <div class="flex flex-wrap items-center gap-2 min-w-0">
                        <div class="bg-red-600 p-1.5 rounded-lg shrink-0">
                            <svg class="w-4 h-4 text-white" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                                <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="m9 12 2 2 4-4"/>
                            </svg>
                        </div>
                        <h1 class="text-sm sm:text-base font-extrabold text-white truncate">حصر التواجد بالمقر</h1>

                        <!-- عداد الإجمالي العام ونسبة التواجد -->
                        <span class="bg-red-600 text-white text-[11px] font-extrabold px-2.5 py-0.5 rounded-full shrink-0">
                            الإجمالي: <span id="statGrandPresent">0</span> / <span id="statGrandTotal">75</span>
                            (<span id="statGrandPercent">0%</span>)
                        </span>

                        <!-- شارة نوع الحساب الحالي -->
                        <span id="roleBadgeDisplay" class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border shrink-0"></span>

                        <!-- مؤشر حالة المزامنة مع Firebase Realtime Database -->
                        <button type="button" onclick="triggerManualSync()" id="syncStatusBadge" title="انقر لإجراء مزامنة فورية مع قاعدة البيانات"
                            class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border bg-sky-500/15 border-sky-400/40 text-sky-200 hover:bg-sky-500/25 transition inline-flex items-center gap-1.5 shrink-0 cursor-pointer">
                            <span id="syncStatusDot" class="w-2 h-2 rounded-full bg-sky-400"></span>
                            <span id="syncStatusText">جاري المزامنة...</span>
                        </button>

                        <span id="currentDateDisplay" class="hidden xl:inline text-[11px] text-slate-400"></span>
                    </div>

                    <!-- أزرار التحكم -->
                    <div class="flex flex-wrap items-center gap-1.5 shrink-0">
                        <button type="button" onclick="triggerManualSync()" class="flex items-center gap-1 bg-slate-800 hover:bg-slate-700 border border-sky-500/40 text-sky-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer" title="مزامنة فورية مع قاعدة البيانات">
                            <svg id="manualSyncIcon" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M21 12a9 9 0 0 0-9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/><path d="M3 12a9 9 0 0 0 9 9 9.75 9.75 0 0 0 6.74-2.74L21 16"/><path d="M16 16h5v5"/></svg>
                            <span class="hidden sm:inline">مزامنة</span>
                        </button>

                        <button type="button" onclick="copyWhatsAppReport()" class="flex items-center gap-1 bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer">
                            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/></svg>
                            <span>نسخ التمام</span>
                        </button>

                        <!-- إدارة الفرق (للـ Admin فقط) -->
                        <button type="button" onclick="toggleEditMode()" id="editModeBtn" class="hidden items-center gap-1 bg-slate-800 hover:bg-slate-700 border border-amber-500/40 text-amber-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer">
                            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 20h9"/><path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>
                            <span>إدارة الفرق</span>
                        </button>

                        <!-- الحسابات وكلمات المرور (للـ Admin فقط) -->
                        <button type="button" onclick="openAuthSettingsModal()" id="authSettingsBtn" class="hidden items-center gap-1 bg-slate-800 hover:bg-slate-700 border border-purple-500/40 text-purple-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer">
                            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="18" height="11" x="3" y="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                            <span>الحسابات</span>
                        </button>

                        <!-- تصفير الحضور -->
                        <button type="button" onclick="openConfirmModal('resetAttendance')" class="flex items-center gap-1 bg-slate-800 hover:bg-red-950 hover:text-red-300 border border-slate-700 text-slate-300 px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer">
                            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"/><path d="M3 3v5h5"/></svg>
                            <span>تصفير</span>
                        </button>

                        <!-- طي الملخص -->
                        <button type="button" onclick="toggleHeaderCollapse()" class="flex items-center gap-1 bg-slate-800 hover:bg-slate-700 border border-sky-500/40 text-sky-300 px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer" title="طي الملخص">
                            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="18 15 12 9 6 15"/></svg>
                            <span class="hidden sm:inline">طي الملخص</span>
                        </button>

                        <!-- تسجيل الخروج -->
                        <button type="button" onclick="logoutUser()" class="flex items-center gap-1 bg-red-950/90 hover:bg-red-800 border border-red-700/70 text-red-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer" title="تسجيل الخروج">
                            <svg class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/><polyline points="16 17 21 12 16 7"/><line x1="21" y1="12" x2="9" y2="12"/></svg>
                            <span class="hidden sm:inline">خروج</span>
                        </button>
                    </div>
                </div>

                <!-- الصف الثاني: بطاقات الإحصائيات الأربع -->
                <div class="grid grid-cols-2 lg:grid-cols-4 gap-1.5">
                    <!-- 1. قادة التشكيلات -->
                    <div class="bg-slate-800/95 border border-purple-500/40 rounded-lg px-2.5 py-1.5 flex flex-col justify-between">
                        <div class="flex items-center justify-between gap-1">
                            <span class="text-[11px] font-bold text-purple-300 truncate">قادة التشكيلات</span>
                            <span class="text-sm font-black text-white shrink-0">
                                <span id="statFormationsPresent">0</span><span class="text-[11px] text-slate-400 font-bold">/<span id="statFormationsTotal">2</span></span>
                            </span>
                        </div>
                        <div id="statFormationsNames" class="text-[10px] font-bold text-slate-400 truncate mt-0.5">
                            لا يوجد متواجدون
                        </div>
                    </div>

                    <!-- 2. قادة الفرق -->
                    <div class="bg-slate-800/95 border border-sky-500/40 rounded-lg px-2.5 py-1.5 flex flex-col justify-between">
                        <div class="flex items-center justify-between gap-1">
                            <span class="text-[11px] font-bold text-sky-300 truncate">قادة الفرق</span>
                            <span class="text-sm font-black text-white shrink-0">
                                <span id="statTeamLeadersPresent">0</span><span class="text-[11px] text-slate-400 font-bold">/<span id="statTeamLeadersTotal">8</span></span>
                            </span>
                        </div>
                        <div id="statTeamLeadersList" class="text-[10px] font-bold text-slate-400 truncate mt-0.5" title="قادة الفرق المتواجدون">
                            لا يوجد متواجدون
                        </div>
                    </div>

                    <!-- 3. إجمالي الضباط -->
                    <div class="bg-slate-800/95 border border-amber-500/40 rounded-lg px-2.5 py-1.5 flex flex-col justify-between">
                        <div class="flex items-center justify-between gap-1">
                            <span class="text-[11px] font-bold text-amber-300 truncate">إجمالي الضباط</span>
                            <span class="text-sm font-black text-white shrink-0">
                                <span id="statOfficersPresent">0</span><span class="text-[11px] text-slate-400 font-bold">/<span id="statOfficersTotal">41</span></span>
                            </span>
                        </div>
                        <div class="text-[10px] font-semibold text-slate-400 truncate mt-0.5">
                            متواجدون بالمقر
                        </div>
                    </div>

                    <!-- 4. إجمالي المعاونين -->
                    <div class="bg-slate-800/95 border border-teal-500/40 rounded-lg px-2.5 py-1.5 flex flex-col justify-between">
                        <div class="flex items-center justify-between gap-1">
                            <span class="text-[11px] font-bold text-teal-300 truncate">إجمالي المعاونين</span>
                            <span class="text-sm font-black text-white shrink-0">
                                <span id="statAssistantsPresent">0</span><span class="text-[11px] text-slate-400 font-bold">/<span id="statAssistantsTotal">24</span></span>
                            </span>
                        </div>
                        <div class="text-[10px] font-semibold text-slate-400 truncate mt-0.5">
                            متواجدون بالمقر
                        </div>
                    </div>
                </div>
            </div>
        </header>

        <!-- شريط البحث والفلترة وبانر وضع التعديل -->
        <div class="max-w-7xl mx-auto w-full px-3 sm:px-6 pt-3">
            <!-- بانر وضع التعديل (للمدير فقط) -->
            <div id="editModeBanner" class="hidden mb-3 bg-amber-50 border-2 border-amber-400 rounded-xl p-3 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-2.5 shadow-sm">
                <div class="flex items-center gap-2">
                    <div class="bg-amber-500 text-white p-1.5 rounded-lg shrink-0">
                        <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M12 20h9"/><path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L7 19l-4 1 1-4Z"/></svg>
                    </div>
                    <div>
                        <h3 class="font-bold text-amber-950 text-xs sm:text-sm">وضع إدارة وتعديل البيانات نشط الآن (صلاحية مدير النظام)</h3>
                        <p class="text-[11px] text-amber-800">اضغط على أيقونة التعديل لتغيير الاسم أو الكود أو الصفة، أو أضف أفراداً جدد.</p>
                    </div>
                </div>
                <div class="flex items-center gap-2 w-full sm:w-auto">
                    <button type="button" onclick="openConfirmModal('factoryReset')" class="flex-1 sm:flex-none px-3 py-1.5 rounded-lg bg-white hover:bg-red-50 text-red-700 border border-red-300 text-xs font-bold transition cursor-pointer">
                        استعادة التوزيع المعتمد
                    </button>
                    <button type="button" onclick="toggleEditMode()" class="flex-1 sm:flex-none px-3.5 py-1.5 rounded-lg bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shadow transition cursor-pointer">
                        إنهاء التعديل
                    </button>
                </div>
            </div>

            <!-- شريط البحث والفلترة -->
            <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-2 bg-white p-2 rounded-xl border border-slate-200 shadow-sm">
                <div class="relative flex-1">
                    <svg class="w-4 h-4 text-slate-400 absolute right-3 top-1/2 -translate-y-1/2" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="11" cy="11" r="8"/><path d="m21 21-4.3-4.3"/></svg>
                    <input type="text" id="searchInput" oninput="handleSearch(this.value)" placeholder="بحث بالكود أو الاسم (مثال: 11، 25، ق-1)..." class="w-full bg-slate-50 border border-slate-200 focus:border-red-500 rounded-lg pr-9 pl-3 py-1.5 text-xs font-bold outline-none">
                </div>
                <div class="flex items-center gap-1.5 shrink-0">
                    <button type="button" onclick="setFilter('all')" id="filterAllBtn" class="flex-1 sm:flex-none px-3 py-1.5 rounded-lg text-xs font-extrabold bg-slate-900 text-white transition cursor-pointer">
                        الكل
                    </button>
                    <button type="button" onclick="setFilter('present')" id="filterPresentBtn" class="flex-1 sm:flex-none px-3 py-1.5 rounded-lg text-xs font-extrabold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer">
                        المتواجدون فقط
                    </button>
                    <button type="button" onclick="setFilter('absent')" id="filterAbsentBtn" class="flex-1 sm:flex-none px-3 py-1.5 rounded-lg text-xs font-extrabold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer">
                        غير المتواجدين
                    </button>
                </div>
            </div>
        </div>

        <!-- المحتوى الرئيسي -->
        <main class="max-w-7xl mx-auto w-full px-3 sm:px-6 py-4 space-y-5">

            <!-- 1. قسم قيادة التشكيلات (فوق بعضهما عمودياً أعلى التشكيل الأول) -->
            <section id="formationLeadersSection" aria-label="قادة التشكيلات">
                <div class="flex items-center gap-2 mb-2 px-1">
                    <svg class="w-4 h-4 text-purple-700" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="m2 4 3 12h14l3-12-6 7-4-7-4 7-6-7zm3 16h14"/></svg>
                    <h2 class="text-xs sm:text-sm font-extrabold text-slate-800">قيادة التشكيلات</h2>
                </div>
                <div id="formationLeadersContainer" class="flex flex-col gap-2"></div>
            </section>

            <!-- 2. قسم التشكيل الأول (الفرق من 1 إلى 4) -->
            <section id="formationOneSection" aria-label="التشكيل الأول">
                <div class="bg-gradient-to-l from-slate-900 to-slate-800 text-white px-3.5 py-2.5 rounded-xl shadow-sm border border-slate-700 mb-3 flex flex-wrap items-center justify-between gap-2">
                    <div class="flex items-center gap-2">
                        <span class="bg-sky-500 text-slate-950 font-black text-xs px-2.5 py-0.5 rounded-md">التشكيل الأول</span>
                        <h2 class="text-sm sm:text-base font-extrabold">الفرق (الأول • الثاني • الثالث • الرابع)</h2>
                    </div>
                    <span id="formationOneBadge" class="text-xs font-extrabold bg-slate-700/90 text-slate-200 px-3 py-0.5 rounded-full border border-slate-600">
                        0 / 37 متواجد
                    </span>
                </div>
                <div id="formationOneTeamsContainer" class="grid grid-cols-1 lg:grid-cols-2 gap-3.5"></div>
            </section>

            <!-- فاصل بين التشكيلين -->
            <div class="relative py-1">
                <div class="absolute inset-0 flex items-center" aria-hidden="true">
                    <div class="w-full border-t-2 border-dashed border-slate-300"></div>
                </div>
                <div class="relative flex justify-center">
                    <span class="bg-slate-100 px-3 text-xs font-extrabold text-slate-500">نهاية التشكيل الأول • بداية التشكيل الثاني</span>
                </div>
            </div>

            <!-- 3. قسم التشكيل الثاني (الفرق من 5 إلى 8) -->
            <section id="formationTwoSection" aria-label="التشكيل الثاني">
                <div class="bg-gradient-to-l from-indigo-950 to-slate-900 text-white px-3.5 py-2.5 rounded-xl shadow-sm border border-indigo-800/70 mb-3 flex flex-wrap items-center justify-between gap-2">
                    <div class="flex items-center gap-2">
                        <span class="bg-purple-400 text-slate-950 font-black text-xs px-2.5 py-0.5 rounded-md">التشكيل الثاني</span>
                        <h2 class="text-sm sm:text-base font-extrabold">الفرق (الخامس • السادس • السابع • الثامن)</h2>
                    </div>
                    <span id="formationTwoBadge" class="text-xs font-extrabold bg-indigo-900/90 text-indigo-100 px-3 py-0.5 rounded-full border border-indigo-700">
                        0 / 36 متواجد
                    </span>
                </div>
                <div id="formationTwoTeamsContainer" class="grid grid-cols-1 lg:grid-cols-2 gap-3.5"></div>
            </section>

        </main>

        <!-- تذييل الصفحة -->
        <footer class="bg-white border-t border-slate-200 py-3.5 mt-6">
            <div class="max-w-7xl mx-auto px-4 text-center text-xs text-slate-500 font-semibold space-y-1">
                <div>
                    مزامنة مستمرة مع قاعدة البيانات + حفظ تلقائي في <code class="text-slate-700">localStorage</code> • اضغط على أي بطاقة لتسجيل التواجد باللون <span class="text-red-600 font-extrabold">الأحمر</span>
                </div>
                <div id="footerSyncInfo" class="text-[11px] text-slate-400 font-bold">
                    قاعدة البيانات: https://count-b8746-default-rtdb.firebaseio.com/
                </div>
            </div>
        </footer>
    </div>

    <!-- ===================================================================== -->
    <!-- 3. النوافذ المنبثقة (Modals)                                          -->
    <!-- ===================================================================== -->

    <!-- نافذة تعديل أو إضافة فرد/قائد (للـ Admin فقط) -->
    <div id="personModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
            <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
                <h3 id="personModalTitle" class="font-bold text-base">تعديل البيانات</h3>
                <button type="button" onclick="closePersonModal()" class="text-slate-400 hover:text-white p-1 rounded-lg">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>
                </button>
            </div>
            <form id="personForm" onsubmit="savePersonForm(event)" class="p-5 space-y-4">
                <input type="hidden" id="modalMode">
                <input type="hidden" id="modalCategory">
                <input type="hidden" id="modalTeamId">
                <input type="hidden" id="modalPersonId">

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1.5">الكود <span class="text-red-600">*</span></label>
                    <input type="text" id="inputPersonCode" required placeholder="مثال: 11 أو ق-1" class="w-full bg-slate-50 border border-slate-300 focus:border-red-500 focus:ring-2 focus:ring-red-500/20 rounded-xl px-3.5 py-2.5 text-sm font-bold outline-none">
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1.5">الاسم / اللقب</label>
                    <input type="text" id="inputPersonName" placeholder="اكتب الاسم هنا ليظهر في البطاقة والتقرير..." class="w-full bg-slate-50 border border-slate-300 focus:border-red-500 focus:ring-2 focus:ring-red-500/20 rounded-xl px-3.5 py-2.5 text-sm font-semibold outline-none">
                </div>

                <div id="roleSelectContainer">
                    <label class="block text-xs font-bold text-slate-700 mb-1.5">الصفة / التصنيف في الحصر</label>
                    <select id="inputPersonRole" class="w-full bg-slate-50 border border-slate-300 focus:border-red-500 focus:ring-2 focus:ring-red-500/20 rounded-xl px-3.5 py-2.5 text-sm font-bold outline-none">
                        <option value="leader">قائد فريق</option>
                        <option value="officer">ضابط</option>
                        <option value="assistant">معاون</option>
                    </select>
                </div>

                <div class="flex items-center justify-end gap-2 pt-2 border-t border-slate-100">
                    <button type="button" onclick="closePersonModal()" class="px-4 py-2 rounded-xl text-xs font-bold text-slate-600 hover:bg-slate-100 transition">
                        إلغاء
                    </button>
                    <button type="submit" class="px-5 py-2 rounded-xl text-xs font-bold bg-red-600 hover:bg-red-700 text-white shadow-md transition">
                        حفظ البيانات
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- نافذة إدارة الحسابات وكلمات المرور (للـ Admin فقط) -->
    <div id="authSettingsModal" class="hidden fixed inset-0 z-50 bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto">
        <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden my-auto">
            <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <svg class="w-5 h-5 text-amber-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="18" height="11" x="3" y="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/></svg>
                    <h3 class="font-bold text-base">إدارة الحسابات وكلمات المرور</h3>
                </div>
                <button type="button" onclick="closeAuthSettingsModal()" class="text-slate-400 hover:text-white p-1 rounded-lg">
                    <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M18 6 6 18"/><path d="m6 6 12 12"/></svg>
                </button>
            </div>

            <div class="p-5 space-y-5 max-h-[82vh] overflow-y-auto">
                <div id="authModalAlert" class="hidden px-3.5 py-2.5 rounded-xl text-xs font-extrabold"></div>

                <!-- تعديل كلمة مرور حساب الضابط المناوب / الزائر -->
                <form onsubmit="updateOfficerCredentials(event)" class="bg-slate-50 border border-slate-200 rounded-xl p-4 space-y-3">
                    <div class="flex items-center justify-between border-b border-slate-200 pb-2">
                        <span class="text-xs font-black text-sky-900 bg-sky-100 px-2.5 py-0.5 rounded-md">حساب الضابط المناوب (الزائر)</span>
                        <span class="text-[11px] font-bold text-slate-500" dir="ltr">Username: <strong id="displayOfficerUsername" class="text-slate-800">officer</strong></span>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">كلمة المرور الجديدة لحساب الزائر</label>
                        <input type="text" id="newOfficerPassword" dir="ltr" required placeholder="أدخل كلمة المرور الجديدة" class="w-full bg-white border border-slate-300 focus:border-sky-500 rounded-xl px-3 py-2 text-sm font-bold outline-none">
                    </div>
                    <div class="flex justify-end">
                        <button type="submit" class="px-4 py-2 rounded-xl bg-sky-700 hover:bg-sky-800 text-white text-xs font-bold shadow-sm transition">
                            حفظ كلمة مرور الزائر
                        </button>
                    </div>
                </form>

                <!-- تعديل بيانات حساب المدير -->
                <form onsubmit="updateAdminCredentials(event)" class="bg-amber-50/60 border border-amber-200 rounded-xl p-4 space-y-3">
                    <div class="flex items-center justify-between border-b border-amber-200 pb-2">
                        <span class="text-xs font-black text-amber-950 bg-amber-200/80 px-2.5 py-0.5 rounded-md">حساب مدير النظام (Admin)</span>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">اسم مستخدم المدير (Username)</label>
                        <input type="text" id="editAdminUsername" dir="ltr" required class="w-full bg-white border border-slate-300 focus:border-amber-500 rounded-xl px-3 py-2 text-sm font-bold outline-none">
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">كلمة المرور الحالية للمدير <span class="text-red-600">*</span></label>
                        <input type="password" id="currentAdminPassword" dir="ltr" required placeholder="مطلوبة للتحقق" class="w-full bg-white border border-slate-300 focus:border-amber-500 rounded-xl px-3 py-2 text-sm font-bold outline-none">
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">كلمة المرور الجديدة <span class="text-red-600">*</span></label>
                            <input type="password" id="newAdminPassword" dir="ltr" required placeholder="كلمة المرور الجديدة" class="w-full bg-white border border-slate-300 focus:border-amber-500 rounded-xl px-3 py-2 text-sm font-bold outline-none">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">تأكيد كلمة المرور <span class="text-red-600">*</span></label>
                            <input type="password" id="confirmAdminPassword" dir="ltr" required placeholder="أعد كتابتها" class="w-full bg-white border border-slate-300 focus:border-amber-500 rounded-xl px-3 py-2 text-sm font-bold outline-none">
                        </div>
                    </div>

                    <div class="flex justify-end">
                        <button type="submit" class="px-4 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shadow-sm transition">
                            تحديث بيانات المدير
                        </button>
                    </div>
                </form>

                <!-- استعادة الافتراضي -->
                <div class="pt-2 border-t border-slate-200 flex flex-wrap items-center justify-between gap-2">
                    <button type="button" onclick="resetAuthDefaults()" class="px-3.5 py-2 rounded-xl bg-red-50 hover:bg-red-100 text-red-700 border border-red-200 text-xs font-bold transition">
                        استعادة كلمات المرور الافتراضية
                    </button>
                    <button type="button" onclick="closeAuthSettingsModal()" class="px-4 py-2 rounded-xl bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs font-bold transition">
                        إغلاق
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- نافذة تأكيد الإجراءات -->
    <div id="confirmModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full shadow-2xl border border-slate-200 p-5 text-center space-y-4">
            <div class="w-12 h-12 rounded-full bg-red-100 text-red-600 flex items-center justify-center mx-auto">
                <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="m21.73 18-8-14a2 2 0 0 0-3.48 0l-8 14A2 2 0 0 0 4 21h16a2 2 0 0 0 1.73-3Z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/></svg>
            </div>
            <div>
                <h3 id="confirmTitle" class="text-base font-extrabold text-slate-900">تأكيد الإجراء</h3>
                <p id="confirmMessage" class="text-xs text-slate-600 mt-1.5 leading-relaxed">هل أنت متأكد؟</p>
            </div>
            <div class="flex items-center gap-2 pt-2">
                <button type="button" onclick="closeConfirmModal()" class="flex-1 py-2.5 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition">
                    تراجع
                </button>
                <button type="button" id="confirmExecuteBtn" class="flex-1 py-2.5 rounded-xl text-xs font-bold bg-red-600 hover:bg-red-700 text-white shadow transition">
                    نعم، تنفيذ
                </button>
            </div>
        </div>
    </div>

    <!-- إشعار Toast منبثق -->
    <div id="toastNotification" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-2 bg-slate-900 text-white px-4 py-2.5 rounded-xl shadow-2xl border border-slate-700 text-xs sm:text-sm font-bold transition-all">
        <svg class="w-4 h-4 text-emerald-400 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>
        <span id="toastMessage">تمت العملية بنجاح</span>
    </div>

    <!-- ===================================================================== -->
    <!-- 4. منطق التطبيق، الصلاحيات، والتخزين + مزامنة Firebase RTDB (JS)     -->
    <!-- ===================================================================== -->
    <script>
        // مفاتيح التخزين المحلي للبيانات والحسابات والجلسة
        const DATA_STORAGE_KEY = 'attendance_v5_data';
        const AUTH_STORAGE_KEY = 'attendance_v5_auth';
        const SESSION_STORAGE_KEY = 'attendance_v5_session';

        // إعدادات رابط مزامنة قاعدة بيانات Firebase Realtime Database
        const FIREBASE_RTDB_BASE_URL = 'https://count-b8746-default-rtdb.firebaseio.com';
        const FIREBASE_NODE_PATH = '/attendance_tracker_v5';
        const RTDB_POLL_INTERVAL_MS = 3500; // استطلاع مستمر كل 3.5 ثوانٍ للمزامنة الفورية بين الأجهزة
        const RTDB_PUSH_DEBOUNCE_MS = 250;  // تجميع التعديلات السريعة قبل الإرسال

        // الحسابات الافتراضية المعتمدة
        const DEFAULT_AUTH_ACCOUNTS = {
            officer: {
                username: 'officer',
                password: 'HR78',
                role: 'officer'
            },
            admin: {
                username: 'admin',
                password: 'Admin@7878',
                role: 'admin'
            }
        };

        // أسماء الفرق الثمانية
        const TEAM_NAMES = [
            'الفريق الأول',
            'الفريق الثاني',
            'الفريق الثالث',
            'الفريق الرابع',
            'الفريق الخامس',
            'الفريق السادس',
            'الفريق السابع',
            'الفريق الثامن'
        ];

        // حالة التطبيق العامة
        let appState = {
            currentUser: null,
            authAccounts: null,
            formationLeaders: [],
            teams: [],
            updatedAt: 0,
            filter: 'all', // 'all' | 'present' | 'absent'
            searchQuery: '',
            editMode: false,
            headerCollapsed: false,
            sync: {
                status: 'syncing', // 'syncing' | 'synced' | 'offline' | 'error'
                lastSyncTime: null,
                errorReason: '',
                isPushing: false,
                isPulling: false,
                pendingPush: false
            }
        };

        let pendingConfirmAction = null;
        let rtdbPollTimer = null;
        let rtdbPushDebounceTimer = null;

        /**
         * التحقق من امتلاك المستخدم الحالي صلاحية المدير
         */
        function isAdmin() {
            return Boolean(appState.currentUser && appState.currentUser.role === 'admin');
        }

        /**
         * تحديث مؤشر حالة المزامنة في الواجهة (بدون كسر التصميم)
         */
        function updateSyncStatusUI(status, detailText = '') {
            appState.sync.status = status;
            if (detailText) {
                appState.sync.errorReason = detailText;
            } else if (status === 'synced') {
                appState.sync.errorReason = '';
            }

            const badge = document.getElementById('syncStatusBadge');
            const dot = document.getElementById('syncStatusDot');
            const textEl = document.getElementById('syncStatusText');
            const iconEl = document.getElementById('manualSyncIcon');
            const footerInfo = document.getElementById('footerSyncInfo');

            if (!badge || !dot || !textEl) return;

            if (status === 'syncing') {
                badge.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border bg-sky-500/15 border-sky-400/40 text-sky-200 hover:bg-sky-500/25 transition inline-flex items-center gap-1.5 shrink-0 cursor-pointer';
                dot.className = 'w-2 h-2 rounded-full bg-sky-400 animate-ping';
                textEl.textContent = 'جاري المزامنة...';
                if (iconEl) iconEl.classList.add('animate-spin');
            } else if (status === 'synced') {
                const timePart = appState.sync.lastSyncTime ? ` • ${appState.sync.lastSyncTime}` : '';
                badge.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border bg-emerald-500/15 border-emerald-400/40 text-emerald-200 hover:bg-emerald-500/25 transition inline-flex items-center gap-1.5 shrink-0 cursor-pointer';
                dot.className = 'w-2 h-2 rounded-full bg-emerald-400';
                textEl.textContent = `متزامن سحابياً${timePart}`;
                if (iconEl) iconEl.classList.remove('animate-spin');
            } else if (status === 'offline') {
                badge.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border bg-amber-500/15 border-amber-400/50 text-amber-200 hover:bg-amber-500/25 transition inline-flex items-center gap-1.5 shrink-0 cursor-pointer';
                dot.className = 'w-2 h-2 rounded-full bg-amber-400';
                textEl.textContent = 'محلي فقط (بدون إنترنت)';
                if (iconEl) iconEl.classList.remove('animate-spin');
            } else {
                badge.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border bg-red-500/20 border-red-400/50 text-red-200 hover:bg-red-500/30 transition inline-flex items-center gap-1.5 shrink-0 cursor-pointer';
                dot.className = 'w-2 h-2 rounded-full bg-red-400';
                textEl.textContent = detailText ? `محلي (${detailText})` : 'تعذر المزامنة • حفظ محلي';
                if (iconEl) iconEl.classList.remove('animate-spin');
            }

            if (footerInfo) {
                const syncNote = status === 'synced'
                    ? `متصل ومزامن (${appState.sync.lastSyncTime || 'الآن'})`
                    : status === 'offline'
                        ? 'وضع غير متصل — التعديلات محفوظة محلياً وستُرفع تلقائياً عند عودة الاتصال'
                        : `وضع احتياطي محلي نشط (${detailText || 'تحقق من قواعد قاعدة البيانات أو الاتصال'})`;
                footerInfo.textContent = `قاعدة البيانات: ${FIREBASE_RTDB_BASE_URL}/ • ${syncNote}`;
            }
        }

        /**
         * بناء رابط نقطة النهاية في Firebase Realtime Database
         */
        function getRtdbEndpointUrl(subPath = '') {
            const cleanBase = FIREBASE_RTDB_BASE_URL.replace(/\/+$/, '');
            const cleanNode = FIREBASE_NODE_PATH.replace(/^\/+|\/+$/g, '');
            const cleanSub = subPath ? `/${subPath.replace(/^\/+|\/+$/g, '')}` : '';
            return `${cleanBase}/${cleanNode}${cleanSub}.json`;
        }

        /**
         * التحقق من صحة بنية بيانات الحصر المستلمة
         */
        function isValidAttendancePayload(payload) {
            return Boolean(
                payload &&
                Array.isArray(payload.formationLeaders) &&
                Array.isArray(payload.teams) &&
                payload.teams.length === 8
            );
        }

        /**
         * حفظ البيانات محلياً في localStorage وجدولة مزامنتها مع Firebase RTDB
         */
        function saveData(options = {}) {
            const { skipRemotePush = false, timestamp = Date.now() } = options;
            appState.updatedAt = timestamp;

            const payloadToStore = {
                formationLeaders: appState.formationLeaders,
                teams: appState.teams,
                updatedAt: appState.updatedAt
            };

            try {
                localStorage.setItem(DATA_STORAGE_KEY, JSON.stringify(payloadToStore));
            } catch (err) {
                console.error('خطأ أثناء حفظ بيانات الحصر محلياً:', err);
            }

            if (!skipRemotePush) {
                schedulePushToRtdb();
            }
        }

        /**
         * جدولة إرسال التحديث إلى Firebase Realtime Database مع تجميع سريع
         */
        function schedulePushToRtdb() {
            appState.sync.pendingPush = true;
            if (!navigator.onLine) {
                updateSyncStatusUI('offline');
                return;
            }
            updateSyncStatusUI('syncing');

            if (rtdbPushDebounceTimer) {
                clearTimeout(rtdbPushDebounceTimer);
            }
            rtdbPushDebounceTimer = setTimeout(() => {
                pushDataToRtdb();
            }, RTDB_PUSH_DEBOUNCE_MS);
        }

        /**
         * رفع حالة الحصر الكاملة إلى Firebase Realtime Database عبر PUT
         * مع fallback ذكي إلى localStorage عند عدم توفر الإنترنت أو رفض القواعد مؤقتاً
         */
        async function pushDataToRtdb() {
            if (!navigator.onLine) {
                appState.sync.pendingPush = true;
                updateSyncStatusUI('offline');
                return;
            }

            if (appState.sync.isPushing) {
                appState.sync.pendingPush = true;
                return;
            }

            appState.sync.isPushing = true;
            appState.sync.pendingPush = false;

            const payload = {
                formationLeaders: appState.formationLeaders,
                teams: appState.teams,
                updatedAt: appState.updatedAt || Date.now(),
                updatedBy: appState.currentUser ? appState.currentUser.username : 'system'
            };

            try {
                const controller = new AbortController();
                const timeoutId = setTimeout(() => controller.abort(), 7000);

                const response = await fetch(getRtdbEndpointUrl(), {
                    method: 'PUT',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify(payload),
                    signal: controller.signal
                });

                clearTimeout(timeoutId);

                if (response.ok) {
                    appState.sync.lastSyncTime = getCurrentTimeFormatted();
                    updateSyncStatusUI('synced');
                } else if (response.status === 401 || response.status === 403) {
                    // رفض قواعد قاعدة البيانات مؤقتاً -> الإبقاء على التخزين المحلي دون تعطيل العمل
                    appState.sync.pendingPush = true;
                    updateSyncStatusUI('error', 'قيود القواعد');
                } else {
                    appState.sync.pendingPush = true;
                    updateSyncStatusUI('error', `رمز ${response.status}`);
                }
            } catch (err) {
                appState.sync.pendingPush = true;
                if (!navigator.onLine) {
                    updateSyncStatusUI('offline');
                } else {
                    updateSyncStatusUI('error', 'انقطاع مؤقت');
                }
            } finally {
                appState.sync.isPushing = false;
                if (appState.sync.pendingPush && navigator.onLine) {
                    rtdbPushDebounceTimer = setTimeout(() => {
                        pushDataToRtdb();
                    }, 1500);
                }
            }
        }

        /**
         * جلب البيانات من Firebase Realtime Database ومزامنتها مع الحالة المحلية
         */
        async function pullDataFromRtdb(options = {}) {
            const { showFeedbackOnManual = false } = options;

            if (!navigator.onLine) {
                updateSyncStatusUI('offline');
                if (showFeedbackOnManual) {
                    showToast('لا يوجد اتصال بالإنترنت — يتم العمل بالنسخة المحلية المحفوظة');
                }
                return;
            }

            if (appState.sync.isPulling) return;
            appState.sync.isPulling = true;

            if (showFeedbackOnManual || appState.sync.status === 'syncing') {
                updateSyncStatusUI('syncing');
            }

            try {
                const controller = new AbortController();
                const timeoutId = setTimeout(() => controller.abort(), 7000);

                const response = await fetch(getRtdbEndpointUrl(), {
                    method: 'GET',
                    cache: 'no-store',
                    signal: controller.signal
                });

                clearTimeout(timeoutId);

                if (!response.ok) {
                    if (response.status === 401 || response.status === 403) {
                        updateSyncStatusUI('error', 'قيود القواعد');
                        if (showFeedbackOnManual) {
                            showToast('تعذر القراءة السحابية بسبب قواعد الوصول — البيانات محفوظة محلياً');
                        }
                    } else {
                        updateSyncStatusUI('error', `رمز ${response.status}`);
                        if (showFeedbackOnManual) {
                            showToast('تعذر الاتصال بقاعدة البيانات حالياً');
                        }
                    }
                    return;
                }

                const remoteData = await response.json();

                if (isValidAttendancePayload(remoteData)) {
                    const remoteUpdatedAt = Number(remoteData.updatedAt) || 0;
                    const localUpdatedAt = Number(appState.updatedAt) || 0;

                    if (appState.sync.pendingPush && localUpdatedAt > remoteUpdatedAt) {
                        await pushDataToRtdb();
                    } else if (remoteUpdatedAt > localUpdatedAt || (!localUpdatedAt && remoteUpdatedAt >= 0)) {
                        // تطبيق البيانات الأحدث من قاعدة البيانات السحابية
                        appState.formationLeaders = remoteData.formationLeaders;
                        appState.teams = remoteData.teams;
                        appState.updatedAt = remoteUpdatedAt || Date.now();

                        try {
                            localStorage.setItem(DATA_STORAGE_KEY, JSON.stringify({
                                formationLeaders: appState.formationLeaders,
                                teams: appState.teams,
                                updatedAt: appState.updatedAt
                            }));
                        } catch (e) {
                            console.error('خطأ أثناء تحديث الكاش المحلي:', e);
                        }

                        appState.sync.lastSyncTime = getCurrentTimeFormatted();
                        updateSyncStatusUI('synced');
                        if (appState.currentUser) {
                            renderApp();
                        }
                        if (showFeedbackOnManual) {
                            showToast('تمت المزامنة مع قاعدة البيانات بنجاح');
                        }
                    } else {
                        appState.sync.lastSyncTime = getCurrentTimeFormatted();
                        updateSyncStatusUI('synced');
                        if (showFeedbackOnManual) {
                            showToast('البيانات متزامنة ومحدّثة بالكامل');
                        }
                    }
                } else {
                    // قاعدة البيانات فارغة بعد -> رفع البيانات الحالية لتهيئتها سحابياً
                    await pushDataToRtdb();
                    if (showFeedbackOnManual) {
                        showToast('تمت تهيئة ومزامنة البيانات مع قاعدة البيانات');
                    }
                }
            } catch (err) {
                if (!navigator.onLine) {
                    updateSyncStatusUI('offline');
                } else {
                    updateSyncStatusUI('error', 'انقطاع مؤقت');
                }
                if (showFeedbackOnManual) {
                    showToast('تم الإبقاء على النسخة المحلية لعدم توفر استجابة سحابية');
                }
            } finally {
                appState.sync.isPulling = false;
            }
        }

        /**
         * بدء المزامنة المستمرة الدورية (REST Polling) ومستمعات حالة الشبكة
         */
        function startRealtimeSyncLoop() {
            if (rtdbPollTimer) {
                clearInterval(rtdbPollTimer);
            }

            // مزامنة فورية أولى
            pullDataFromRtdb();

            // استطلاع دوري مستمر لجلب أي تغييرات من أجهزة أخرى
            rtdbPollTimer = setInterval(() => {
                if (!appState.currentUser) return;
                if (appState.editMode && isAdmin()) return;
                pullDataFromRtdb();
            }, RTDB_POLL_INTERVAL_MS);
        }

        /**
         * مزامنة يدوية فورية عند ضغط المستخدم على زر المزامنة أو شارة الحالة
         */
        async function triggerManualSync() {
            if (!navigator.onLine) {
                updateSyncStatusUI('offline');
                showToast('أنت غير متصل بالإنترنت — التعديلات محفوظة في التخزين المحلي');
                return;
            }
            updateSyncStatusUI('syncing');
            if (appState.sync.pendingPush) {
                await pushDataToRtdb();
            }
            await pullDataFromRtdb({ showFeedbackOnManual: true });
        }

        /**
         * تحميل بيانات الحسابات من localStorage أو تهيئتها بالقيم الافتراضية
         */
        function loadAuthAccounts() {
            try {
                const raw = localStorage.getItem(AUTH_STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (parsed && parsed.officer && parsed.admin) {
                        appState.authAccounts = parsed;
                        return;
                    }
                }
            } catch (err) {
                console.error('خطأ أثناء قراءة بيانات الحسابات:', err);
            }
            appState.authAccounts = JSON.parse(JSON.stringify(DEFAULT_AUTH_ACCOUNTS));
            saveAuthAccounts();
        }

        /**
         * حفظ بيانات الحسابات في localStorage
         */
        function saveAuthAccounts() {
            try {
                localStorage.setItem(AUTH_STORAGE_KEY, JSON.stringify(appState.authAccounts));
            } catch (err) {
                console.error('خطأ أثناء حفظ بيانات الحسابات:', err);
            }
        }

        /**
         * استعادة الجلسة المحفوظة من sessionStorage أو localStorage
         */
        function restoreSession() {
            try {
                const sessionRaw = sessionStorage.getItem(SESSION_STORAGE_KEY) || localStorage.getItem(SESSION_STORAGE_KEY);
                if (sessionRaw) {
                    const sessionData = JSON.parse(sessionRaw);
                    if (sessionData && (sessionData.role === 'admin' || sessionData.role === 'officer')) {
                        appState.currentUser = sessionData;
                        showMainApp();
                        return true;
                    }
                }
            } catch (err) {
                console.error('خطأ أثناء استعادة الجلسة:', err);
            }
            showLoginScreen();
            return false;
        }

        /**
         * التحقق من بيانات تسجيل الدخول وحفظ الجلسة
         */
        function handleLoginSubmit(event) {
            event.preventDefault();
            const usernameInput = document.getElementById('loginUsername').value.trim().toLowerCase();
            const passwordInput = document.getElementById('loginPassword').value;
            const rememberMe = document.getElementById('rememberMeCheckbox').checked;

            const adminAcc = appState.authAccounts.admin;
            const officerAcc = appState.authAccounts.officer;

            let matchedUser = null;
            if (usernameInput === adminAcc.username.trim().toLowerCase() && passwordInput === adminAcc.password) {
                matchedUser = { username: adminAcc.username, role: 'admin' };
            } else if (usernameInput === officerAcc.username.trim().toLowerCase() && passwordInput === officerAcc.password) {
                matchedUser = { username: officerAcc.username, role: 'officer' };
            }

            if (matchedUser) {
                appState.currentUser = matchedUser;
                appState.editMode = false;

                const serialized = JSON.stringify(matchedUser);
                sessionStorage.setItem(SESSION_STORAGE_KEY, serialized);
                if (rememberMe) {
                    localStorage.setItem(SESSION_STORAGE_KEY, serialized);
                } else {
                    localStorage.removeItem(SESSION_STORAGE_KEY);
                }

                document.getElementById('loginErrorBox').classList.add('hidden');
                document.getElementById('loginPassword').value = '';
                showMainApp();
                pullDataFromRtdb();
                showToast(matchedUser.role === 'admin' ? 'مرحباً بك يا مدير النظام (Admin)' : 'تم الدخول بحساب ضابط مناوب (Officer)');
            } else {
                const errorBox = document.getElementById('loginErrorBox');
                const loginCard = document.getElementById('loginCard');
                errorBox.classList.remove('hidden');
                loginCard.classList.remove('animate-shake');
                void loginCard.offsetWidth;
                loginCard.classList.add('animate-shake');
            }
        }

        /**
         * تبديل إظهار أو إخفاء كلمة المرور
         */
        function togglePasswordVisibility(inputId) {
            const input = document.getElementById(inputId);
            if (!input) return;
            input.type = input.type === 'password' ? 'text' : 'password';
        }

        /**
         * تسجيل الخروج وإنهاء الجلسة
         */
        function logoutUser() {
            appState.currentUser = null;
            appState.editMode = false;
            sessionStorage.removeItem(SESSION_STORAGE_KEY);
            localStorage.removeItem(SESSION_STORAGE_KEY);
            closePersonModal();
            closeAuthSettingsModal();
            closeConfirmModal();
            showLoginScreen();
        }

        function showLoginScreen() {
            document.getElementById('mainAppContainer').classList.add('hidden');
            document.getElementById('loginScreen').classList.remove('hidden');
        }

        function showMainApp() {
            document.getElementById('loginScreen').classList.add('hidden');
            document.getElementById('mainAppContainer').classList.remove('hidden');
            applyRolePermissionsUI();
            renderApp();
        }

        /**
         * إظهار أو إخفاء عناصر التحكم الخاصة بالمدير حسب الصلاحية الحالية
         */
        function applyRolePermissionsUI() {
            const roleBadge = document.getElementById('roleBadgeDisplay');
            const editModeBtn = document.getElementById('editModeBtn');
            const authSettingsBtn = document.getElementById('authSettingsBtn');
            const editModeBanner = document.getElementById('editModeBanner');

            if (isAdmin()) {
                roleBadge.textContent = `مدير النظام (${appState.currentUser.username})`;
                roleBadge.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border bg-amber-500/20 border-amber-400/50 text-amber-200 shrink-0';

                editModeBtn.classList.remove('hidden');
                editModeBtn.classList.add('flex');

                authSettingsBtn.classList.remove('hidden');
                authSettingsBtn.classList.add('flex');
            } else {
                roleBadge.textContent = `حساب: ضابط مناوب (${appState.currentUser.username})`;
                roleBadge.className = 'text-[11px] font-extrabold px-2.5 py-0.5 rounded-full border bg-sky-500/20 border-sky-400/40 text-sky-200 shrink-0';

                editModeBtn.classList.add('hidden');
                editModeBtn.classList.remove('flex');

                authSettingsBtn.classList.add('hidden');
                authSettingsBtn.classList.remove('flex');

                editModeBanner.classList.add('hidden');
                appState.editMode = false;
            }
        }

        /**
         * طي أو توسيع لوحة الملخص العلوية
         */
        function toggleHeaderCollapse() {
            appState.headerCollapsed = !appState.headerCollapsed;
            const compactBar = document.getElementById('headerCompactBar');
            const expandedContent = document.getElementById('headerExpandedContent');

            if (appState.headerCollapsed) {
                expandedContent.classList.add('hidden');
                compactBar.classList.remove('hidden');
            } else {
                compactBar.classList.add('hidden');
                expandedContent.classList.remove('hidden');
            }
        }

        /**
         * إنشاء التوزيع الافتراضي لقادة التشكيلات والفرق الثمانية
         */
        function createDefaultData() {
            const formationLeaders = [
                {
                    id: 'formation-1',
                    code: 'ق-1',
                    name: 'قائد التشكيل الأول',
                    present: false,
                    checkInTime: null
                },
                {
                    id: 'formation-2',
                    code: 'ق-2',
                    name: 'قائد التشكيل الثاني',
                    present: false,
                    checkInTime: null
                }
            ];

            const teams = [];
            for (let teamNum = 1; teamNum <= 8; teamNum++) {
                const memberCount = teamNum === 4 ? 10 : 9;
                const members = [];

                for (let idx = 1; idx <= memberCount; idx++) {
                    const code = `${idx}${teamNum}`;
                    let role = 'assistant';

                    if (idx === 1) {
                        role = 'leader';
                    } else if (teamNum === 5) {
                        role = (idx >= 2 && idx <= 7) ? 'officer' : 'assistant';
                    } else {
                        role = (idx >= 2 && idx <= 6) ? 'officer' : 'assistant';
                    }

                    members.push({
                        id: `t${teamNum}-m${idx}`,
                        code: code,
                        name: '',
                        role: role,
                        present: false,
                        checkInTime: null
                    });
                }

                teams.push({
                    id: teamNum,
                    name: TEAM_NAMES[teamNum - 1],
                    members: members
                });
            }

            return { formationLeaders, teams };
        }

        /**
         * تحميل بيانات المنظومة من localStorage أو تهيئتها افتراضياً
         */
        function loadData() {
            try {
                const raw = localStorage.getItem(DATA_STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (isValidAttendancePayload(parsed)) {
                        appState.formationLeaders = parsed.formationLeaders;
                        appState.teams = parsed.teams;
                        appState.updatedAt = Number(parsed.updatedAt) || 0;
                        return;
                    }
                }
            } catch (err) {
                console.error('خطأ أثناء قراءة بيانات الحصر:', err);
            }

            const defaults = createDefaultData();
            appState.formationLeaders = defaults.formationLeaders;
            appState.teams = defaults.teams;
            appState.updatedAt = 0;
            saveData({ skipRemotePush: true, timestamp: 0 });
        }

        function getCurrentTimeFormatted() {
            return new Date().toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' });
        }

        function updateHeaderDate() {
            const dateEl = document.getElementById('currentDateDisplay');
            if (!dateEl) return;
            const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
            dateEl.textContent = new Date().toLocaleDateString('ar-EG', options);
        }

        /**
         * تبديل حالة تواجد قائد التشكيل وتسجيل وقت الحضور
         */
        function toggleFormationLeaderPresence(leaderId) {
            if (appState.editMode && isAdmin()) return;
            const leader = appState.formationLeaders.find(f => f.id === leaderId);
            if (!leader) return;

            leader.present = !leader.present;
            leader.checkInTime = leader.present ? getCurrentTimeFormatted() : null;
            saveData();
            renderApp();
        }

        /**
         * تبديل حالة تواجد عضو الفريق وتسجيل وقت الحضور
         */
        function toggleMemberPresence(teamId, memberId) {
            if (appState.editMode && isAdmin()) return;
            const team = appState.teams.find(t => t.id === teamId);
            if (!team) return;

            const member = team.members.find(m => m.id === memberId);
            if (!member) return;

            member.present = !member.present;
            member.checkInTime = member.present ? getCurrentTimeFormatted() : null;
            saveData();
            renderApp();
        }

        /**
         * تحديث الإحصائيات والعدادات في لوحة الملخص والتشكيلات
         */
        function updateStatistics() {
            const formationsTotal = appState.formationLeaders.length;
            const presentFormations = appState.formationLeaders.filter(f => f.present);

            document.getElementById('statFormationsPresent').textContent = presentFormations.length;
            document.getElementById('statFormationsTotal').textContent = formationsTotal;

            const formationsNamesEl = document.getElementById('statFormationsNames');
            if (presentFormations.length > 0) {
                formationsNamesEl.textContent = presentFormations
                    .map(f => f.name ? `${f.name} (${f.code})` : f.code)
                    .join(' • ');
                formationsNamesEl.className = 'text-[10px] font-extrabold text-purple-200 truncate mt-0.5';
            } else {
                formationsNamesEl.textContent = 'لا يوجد متواجدون';
                formationsNamesEl.className = 'text-[10px] font-semibold text-slate-400 truncate mt-0.5';
            }

            let teamLeadersTotal = 0;
            let presentTeamLeaders = [];
            let officersTotal = 0;
            let officersPresent = 0;
            let assistantsTotal = 0;
            let assistantsPresent = 0;

            appState.teams.forEach(team => {
                team.members.forEach(m => {
                    if (m.role === 'leader') {
                        teamLeadersTotal++;
                        if (m.present) presentTeamLeaders.push({ code: m.code, name: m.name });
                    } else if (m.role === 'officer') {
                        officersTotal++;
                        if (m.present) officersPresent++;
                    } else {
                        assistantsTotal++;
                        if (m.present) assistantsPresent++;
                    }
                });
            });

            document.getElementById('statTeamLeadersPresent').textContent = presentTeamLeaders.length;
            document.getElementById('statTeamLeadersTotal').textContent = teamLeadersTotal;

            const teamLeadersListEl = document.getElementById('statTeamLeadersList');
            if (presentTeamLeaders.length > 0) {
                const formattedLeaders = presentTeamLeaders
                    .map(l => l.name ? `${l.code} (${l.name})` : l.code)
                    .join('، ');
                teamLeadersListEl.textContent = formattedLeaders;
                teamLeadersListEl.title = formattedLeaders;
                teamLeadersListEl.className = 'text-[10px] font-extrabold text-sky-200 truncate mt-0.5';
            } else {
                teamLeadersListEl.textContent = 'لا يوجد متواجدون';
                teamLeadersListEl.title = '';
                teamLeadersListEl.className = 'text-[10px] font-semibold text-slate-400 truncate mt-0.5';
            }

            document.getElementById('statOfficersPresent').textContent = officersPresent;
            document.getElementById('statOfficersTotal').textContent = officersTotal;

            document.getElementById('statAssistantsPresent').textContent = assistantsPresent;
            document.getElementById('statAssistantsTotal').textContent = assistantsTotal;

            const grandPresent = presentFormations.length + presentTeamLeaders.length + officersPresent + assistantsPresent;
            const grandTotal = formationsTotal + teamLeadersTotal + officersTotal + assistantsTotal;
            const grandPercent = grandTotal > 0 ? Math.round((grandPresent / grandTotal) * 100) : 0;

            document.getElementById('statGrandPresent').textContent = grandPresent;
            document.getElementById('statGrandTotal').textContent = grandTotal;
            document.getElementById('statGrandPercent').textContent = `${grandPercent}%`;

            document.getElementById('compactGrandPresent').textContent = grandPresent;
            document.getElementById('compactGrandTotal').textContent = grandTotal;
            document.getElementById('compactFormations').textContent = `${presentFormations.length}/${formationsTotal}`;
            document.getElementById('compactLeaders').textContent = `${presentTeamLeaders.length}/${teamLeadersTotal}`;
            document.getElementById('compactOfficers').textContent = `${officersPresent}/${officersTotal}`;
            document.getElementById('compactAssistants').textContent = `${assistantsPresent}/${assistantsTotal}`;

            const f1Teams = appState.teams.filter(t => t.id >= 1 && t.id <= 4);
            const f1Present = f1Teams.reduce((acc, t) => acc + t.members.filter(m => m.present).length, 0);
            const f1Total = f1Teams.reduce((acc, t) => acc + t.members.length, 0);
            const f1Badge = document.getElementById('formationOneBadge');
            if (f1Badge) {
                f1Badge.textContent = `${f1Present} / ${f1Total} متواجد`;
                f1Badge.className = f1Present > 0
                    ? 'text-xs font-extrabold bg-red-600 text-white px-3 py-0.5 rounded-full shadow-sm'
                    : 'text-xs font-extrabold bg-slate-700/90 text-slate-200 px-3 py-0.5 rounded-full border border-slate-600';
            }

            const f2Teams = appState.teams.filter(t => t.id >= 5 && t.id <= 8);
            const f2Present = f2Teams.reduce((acc, t) => acc + t.members.filter(m => m.present).length, 0);
            const f2Total = f2Teams.reduce((acc, t) => acc + t.members.length, 0);
            const f2Badge = document.getElementById('formationTwoBadge');
            if (f2Badge) {
                f2Badge.textContent = `${f2Present} / ${f2Total} متواجد`;
                f2Badge.className = f2Present > 0
                    ? 'text-xs font-extrabold bg-red-600 text-white px-3 py-0.5 rounded-full shadow-sm'
                    : 'text-xs font-extrabold bg-indigo-900/90 text-indigo-100 px-3 py-0.5 rounded-full border border-indigo-700';
            }
        }

        /**
         * تغيير حالة الفلترة (الكل / المتواجدون فقط / غير المتواجدين)
         */
        function setFilter(filterVal) {
            appState.filter = filterVal;
            const btns = {
                all: document.getElementById('filterAllBtn'),
                present: document.getElementById('filterPresentBtn'),
                absent: document.getElementById('filterAbsentBtn')
            };

            Object.keys(btns).forEach(key => {
                if (!btns[key]) return;
                if (key === filterVal) {
                    btns[key].className = 'flex-1 sm:flex-none px-3 py-1.5 rounded-lg text-xs font-extrabold bg-slate-900 text-white transition cursor-pointer';
                } else {
                    btns[key].className = 'flex-1 sm:flex-none px-3 py-1.5 rounded-lg text-xs font-extrabold bg-slate-100 text-slate-700 hover:bg-slate-200 transition cursor-pointer';
                }
            });

            renderApp();
        }

        /**
         * تحديث نص البحث وإعادة الرسم
         */
        function handleSearch(val) {
            appState.searchQuery = val || '';
            renderApp();
        }

        /**
         * التحقق من مطابقة الفرد للفلترة والبحث
         */
        function matchesFilterAndSearch(person) {
            if (appState.filter === 'present' && !person.present) return false;
            if (appState.filter === 'absent' && person.present) return false;

            if (appState.searchQuery.trim() !== '') {
                const q = appState.searchQuery.trim().toLowerCase();
                const codeMatch = (person.code || '').toLowerCase().includes(q);
                const nameMatch = (person.name || '').toLowerCase().includes(q);
                return codeMatch || nameMatch;
            }
            return true;
        }

        /**
         * تبديل وضع إدارة الفرق والأكواد (للمدير فقط)
         */
        function toggleEditMode() {
            if (!isAdmin()) {
                showToast('غير مصرح: هذه الصلاحية لمدير النظام فقط');
                return;
            }

            appState.editMode = !appState.editMode;
            const banner = document.getElementById('editModeBanner');
            const editBtn = document.getElementById('editModeBtn');

            if (appState.editMode) {
                banner.classList.remove('hidden');
                editBtn.className = 'flex items-center gap-1 bg-amber-500 text-slate-950 border border-amber-400 px-2.5 py-1 rounded-lg text-[11px] font-extrabold transition cursor-pointer';
            } else {
                banner.classList.add('hidden');
                editBtn.className = 'flex items-center gap-1 bg-slate-800 hover:bg-slate-700 border border-amber-500/40 text-amber-200 px-2.5 py-1 rounded-lg text-[11px] font-bold transition cursor-pointer';
            }
            renderApp();
        }

        /**
         * فتح نافذة تعديل بيانات فرد أو قائد تشكيل
         */
        function openEditPersonModal(category, teamId, personId) {
            if (!isAdmin()) {
                showToast('غير مصرح: التعديل متاح لمدير النظام فقط');
                return;
            }

            document.getElementById('modalMode').value = 'edit';
            document.getElementById('modalCategory').value = category;
            document.getElementById('modalTeamId').value = teamId || '';
            document.getElementById('modalPersonId').value = personId;

            const roleContainer = document.getElementById('roleSelectContainer');

            if (category === 'formation') {
                const leader = appState.formationLeaders.find(f => f.id === personId);
                if (!leader) return;
                document.getElementById('personModalTitle').textContent = 'تعديل بيانات قائد التشكيل';
                document.getElementById('inputPersonCode').value = leader.code || '';
                document.getElementById('inputPersonName').value = leader.name || '';
                roleContainer.classList.add('hidden');
            } else {
                const team = appState.teams.find(t => t.id === teamId);
                if (!team) return;
                const member = team.members.find(m => m.id === personId);
                if (!member) return;
                document.getElementById('personModalTitle').textContent = `تعديل بيانات عضو (${team.name})`;
                document.getElementById('inputPersonCode').value = member.code || '';
                document.getElementById('inputPersonName').value = member.name || '';
                document.getElementById('inputPersonRole').value = member.role || 'assistant';
                roleContainer.classList.remove('hidden');
            }

            document.getElementById('personModal').classList.remove('hidden');
        }

        /**
         * فتح نافذة إضافة عضو جديد إلى فريق
         */
        function openAddPersonModal(category, teamId) {
            if (!isAdmin()) {
                showToast('غير مصرح: الإضافة متاحة لمدير النظام فقط');
                return;
            }

            const team = appState.teams.find(t => t.id === teamId);
            if (!team) return;

            document.getElementById('modalMode').value = 'add';
            document.getElementById('modalCategory').value = category;
            document.getElementById('modalTeamId').value = teamId;
            document.getElementById('modalPersonId').value = '';

            document.getElementById('personModalTitle').textContent = `إضافة عضو جديد إلى ${team.name}`;
            document.getElementById('inputPersonCode').value = '';
            document.getElementById('inputPersonName').value = '';
            document.getElementById('inputPersonRole').value = 'assistant';
            document.getElementById('roleSelectContainer').classList.remove('hidden');

            document.getElementById('personModal').classList.remove('hidden');
        }

        function closePersonModal() {
            document.getElementById('personModal').classList.add('hidden');
        }

        /**
         * حفظ التعديلات أو الإضافة الجديدة لعضو/قائد
         */
        function savePersonForm(event) {
            event.preventDefault();
            if (!isAdmin()) return;

            const mode = document.getElementById('modalMode').value;
            const category = document.getElementById('modalCategory').value;
            const teamId = parseInt(document.getElementById('modalTeamId').value, 10);
            const personId = document.getElementById('modalPersonId').value;

            const codeVal = document.getElementById('inputPersonCode').value.trim();
            const nameVal = document.getElementById('inputPersonName').value.trim();
            const roleVal = document.getElementById('inputPersonRole').value;

            if (!codeVal) return;

            if (category === 'formation') {
                const leader = appState.formationLeaders.find(f => f.id === personId);
                if (leader) {
                    leader.code = codeVal;
                    leader.name = nameVal;
                }
            } else {
                const team = appState.teams.find(t => t.id === teamId);
                if (!team) return;

                if (mode === 'edit') {
                    const member = team.members.find(m => m.id === personId);
                    if (member) {
                        member.code = codeVal;
                        member.name = nameVal;
                        member.role = roleVal;
                    }
                } else {
                    team.members.push({
                        id: `t${teamId}-custom-${Date.now()}`,
                        code: codeVal,
                        name: nameVal,
                        role: roleVal,
                        present: false,
                        checkInTime: null
                    });
                }
            }

            saveData();
            closePersonModal();
            renderApp();
            showToast('تم حفظ البيانات ومزامنتها');
        }

        /**
         * حذف عضو من فريق (للمدير فقط)
         */
        function deletePerson(teamId, personId) {
            if (!isAdmin()) {
                showToast('غير مصرح: الحذف متاح لمدير النظام فقط');
                return;
            }
            const team = appState.teams.find(t => t.id === teamId);
            if (!team) return;
            team.members = team.members.filter(m => m.id !== personId);
            saveData();
            renderApp();
            showToast('تم حذف العضو من الفريق');
        }

        /**
         * فتح نافذة إدارة الحسابات وكلمات المرور (للمدير فقط)
         */
        function openAuthSettingsModal() {
            if (!isAdmin()) {
                showToast('غير مصرح: إعدادات الحسابات لمدير النظام فقط');
                return;
            }

            document.getElementById('displayOfficerUsername').textContent = appState.authAccounts.officer.username;
            document.getElementById('newOfficerPassword').value = appState.authAccounts.officer.password;
            document.getElementById('editAdminUsername').value = appState.authAccounts.admin.username;
            document.getElementById('currentAdminPassword').value = '';
            document.getElementById('newAdminPassword').value = '';
            document.getElementById('confirmAdminPassword').value = '';

            document.getElementById('authModalAlert').classList.add('hidden');
            document.getElementById('authSettingsModal').classList.remove('hidden');
        }

        function closeAuthSettingsModal() {
            document.getElementById('authSettingsModal').classList.add('hidden');
        }

        function showAuthModalAlert(msg, isSuccess) {
            const alertEl = document.getElementById('authModalAlert');
            alertEl.textContent = msg;
            alertEl.className = isSuccess
                ? 'px-3.5 py-2.5 rounded-xl text-xs font-extrabold bg-emerald-50 border border-emerald-300 text-emerald-800'
                : 'px-3.5 py-2.5 rounded-xl text-xs font-extrabold bg-red-50 border border-red-300 text-red-800';
            alertEl.classList.remove('hidden');
        }

        /**
         * تحديث كلمة مرور حساب الزائر / الضابط المناوب
         */
        function updateOfficerCredentials(event) {
            event.preventDefault();
            if (!isAdmin()) return;

            const newPass = document.getElementById('newOfficerPassword').value.trim();
            if (!newPass || newPass.length < 3) {
                showAuthModalAlert('كلمة مرور حساب الزائر يجب ألا تقل عن 3 أحرف/أرقام', false);
                return;
            }

            appState.authAccounts.officer.password = newPass;
            saveAuthAccounts();
            showAuthModalAlert('تم تحديث كلمة مرور حساب الضابط المناوب (officer) بنجاح', true);
            showToast('تم حفظ كلمة مرور حساب الزائر');
        }

        /**
         * تحديث اسم مستخدم وكلمة مرور المدير
         */
        function updateAdminCredentials(event) {
            event.preventDefault();
            if (!isAdmin()) return;

            const newUsername = document.getElementById('editAdminUsername').value.trim();
            const currentPass = document.getElementById('currentAdminPassword').value;
            const newPass = document.getElementById('newAdminPassword').value;
            const confirmPass = document.getElementById('confirmAdminPassword').value;

            if (currentPass !== appState.authAccounts.admin.password) {
                showAuthModalAlert('كلمة المرور الحالية للمدير غير صحيحة', false);
                return;
            }

            if (!newUsername || newUsername.toLowerCase() === appState.authAccounts.officer.username.toLowerCase()) {
                showAuthModalAlert('اسم مستخدم المدير غير صالح أو يتعارض مع اسم حساب الزائر', false);
                return;
            }

            if (newPass.length < 4) {
                showAuthModalAlert('كلمة المرور الجديدة يجب ألا تقل عن 4 أحرف', false);
                return;
            }

            if (newPass !== confirmPass) {
                showAuthModalAlert('كلمة المرور الجديدة وتأكيدها غير متطابقين', false);
                return;
            }

            appState.authAccounts.admin.username = newUsername;
            appState.authAccounts.admin.password = newPass;
            saveAuthAccounts();

            appState.currentUser.username = newUsername;
            const serialized = JSON.stringify(appState.currentUser);
            sessionStorage.setItem(SESSION_STORAGE_KEY, serialized);
            if (localStorage.getItem(SESSION_STORAGE_KEY)) {
                localStorage.setItem(SESSION_STORAGE_KEY, serialized);
            }
            applyRolePermissionsUI();

            document.getElementById('currentAdminPassword').value = '';
            document.getElementById('newAdminPassword').value = '';
            document.getElementById('confirmAdminPassword').value = '';

            showAuthModalAlert('تم تحديث اسم المستخدم وكلمة المرور لحساب المدير بنجاح', true);
            showToast('تم تحديث بيانات المدير');
        }

        /**
         * استعادة الحسابات وكلمات المرور الافتراضية
         */
        function resetAuthDefaults() {
            if (!isAdmin()) return;
            appState.authAccounts = JSON.parse(JSON.stringify(DEFAULT_AUTH_ACCOUNTS));
            saveAuthAccounts();

            appState.currentUser.username = 'admin';
            const serialized = JSON.stringify(appState.currentUser);
            sessionStorage.setItem(SESSION_STORAGE_KEY, serialized);
            if (localStorage.getItem(SESSION_STORAGE_KEY)) {
                localStorage.setItem(SESSION_STORAGE_KEY, serialized);
            }
            applyRolePermissionsUI();

            document.getElementById('newOfficerPassword').value = DEFAULT_AUTH_ACCOUNTS.officer.password;
            document.getElementById('editAdminUsername').value = DEFAULT_AUTH_ACCOUNTS.admin.username;
            showAuthModalAlert('تمت استعادة كلمات المرور الافتراضية (officer / HR78 و admin / Admin@7878)', true);
            showToast('تمت استعادة الحسابات الافتراضية');
        }

        /**
         * رسم جميع أقسام المنظومة
         */
        function renderApp() {
            if (!appState.currentUser) return;
            updateStatistics();
            renderFormationLeaders();
            renderTeamsSection(appState.teams.filter(t => t.id >= 1 && t.id <= 4), 'formationOneTeamsContainer', 'formationOneSection');
            renderTeamsSection(appState.teams.filter(t => t.id >= 5 && t.id <= 8), 'formationTwoTeamsContainer', 'formationTwoSection');
        }

        /**
         * رسم بطاقتي قائد التشكيل الأول والثاني فوق بعضهما عمودياً
         */
        function renderFormationLeaders() {
            const container = document.getElementById('formationLeadersContainer');
            const section = document.getElementById('formationLeadersSection');
            if (!container || !section) return;

            const filteredLeaders = appState.formationLeaders.filter(matchesFilterAndSearch);

            if (appState.searchQuery.trim() !== '' && filteredLeaders.length === 0) {
                section.classList.add('hidden');
                return;
            }
            section.classList.remove('hidden');

            if (filteredLeaders.length === 0) {
                container.innerHTML = `
                    <div class="bg-white border border-slate-200 rounded-xl p-3 text-center text-xs font-bold text-slate-400">
                        لا يوجد قادة تشكيلات مطابقون للفلتر الحالي
                    </div>
                `;
                return;
            }

            const canEdit = isAdmin() && appState.editMode;

            container.innerHTML = filteredLeaders.map(formationLeader => {
                const fPresent = formationLeader.present;
                const fCardStyle = fPresent
                    ? 'bg-gradient-to-l from-red-700 to-red-600 border-red-800 text-white shadow-md shadow-red-600/25 ring-2 ring-red-400/50'
                    : 'bg-gradient-to-l from-purple-950 to-slate-900 hover:from-purple-900 hover:to-slate-800 border-purple-500/50 text-white shadow-sm';

                return `
                    <div onclick="toggleFormationLeaderPresence('${formationLeader.id}')" class="w-full rounded-xl border-2 p-3 transition-all duration-150 select-none flex items-center justify-between gap-3 ${canEdit ? 'cursor-default' : 'cursor-pointer active:scale-[0.99]'} ${fCardStyle}">
                        <div class="flex items-center gap-3 min-w-0">
                            <div class="${fPresent ? 'bg-white/20 text-white' : 'bg-purple-500/25 text-purple-300 border border-purple-400/30'} p-2 rounded-xl shrink-0">
                                <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="m2 4 3 12h14l3-12-6 7-4-7-4 7-6-7zm3 16h14"/></svg>
                            </div>
                            <div class="min-w-0">
                                <div class="flex flex-wrap items-center gap-2">
                                    <span class="bg-white/15 text-white px-2 py-0.5 rounded text-xs font-black">${escapeHtml(formationLeader.code)}</span>
                                    <span class="text-sm sm:text-base font-black tracking-tight">${escapeHtml(formationLeader.name || formationLeader.code)}</span>
                                    <span class="px-2 py-0.5 rounded-md text-[10px] font-extrabold inline-flex items-center gap-1 ${fPresent ? 'bg-red-950/70 text-white border border-red-300/40' : 'bg-purple-500/30 text-purple-200'}">
                                        ${fPresent ? '✓ متواجد بالمقر' : 'غير متواجد'}
                                    </span>
                                </div>
                                <p class="text-[11px] font-semibold truncate mt-0.5 ${fPresent ? 'text-red-100' : 'text-slate-300'}">
                                    ${fPresent ? 'تم تسجيل التواجد بمقر العمل' : 'اضغط لتسجيل التواجد بمقر العمل'}
                                </p>
                            </div>
                        </div>

                        <div class="flex items-center gap-2 shrink-0">
                            ${fPresent && formationLeader.checkInTime ? `
                                <span class="text-xs font-extrabold bg-black/25 px-2.5 py-1 rounded-lg text-red-100 flex items-center gap-1">
                                    <span>✓</span>
                                    ${formationLeader.checkInTime}
                                </span>
                            ` : ''}
                            ${canEdit ? `
                                <button type="button" onclick="event.stopPropagation(); openEditPersonModal('formation', null, '${formationLeader.id}')" class="p-2 rounded-lg bg-white text-slate-800 hover:bg-slate-100 shadow" title="تعديل بيانات قائد التشكيل">
                                    <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M17 3a2.85 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/></svg>
                                </button>
                            ` : ''}
                        </div>
                    </div>
                `;
            }).join('');
        }

        /**
         * رسم مجموعة من الفرق ضمن تشكيل معين
         */
        function renderTeamsSection(teamsList, containerId, sectionId) {
            const container = document.getElementById(containerId);
            const section = document.getElementById(sectionId);
            if (!container || !section) return;

            let visibleTeamsCount = 0;
            const canEdit = isAdmin() && appState.editMode;

            const html = teamsList.map(team => {
                const totalCount = team.members.length;
                const presentCount = team.members.filter(m => m.present).length;
                const teamLeader = team.members.find(m => m.role === 'leader');
                const isTeamLeaderPresent = teamLeader ? teamLeader.present : false;

                const filteredMembers = team.members.filter(matchesFilterAndSearch);

                if (appState.searchQuery.trim() !== '' && filteredMembers.length === 0) {
                    return '';
                }

                visibleTeamsCount++;

                return `
                    <div class="bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden flex flex-col">
                        <!-- رأس الفريق -->
                        <div class="bg-slate-800 text-white px-3.5 py-2.5 flex flex-wrap items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <span class="w-7 h-7 rounded-lg bg-slate-700 border border-slate-600 flex items-center justify-center font-black text-xs text-sky-400">
                                    ${team.id}
                                </span>
                                <div>
                                    <div class="flex items-center gap-2">
                                        <h3 class="font-extrabold text-sm sm:text-base leading-tight">${escapeHtml(team.name)}</h3>
                                        <span class="text-[10px] font-bold bg-slate-700 text-slate-300 px-2 py-0.5 rounded">
                                            ${totalCount} أفراد
                                        </span>
                                    </div>
                                    <div class="text-[11px] mt-0.5">
                                        <span class="${isTeamLeaderPresent ? 'text-red-400 font-extrabold' : 'text-slate-400 font-semibold'}">
                                            قائد الفريق (${teamLeader ? escapeHtml(teamLeader.code) : '-'}): ${isTeamLeaderPresent ? 'متواجد بالمقر' : 'غير متواجد'}
                                        </span>
                                    </div>
                                </div>
                            </div>

                            <div class="flex items-center gap-1.5">
                                <span class="px-2.5 py-0.5 rounded-full text-xs font-extrabold ${presentCount > 0 ? 'bg-red-600 text-white shadow-sm' : 'bg-slate-700 text-slate-300'}">
                                    ${presentCount} / ${totalCount} متواجد
                                </span>
                                ${canEdit ? `
                                    <button type="button" onclick="openAddPersonModal('team', ${team.id})" class="flex items-center gap-1 bg-sky-600 hover:bg-sky-500 text-white px-2 py-1 rounded-lg text-xs font-bold transition" title="إضافة فرد للفريق">
                                        <span>+ إضافة</span>
                                    </button>
                                ` : ''}
                            </div>
                        </div>

                        <!-- شبكة بطاقات أعضاء الفريق -->
                        <div class="p-3 grid grid-cols-3 gap-2 flex-1">
                            ${filteredMembers.length === 0 ? `
                                <div class="col-span-3 py-5 text-center text-xs font-bold text-slate-400">
                                    لا يوجد أعضاء مطابقون للفلتر الحالي داخل ${escapeHtml(team.name)}
                                </div>
                            ` : filteredMembers.map(member => {
                                const isPresent = member.present;
                                const role = member.role;

                                let cardStyle = '';
                                let badgeHtml = '';

                                if (isPresent) {
                                    cardStyle = 'bg-gradient-to-b from-red-600 to-red-700 border-red-800 text-white shadow-md shadow-red-600/25 ring-2 ring-red-400/50';
                                    if (role === 'leader') {
                                        badgeHtml = `<span class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded text-[10px] font-extrabold bg-amber-300 text-slate-950">✓ قائد فريق</span>`;
                                    } else if (role === 'officer') {
                                        badgeHtml = `<span class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded text-[10px] font-extrabold bg-red-950/70 text-amber-200 border border-amber-300/30">✓ ضابط</span>`;
                                    } else {
                                        badgeHtml = `<span class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded text-[10px] font-extrabold bg-red-950/70 text-teal-200 border border-teal-300/30">✓ معاون</span>`;
                                    }
                                } else {
                                    if (role === 'leader') {
                                        cardStyle = 'bg-sky-50/90 hover:bg-sky-100/80 border-sky-300 text-slate-900';
                                        badgeHtml = `<span class="inline-flex items-center gap-0.5 px-1.5 py-0.5 rounded text-[10px] font-extrabold bg-sky-600 text-white">★ قائد فريق</span>`;
                                    } else if (role === 'officer') {
                                        cardStyle = 'bg-amber-50/60 hover:bg-amber-100/60 border-amber-200 text-slate-800';
                                        badgeHtml = `<span class="px-1.5 py-0.5 rounded text-[10px] font-extrabold bg-amber-100 text-amber-900">ضابط</span>`;
                                    } else {
                                        cardStyle = 'bg-slate-50 hover:bg-teal-50/50 border-slate-200 text-slate-800';
                                        badgeHtml = `<span class="px-1.5 py-0.5 rounded text-[10px] font-extrabold bg-teal-100/80 text-teal-900">معاون</span>`;
                                    }
                                }

                                return `
                                    <div onclick="toggleMemberPresence(${team.id}, '${member.id}')" class="relative rounded-xl border-2 p-2 transition-all duration-150 select-none flex flex-col justify-between ${canEdit ? 'cursor-default' : 'cursor-pointer active:scale-95'} ${cardStyle}">
                                        <div class="flex items-center justify-between gap-1 min-h-[18px]">
                                            ${badgeHtml}
                                            ${isPresent && member.checkInTime ? `
                                                <span class="text-[9px] font-bold text-red-100">${member.checkInTime}</span>
                                            ` : ''}
                                        </div>

                                        <div class="text-center my-1">
                                            <span class="text-2xl sm:text-3xl font-black tracking-tight block leading-none">
                                                ${escapeHtml(member.code)}
                                            </span>
                                            ${member.name ? `
                                                <span class="text-[11px] font-bold block truncate mt-1 ${isPresent ? 'text-red-100' : 'text-slate-600'}">
                                                    ${escapeHtml(member.name)}
                                                </span>
                                            ` : ''}
                                        </div>

                                        ${canEdit ? `
                                            <div class="mt-1 pt-1 border-t ${isPresent ? 'border-red-500' : 'border-slate-200'} flex items-center justify-center gap-1.5">
                                                <button type="button" onclick="event.stopPropagation(); openEditPersonModal('team', ${team.id}, '${member.id}')" class="p-1 rounded bg-white text-slate-700 hover:bg-slate-100 border border-slate-300" title="تعديل">
                                                    <svg class="w-3 h-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M17 3a2.85 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5Z"/></svg>
                                                </button>
                                                <button type="button" onclick="event.stopPropagation(); deletePerson(${team.id}, '${member.id}')" class="p-1 rounded bg-white text-red-600 hover:bg-red-50 border border-red-200" title="حذف">
                                                    <svg class="w-3 h-3" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M3 6h18"/><path d="M19 6v14c0 1-1 2-2 2H7c-1 0-2-1-2-2V6"/><path d="M8 6V4c0-1 1-2 2-2h4c1 0 2 1 2 2v2"/></svg>
                                                </button>
                                            </div>
                                        ` : ''}
                                    </div>
                                `;
                            }).join('')}
                        </div>
                    </div>
                `;
            }).join('');

            if (appState.searchQuery.trim() !== '' && visibleTeamsCount === 0) {
                section.classList.add('hidden');
            } else {
                section.classList.remove('hidden');
                container.innerHTML = html;
            }
        }

        /**
         * فتح نافذة التأكيد (لتصفير الحضور أو استعادة التوزيع المعتمد)
         */
        function openConfirmModal(actionType) {
            if (actionType === 'factoryReset' && !isAdmin()) {
                showToast('غير مصرح: هذه العملية لمدير النظام فقط');
                return;
            }

            pendingConfirmAction = actionType;
            const titleEl = document.getElementById('confirmTitle');
            const msgEl = document.getElementById('confirmMessage');

            if (actionType === 'resetAttendance') {
                titleEl.textContent = 'تصفير حالة التواجد للجميع؟';
                msgEl.textContent = 'سيتم إلغاء تحديد الحضور عن قادة التشكيلات وقادة الفرق والضباط والمعاونين لبدء وردية جديدة.';
            } else if (actionType === 'factoryReset') {
                titleEl.textContent = 'استعادة التوزيع الافتراضي المعتمد؟';
                msgEl.textContent = 'سيتم إعادة ضبط قادة التشكيلات والفرق الثمانية بالأكواد والرتب المعتمدة (بما في ذلك الفريق الرابع 10 أفراد وضباط الفريق الخامس حتى 75).';
            }

            document.getElementById('confirmModal').classList.remove('hidden');
        }

        function closeConfirmModal() {
            document.getElementById('confirmModal').classList.add('hidden');
            pendingConfirmAction = null;
        }

        document.getElementById('confirmExecuteBtn').addEventListener('click', () => {
            if (pendingConfirmAction === 'resetAttendance') {
                appState.formationLeaders.forEach(f => { f.present = false; f.checkInTime = null; });
                appState.teams.forEach(t => t.members.forEach(m => { m.present = false; m.checkInTime = null; }));
                saveData();
                renderApp();
                showToast('تم تصفير الحضور للجميع ومزامنته');
            } else if (pendingConfirmAction === 'factoryReset' && isAdmin()) {
                const defaults = createDefaultData();
                appState.formationLeaders = defaults.formationLeaders;
                appState.teams = defaults.teams;
                saveData();
                renderApp();
                showToast('تمت استعادة التوزيع الافتراضي المعتمد ومزامنته');
            }
            closeConfirmModal();
        });

        /**
         * توليد ونسخ تقرير التمام اليومي المنسق لواتساب
         */
        function copyWhatsAppReport() {
            const now = new Date();
            const dateStr = now.toLocaleDateString('ar-EG', { weekday: 'long', year: 'numeric', month: 'numeric', day: 'numeric' });
            const timeStr = getCurrentTimeFormatted();

            const presentFormations = appState.formationLeaders.filter(f => f.present);
            let presentLeaders = [];
            let officersTotal = 0, officersPresent = 0;
            let assistantsTotal = 0, assistantsPresent = 0;

            appState.teams.forEach(t => {
                t.members.forEach(m => {
                    if (m.role === 'leader') {
                        if (m.present) presentLeaders.push({ code: m.code, name: m.name, teamName: t.name });
                    } else if (m.role === 'officer') {
                        officersTotal++;
                        if (m.present) officersPresent++;
                    } else {
                        assistantsTotal++;
                        if (m.present) assistantsPresent++;
                    }
                });
            });

            const grandPresent = presentFormations.length + presentLeaders.length + officersPresent + assistantsPresent;

            let report = `📋 *تمام التواجد بمقر العمل*\n`;
            report += `📅 التاريخ: ${dateStr}\n`;
            report += `⏰ التوقيت: ${timeStr}\n`;
            report += `━━━━━━━━━━━━━━━━━━\n`;
            report += `👑 *قادة التشكيلات المتواجدون (${presentFormations.length}/${appState.formationLeaders.length}):*\n`;
            report += presentFormations.length > 0
                ? presentFormations.map(f => `• ${f.name || f.code} (${f.code})`).join('\n') + '\n'
                : `• لا يوجد\n`;

            report += `\n⭐ *قادة الفرق المتواجدون (${presentLeaders.length}/${appState.teams.length}):*\n`;
            report += presentLeaders.length > 0
                ? presentLeaders.map(l => `• كود ${l.code}${l.name ? ` (${l.name})` : ''} - ${l.teamName}`).join('\n') + '\n'
                : `• لا يوجد\n`;

            report += `\n📊 *ملخص الأعداد بالمقر:*\n`;
            report += `• *إجمالي الضباط المتواجدين:* ${officersPresent} من ${officersTotal}\n`;
            report += `• *إجمالي المعاونين المتواجدين:* ${assistantsPresent} من ${assistantsTotal}\n`;
            report += `🔴 *الإجمالي العام المتواجد بالمقر: ${grandPresent}*\n`;
            report += `━━━━━━━━━━━━━━━━━━\n`;

            const appendFormationTeamsReport = (title, teamsSubset) => {
                report += `\n🛡️ *${title}:*\n`;
                teamsSubset.forEach(team => {
                    const teamPresent = team.members.filter(m => m.present);
                    const leader = team.members.find(m => m.role === 'leader');
                    const leaderTxt = leader && leader.present ? `✅ القائد (${leader.code})` : `❌ القائد (${leader ? leader.code : '-'})`;

                    const presentOfficersCodes = teamPresent
                        .filter(m => m.role === 'officer')
                        .map(m => m.name ? `${m.code}(${m.name})` : m.code);

                    const presentAssistantsCodes = teamPresent
                        .filter(m => m.role === 'assistant')
                        .map(m => m.name ? `${m.code}(${m.name})` : m.code);

                    report += `▪️ *${team.name}* [${teamPresent.length}/${team.members.length}]: ${leaderTxt}`;
                    if (presentOfficersCodes.length > 0) {
                        report += ` | ضباط: ${presentOfficersCodes.join(' - ')}`;
                    }
                    if (presentAssistantsCodes.length > 0) {
                        report += ` | معاونين: ${presentAssistantsCodes.join(' - ')}`;
                    }
                    report += `\n`;
                });
            };

            appendFormationTeamsReport('التشكيل الأول (الفرق 1 - 4)', appState.teams.filter(t => t.id >= 1 && t.id <= 4));
            appendFormationTeamsReport('التشكيل الثاني (الفرق 5 - 8)', appState.teams.filter(t => t.id >= 5 && t.id <= 8));

            const textArea = document.createElement('textarea');
            textArea.value = report;
            textArea.style.position = 'fixed';
            textArea.style.left = '-9999px';
            document.body.appendChild(textArea);
            textArea.select();
            try {
                document.execCommand('copy');
                showToast('تم نسخ تقرير التمام بنجاح! جاهز للصق في واتساب');
            } catch (err) {
                showToast('تعذر النسخ التلقائي');
            }
            document.body.removeChild(textArea);
        }

        let toastTimeout;
        function showToast(message) {
            const toast = document.getElementById('toastNotification');
            const msgEl = document.getElementById('toastMessage');
            msgEl.textContent = message;
            toast.classList.remove('hidden');
            toast.classList.add('flex');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('hidden');
                toast.classList.remove('flex');
            }, 3000);
        }

        function escapeHtml(str) {
            if (!str) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        // مستمعات تغيير حالة الشبكة لإعادة المزامنة تلقائياً
        window.addEventListener('online', () => {
            updateSyncStatusUI('syncing');
            if (appState.sync.pendingPush) {
                pushDataToRtdb();
            } else {
                pullDataFromRtdb();
            }
        });

        window.addEventListener('offline', () => {
            updateSyncStatusUI('offline');
        });

        // تهيئة المنظومة عند تحميل الصفحة
        window.addEventListener('DOMContentLoaded', () => {
            updateHeaderDate();
            loadAuthAccounts();
            loadData();
            restoreSession();
            startRealtimeSyncLoop();
        });
    </script>
</body>
</html>

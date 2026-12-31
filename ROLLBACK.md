# نقاط الرجوع — KARNI

كل إصدار هو commit ثابت على `main` برقمه (`vNN`) وهذا الجدول يحفظ رمز كل نقطة. (لا يمكن دفع الوسوم من هذه البيئة، فالرمز هو نقطة الرجوع.)

## الرجوع لنسخة سابقة (آمن، يحتفظ بالسجل)
```
git pull
git revert --no-edit <رمز_النسخة_السليمة>..HEAD   # يلغي كل ما بعدها
git push origin main
```
إلغاء تعديل واحد فقط: `git revert <رمز_التعديل>`.
معاينة نسخة قديمة دون تغيير شيء: `git checkout <رمز>` ثم `git checkout main` للعودة.

## الجدول
| الإصدار | الرمز | التاريخ | الوصف |
|---|---|---|---|
| v119 | `2a8a5d5` | 2026-12-31 | release notes |
| v118 | `ef0464b` | 2026-12-31 | fix silent failure confirming edited credit sales invoice |
| v117 | `5988c2e` | 2026-12-28 | sales invoices in sales screen, invoice picker by month/date, special price in purchases, send slip content |
| v116 | `2779ccf` | 2026-12-19 | compact debt selector |
| v115 | `fd19e99` | 2026-12-19 | external debts rename + not-counted option in daily close |
| v114 | `9d08450` | 2026-12-19 | badge auto-enroll on user's device, own badge read from own account |
| v113 | `7e9128f` | 2026-12-18 | widget ID shows barcode in-widget for 5s |
| v112 | `ddeb1b0` | 2026-12-17 | fixed sales screen on desktop |
| v111 | `86737db` | 2026-12-16 | mobile suggestion popup clamp + full-width product name |
| v110 | `9d3c855` | 2026-12-16 | special price UI tweaks |
| v109 | `8620ce5` | 2026-12-16 | special price (product + customer toggle + sales), slip code field with tip |
| v108 | `fceea96` | 2026-12-16 | invoice previous balance computed chronologically (not including later transactions) |
| v107 | `05bd492` | 2026-12-10 | sales total card, product info on desktop, new product button, slip content layout |
| v106 | `35eb170` | 2026-12-09 | opening balance in account card |
| v106 | `3977fe1` | 2026-12-09 | newest transaction first, animated hamburger (Uiverse, credited) |
| v106 | `f1642b2` | 2026-12-09 | slip customer share field counted in total |
| v106 | `3c74ca0` | 2026-12-09 | edit invoice in sales page, full names, bigger qty/price, unit box, slip customer field |
| v105 | `9cf01b2` | 2026-12-05 | detail menu fix, bell in header, reports bar swap, widget ID button, summaries removed |
| v104 | `9cfe4f9` | 2026-12-05 | أرشفة المعاملات عند تصفير الرصيد، قائمة ☰ في صفحة الحساب، نافذة المنتج في نقطة البيع، العدسة الأساسية، تبديل أزرار الدفع |
| v103 | `4a0d994` | 2026-12-05 | ملصق الباركود — باركود أقصر، اسم أوضح، سعر أبرز |
| v102 | `713663e` | 2026-12-05 | تصميم جديد لملصق الباركود |
| v101 | `3be4cd1` | 2026-12-03 | حركة السلع (أسطر مدمجة)، استعادة موضع القائمة، فرز الأقل دَيناً، إغلاق اليوم مدمج للهاتف |
| v100 | `dc2b8c3` | 2026-12-03 | تحسينات حركة السلع + تصنيف المنتجات + فرز الزبائن |
| v99 | `3a9d325` | 2026-12-02 | حركة السلع — وصل تسليم + محتوى الوصل (مطابقة، مراجعة، مصادقة وتحويل لفاتورة مشتريات) |
| v98 | `3e2921d` | 2026-12-01 | send window print button + alternative share, voucher save via imgSaveOut, native WhatsApp URI grant |
| v97 | `5990b81` | 2026-12-01 | customer debt permission + limit warnings |
| v96 | `c1c256b` | 2026-12-01 | in-page camera (getUserMedia) for arrival photos to avoid app kill |
| v95 | `25ad525` | 2026-12-01 | fix app restart with many photos (memory), light thumbnails, photo draft, backups skip photos |
| v94 | `c576b2a` | 2026-12-01 | sharper arrival photos (960px, ~56KB each, budget 720KB) |
| v93 | `a34433c` | 2026-12-01 | compact top bars, invoice view actions in menu |
| v92 | `82d42d8` | 2026-12-01 | payment dialog wording, warning beside stock, custom product suggest list with wheel scroll |
| v91 | `08f2185` | 2026-12-01 | invoice price type, paid amount, payment dialog on save, per-item note, smaller fields |
| v90 | `acfdf0a` | 2026-12-01 | WebP 480px photos with total space budget |
| v89 | `465884a` | 2026-12-01 | photo limit 10, 28KB each |
| v88 | `00a9609` | 2026-12-01 | remove photo hint sentence |
| v87 | `a545215` | 2026-12-01 | temporary compressed line photos in arrival invoice, max 6, auto-delete on entry |

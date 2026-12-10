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
| v86 | `017a7c5` | 2026-12-01 | reports print button beside dates, customers report |
| v85 | `a2694bd` | 2026-12-01 | full-coverage backups (settings, notes, activity, team, extra Excel sheets), reports layout tweaks, warehouse tab rename and invoice sending for workers |
| v84 | `636bc0c` | 2026-11-30 | phone font size option; warehouse can edit/cancel orders |
| v83 | `7182421` | 2026-11-29 | pricing-list share sends direct link to pending products; compact home chips; remove profit summary card |
| v82 | `aa46090` | 2026-11-28 | confirm dialogs and toasts always above windows |
| v81 | `3a6ae3f` | 2026-11-28 | smooth animations (buttons, dialogs, menus, screens, rows) with on/off switch |
| v80 | `d3cf6c6` | 2026-11-28 | update button inside settings tabs |
| v79 | `95b13e3` | 2026-11-28 | desktop header update button opens full update window |
| v78 | `4d1c440` | 2026-11-28 | reports section menu, compact range buttons, lock background scroll under dialogs |
| v77 | `61c49f3` | 2026-11-28 | full-screen update window, tidy local backup list, remove settings updates card |
| v76 | `96351fc` | 2026-11-28 | person card balance back to side; centered only when collapsed |
| v75 | `51a49c1` | 2026-11-28 | phone side drawer, POS product sheet + camera, warnings settings, encrypted local backups, goods-transport expense |
| v74 | `b76044e` | 2026-11-28 | mobile invoice card layout, readable autocomplete |
| v73 | `24673e5` | 2026-11-28 | mobile tx layout, invoice button in tx modal, day modal colors |
| v72 | `18a91c5` | 2026-11-28 | invoice window from debt tx, centered balance, day-close modal, shop/truck slider |
| v71 | `5e5883c` | 2026-11-28 | home card order, calendar button, currency side, product movement cards, activity search |
| v70 | `1ba8340` | 2026-11-27 | product movement report |
| v69 | `2d37b96` | 2026-11-25 | restore empty sw.js (offline mode) |
| v68 | `3f1d71b` | 2026-11-25 | move updates card to data tab |
| v67 | `cb37df1` | 2026-11-25 | no not-prepared warning for delivered orders |
| v66 | `e685eeb` | 2026-11-25 | confirm-to-invoice after delivery |
| v65 | `835ac73` | 2026-11-25 | delivered note card, note font size |
| v64 | `6a062db` | 2026-11-25 | notification read button, bold KARNI, delivered orders tab, order card tweaks |
| v63 | `37389ab` | 2026-11-24 | order delivery, notifications (bell + settings), person card & order card tweaks, hide header on phone Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v62 | `1391cf0` | 2026-11-24 | person card collapses to a sticky one-row bar on scroll Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v61 | `6cfeb42` | 2026-11-24 | warehouse dot - ready orders notify once, cleared when orders tab opened Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v60 | `1e3e2d4` | 2026-11-24 | proposed firestore.rules + SECURITY.md; profile-less account rejected when rules deny Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v59 | `80f01b9` | 2026-11-23 | separate eye toggles for customers and suppliers Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v58 | `9e55d5b` | 2026-11-23 | settings regroup (updates card, currency in print), activity log to reports, bolder centered date Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v57 | `876c369` | 2026-11-23 | POS cart fixed buttons, invoice/expenses/close-day layout changes Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v56 | `348e935` | 2026-11-23 | fix modal z-index (shelf bar overlapping add-shelf modal) Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v55 | `d264f9b` | 2026-11-22 | honest image save on phone (share / viewer / native saveFile hook) Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v54 | `0139a9b` | 2026-11-22 | login screen shows badge field only, toggle for password login Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v53 | `51233d0` | 2026-11-22 | per-card print/save button; fix image save on phone Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com> Claude-Session: https://claude.ai/code/session_012NjQCB33Hp8PCX9rgFSBMp |
| v52 | `3546476` | 2026-11-22 | badge cards 85x55mm, larger barcode, name+role only |
| v51 | `711279f` | 2026-11-22 | barcode badge login per user (replaces attendance scan) |
| v50 | `b94fec7` | 2026-11-21 | remove signup; barcode attendance in reports; 30-day trash in reset |
| v49 | `e589ce8` | 2026-11-21 | movement card bigger numbers, fix date |
| v48 | `fa765d5` | 2026-11-21 | send transaction as detail / voucher / movement (old & new balance) |
| v47 | `6e16dd3` | 2026-11-21 | bigger centered numbers, print/save-as-image report, products ☰ menu, add-warehouse beside count, invoices stats trimmed |
| v46 | `e6cda68` | 2026-11-20 | day close - opt-in approval of invoice cash sales |
| v45 | `a7f55c3` | 2026-11-20 | sidebar notification as red dot instead of number |
| v44 | `6d3c63b` | 2026-11-19 | compact cards on warehouses page (Windows) |
| v43 | `ad8e8a7` | 2026-11-19 | compact product cards on Windows (more columns) |
| v42 | `7b20b5d` | 2026-11-18 | opaque modals in studio theme; rename/delete shelf |
| v41 | `2b94616` | 2026-11-18 | shelf filter select + add-shelf modal (registry on warehouse doc) |
| v40 | `af013ae` | 2026-11-18 | inventory counting by storekeeper with manager approval, delta-based corrections |
| v39 | `d7e44cc` | 2026-11-18 | warehouse hub renamed, tabs, shelves feature, storekeeper landing |
| v38 | `276e00b` | 2026-11-18 | delete user option |
| v37 | `2b0df30` | 2026-11-18 | fix update button hanging (backup beforeunload guard blocked reload) |
| v36 | `d0407ac` | 2026-11-18 | warehouse transfers for storekeeper with log and undo, delta-based stock moves |
| v35 | `ffdddae` | 2026-11-18 | customer orders go to storekeeper for preparation with storage location |
| v34 | `f048054` | 2026-11-17 | report days table removed, clearer handover arrow, reset card centered |
| v33 | `a7e1cac` | 2026-11-17 | storekeeper role and goods receiving/matching flow |
| v32 | `57cf763` | 2026-11-17 | fix stale-device sync overwrite (stock increments, tx diffs), perms modal z-index, UI tweaks |
| v31 | `8ac355b` | 2026-11-17 | reorder expense/income form |
| v30 | `c46f1d6` | 2026-11-17 | truck account tick, download button, direct WhatsApp, update fix |

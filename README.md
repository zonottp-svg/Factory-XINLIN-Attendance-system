# ប្រព័ន្ធចុះវត្តមានរោងចក្រ Xinlin / Xinlin Factory Attendance System

ប្រព័ន្ធចុះវត្តមានបុគ្គលិករោងចក្រ ជាភាសាខ្មែរ៖ ស្កេន QR + ថតរូប Selfie + GPS,
ផ្ទាំងគ្រប់គ្រង HR/ប្រាក់ខែ/ប.ស.ស (NSSF) និងនាំចេញ Excel។

## ឯកសារ / Files

| File | មុខងារ / Purpose |
| --- | --- |
| `index.html` | ទំព័រកម្មករស្កេនវត្តមាន៖ វាយអត្តលេខ + PIN, ស្កេន QR ច្រកទ្វារ, ថត Selfie និងយក GPS (ទាំងពីរនេះបង្ខំ — បើបរាជ័យ មិនកត់ត្រាវត្តមានទេ) |
| `supervisor.html` | ទំព័រប្រធានក្រុម (Line Leader) ថតរូបចុះវត្តមានឱ្យកម្មករគ្មានទូរស័ព្ទ |
| `admin.html` | ផ្ទាំងគ្រប់គ្រង HR៖ វត្តមានប្រចាំថ្ងៃ, បញ្ជីបុគ្គលិក, ប្រវត្តិម្នាក់ៗ, បូកសរុបប្រចាំខែ, ប្រាក់ខែ & ប.ស.ស, ថ្ងៃបុណ្យ, import/export Excel |
| `qr.html` | បង្កើត/ព្រីនស្លាក QR Code ច្រកទ្វារសម្រាប់បិទនៅរោងចក្រ |

## Backend

Backend ជា **Google Apps Script** ភ្ជាប់ Google Sheets ជា database។
**Code backend (Apps Script) មិននៅក្នុង repo នេះទេ** — file ទាំង 4 ខាងលើជា
frontend សុទ្ធសាធ ហៅទៅ Web App URL របស់ Apps Script (`SCRIPT_URL` ក្នុង file នីមួយៗ)។
បើប្តូរ Apps Script deployment ត្រូវដូរ `SCRIPT_URL` ក្នុង file ទាំង 4 ឱ្យដូចគ្នា។
គួររក្សាទុក code Apps Script ក្នុង repo នេះដែរ (ឧ. `apps-script/Code.gs`)
ដើម្បីកុំឱ្យបាត់ និងពិនិត្យបាន។

## ចំណាំសុវត្ថិភាព / Security notes

- **ដូរលេខកូដ QR សម្ងាត់**៖ កុំប្រើកូដចាស់ដែលអ្នកដទៃដឹង ឬធ្លាប់ចែករំលែក។
  ដាក់កូដសម្ងាត់ថ្មីក្នុង Apps Script រួចវាយកូដដដែលក្នុង `qr.html` ដើម្បីព្រីនស្លាកថ្មី។
  កុំថតរូប QR ផ្ញើចែករំលែក — អ្នកមានរូប QR អាចស្កេនចុះវត្តមានពីចម្ងាយបាន។
- **PIN កម្មករ**៖ កុំប្រើ PIN ងាយទាយដូចលេខបន្តបន្ទាប់ ឬលេខដដែលៗ។
  Import Excel ដែលគ្មាន PIN នឹងត្រូវរំលង (ប្រព័ន្ធមិនដាក់ PIN លំនាំដើមជំនួសទេ)។
- PIN កម្មករមិនត្រូវបានរក្សាទុកលើទូរស័ព្ទ និងមិនមានក្នុង Excel export ទេ។
- Admin login ត្រូវផ្ទៀងផ្ទាត់ជាមួយ server មុនបង្ហាញផ្ទាំងគ្រប់គ្រង។
- ផ្នែកដែលនៅត្រូវកែក្នុង backend (Apps Script): ពិនិត្យ GPS/selfie/qrText នៅ server,
  កំណត់ចំនួនដងសាកទាយ PIN/password (rate limit), និងរក្សា PIN/password
  ជា hash មិនមែនអក្សរធម្មតា។

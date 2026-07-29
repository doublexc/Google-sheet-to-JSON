
```markdown
# Google Sheets to JSON API (Google Apps Script)

สคริปต์ **Google Apps Script** สำหรับแปลงข้อมูลใน Google Sheets ให้กลายเป็น **JSON API** เพื่อให้นำไปดึงใช้งานต่อในเกม (เช่น Godot, Unity) หรือแอปพลิเคชันต่าง ๆ ได้อย่างสะดวกและรวดเร็ว

---

## 🌟 คุณสมบัติ (Features)

* แปลงข้อมูลทุกแถวและทุกคอลัมน์ให้อยู่ในรูปแบบ **Array of JSON Objects** อัตโนมัติ
* ใช้หัวตาราง (Header) ในแถวแรก (`Row 1`) เป็น Key สำหรับ JSON
* ข้ามแถวที่เป็นค่าว่าง (`Empty Rows`) ให้อัตโนมัติ เพื่อป้องกันข้อมูลขยะ
* ส่งคืนข้อมูลในรูปแบบ `application/json` พร้อมจัดรูปแบบให้ อ่านง่าย (`pretty-printed`)

---

## 🚀 วิธีการใช้งาน (Step-by-Step Setup)

### 1. วางโค้ดใน Google Sheets

1. เปิด Google Sheets ที่มีข้อมูลของคุณ
2. ไปที่เมนู **ส่วนขยาย (Extensions)** $\rightarrow$ **Apps Script**
3. ลบโค้ดเก่าออก แล้ววางโค้ดชุดนี้ลงไป:

```javascript
function doGet() {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = sheet.getDataRange().getValues();
  var headers = data[0];
  var jsonArray = [];

  for (var i = 1; i < data.length; i++) {
    var row = data[i];
    // มองข้ามแถวที่ไม่มีข้อมูล
    if (row.join("").trim() === "") continue; 
    
    var obj = {};
    for (var j = 0; j < headers.length; j++) {
      obj[headers[j]] = row[j];
    }
    jsonArray.push(obj);
  }

  return ContentService.createTextOutput(JSON.stringify(jsonArray, null, 2))
    .setMimeType(ContentService.MimeType.JSON);
}

```

4. กด **บันทึกโครงการ (Save project)** 💾

---

### 2. นำไปใช้จริงเพื่อเอา API URL (Deploying as Web App)

1. กดปุ่ม **นำไปใช้จริง (Deploy)** มุมขวาบน $\rightarrow$ เลือก **การนำไปใช้จริงใหม่ (New deployment)**
2. คลิกไอคอนรูปเฟือง ⚙️ เลือกประเภทเป็น **เว็บแอป (Web app)**
3. ตั้งค่าการเข้าถึงดังนี้:
* **Execute as:** `Me (เจ้าของบัญชี)`
* **Who has access:** `Anyone (ทุกคน)` *(สำคัญมาก เพื่อให้เกม/แอปภายนอกดึงข้อมูลได้)*


4. กด **นำไปใช้จริง (Deploy)** และอนุมัติสิทธิ์ (Grant Access) หากระบบร้องขอ
5. คัดลอก **Web App URL** เพื่อนำไปใช้อ่านข้อมูลในแอปพลิเคชันของคุณ

---

## 📄 ตัวอย่างรูปแบบข้อมูล (Data Format)

### Input (ตารางใน Google Sheets)

| DigimonID | Name | Stage | Attribute | Type |
| --- | --- | --- | --- | --- |
| 1 | Botamon | Baby | Free | Slime |
| 2 | Punimon | Baby | Free | Slime |

---

### Output (JSON)

```json
[
  {
    "DigimonID": 1,
    "Name": "Botamon",
    "Stage": "Baby",
    "Attribute": "Free",
    "Type": "Slime"
  },
  {
    "DigimonID": 2,
    "Name": "Punimon",
    "Stage": "Baby",
    "Attribute": "Free",
    "Type": "Slime"
  }
]

```

---

## 🛠️ ตัวอย่างการนำไปใช้ใน Godot Engine (GDScript)

```gdscript
extends Node

const API_URL = "YOUR_WEB_APP_URL_HERE"

func _ready():
    var http_request = HTTPRequest.new()
    add_child(http_request)
    http_request.request_completed.connect(_on_request_completed)
    http_request.request(API_URL)

func _on_request_completed(result, response_code, headers, body):
    if response_code == 200:
        var json = JSON.new()
        var error = json.parse(body.get_string_from_utf8())
        if error == OK:
            var data = json.data
            print("Loaded Digimon Count: ", data.size())
            print("First Digimon Name: ", data[0]["Name"])

```

```

---

<FollowUp label="อยากให้เพิ่มส่วนสคริปต์แปลงชนิดข้อมูล (เช่น แปลง String เป็น Number อัตโนมัติ) ใน Apps Script ด้วยไหมคะ?" query="ปรับปรุง Google Apps Script ให้แปลงข้อมูลตัวเลข (Number) ใน Google Sheets เป็น Type Number ใน JSON อัตโนมัติ"/>

```

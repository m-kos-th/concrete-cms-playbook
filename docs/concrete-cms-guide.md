# คู่มือพัฒนาเว็บไซต์ Concrete CMS

อัปเดตล่าสุด: 23 ธ.ค. 2026

## ภาพรวมก่อนเริ่ม

ทำตาม 6 ขั้นตามลำดับ จะได้เว็บบน development ที่พร้อมเขียนโค้ด แล้วเขียนตามมาตรฐานท้ายคู่มือ

| สภาพแวดล้อม | ใช้อะไร | ใครเข้าได้ |
| --- | --- | --- |
| Development | RunCloud | ทีม developer |
| Production | WHM | Team Lead Agency เท่านั้น |

คู่มือใช้โปรเจกต์ `kpmn` เป็นตัวอย่าง ให้เปลี่ยนเป็นชื่อโปรเจกต์ของตัวเอง

| สิ่งที่สร้าง | รูปแบบชื่อ | ตัวอย่าง |
| --- | --- | --- |
| System User | ชื่อโปรเจกต์ | `kpmn` |
| Web Application | ชื่อโปรเจกต์ | `kpmn` |
| Database user | ชื่อโปรเจกต์ + `dbu` | `kpmndbu` |
| Database name | ชื่อโปรเจกต์ + `db` | `kpmndb` |
| Subdomain | ชื่อโปรเจกต์.kos.co.th | `kpmn.kos.co.th` |

**ห้ามใส่รหัสผ่านหรือ private key ลงในเอกสาร, Git หรือแชตกับ AI**

## ขั้นที่ 1: เตรียม server บน RunCloud

### 1.1 สร้าง System User (ทำก่อนอย่างอื่น)

1. ไปที่ **System User > Add New System User**
2. ตั้งชื่อตามโปรเจกต์ เช่น `kpmn`
3. เก็บ user และรหัสผ่านไว้ใช้ login เข้า server ผ่าน SFTP

### 1.2 สร้าง Web App

1. ไปที่ **Deploy New Web App** แล้วเลือก **Empty Web App**
2. **Web Application Name:** ชื่อโปรเจกต์
3. **User (Owner of this Web Application):** เลือก user จากข้อ 1.1
4. **Basic Settings and Stack > Public Path:** ใส่ชื่อโปรเจกต์
5. **Stack Mode:** เลือก **Development**

### 1.3 สร้าง Database

ต้องมีทุกโปรเจกต์ ทั้ง Concrete CMS และ WordPress

1. ไปที่ **Database > Add New Database**
2. **Database username:** ชื่อโปรเจกต์ + `dbu` เช่น `kpmndbu`
3. **Database name:** ชื่อโปรเจกต์ + `db` เช่น `kpmndb`

### 1.4 เพิ่มเวลาประมวลผลของ server

การติดตั้ง Concrete CMS ใช้เวลานาน ให้ไปที่ **PHP Settings** แล้วตั้งค่า

| ค่า | ตั้งเป็น |
| --- | --- |
| `max_execution_time` | 600 |
| `max_input_time` | 600 |

## ขั้นที่ 2: สร้าง subdomain และเปิด HTTPS

### 2.1 สร้าง subdomain ที่ Cloudflare

1. ไปที่ **kos.co.th > DNS > Records > Add Record**
2. ตั้งชื่อตามโปรเจกต์ เช่น `kpmn`
3. ใส่ IPv4 address ที่แสดงใน RunCloud เช่น `45.91.xxx.x`

### 2.2 บังคับใช้ HTTPS

1. ใน RunCloud ไปที่ **Web Application** แล้วเลือกโปรเจกต์ เช่น `kpmn.kos.co.th`
2. ไปที่ **Settings > SSL/TLS**
3. เลื่อนลงไปที่ **HTTP to HTTPS Redirection**
4. เลือก **Server Side HTTPS Redirection**

## ขั้นที่ 3: ติดตั้ง Concrete CMS

1. ดาวน์โหลด Concrete CMS เวอร์ชันล่าสุดจาก [concretecms.org/download](https://www.concretecms.org/download)
2. อัปโหลดไฟล์ผ่าน **File Manager** ของ RunCloud หรือผ่าน FTP ก็ได้
3. แตกไฟล์บน server
4. ตรวจว่ามีโฟลเดอร์ `application`, `concrete`, `packages`, `updates` ฯลฯ อยู่ในพื้นที่เว็บ
5. เปิดหน้าเว็บ แล้วติดตั้งด้วย database จากข้อ 1.3

**เข้า server ผ่าน SSH (ทางเลือก):** `ssh kpmn@45.91.xxx.x` ถ้าเข้าไม่ได้ ให้ส่ง **public key** (ไฟล์ `.pub`) ให้ DevOps เพื่อขออนุญาตเครื่องของเรา ห้ามส่ง private key

## ขั้นที่ 4: เชื่อมต่อ server ด้วย SFTP

แนะนำ **VS Code SFTP** เพราะสะดวกตอน develop ส่วน FileZilla ใช้เสริมตอนอัปโหลดหรือดาวน์โหลดไฟล์ได้ตามถนัด

1. ใน VS Code ติดตั้ง extension ชื่อ **SFTP** โดย **Natizyskunk**
2. ปิดแล้วเปิด VS Code ใหม่หนึ่งรอบ
3. สร้างโฟลเดอร์งานในเครื่อง เช่น `kpmn` แล้วลากเข้า VS Code
4. กด **Command + Shift + P** แล้วสร้างไฟล์ config ของ SFTP
5. ใส่ค่าตามตัวอย่าง โดยเปลี่ยนชื่อโปรเจกต์ IP และรหัสผ่าน

```json
{
  "name": "kpmn.kos.co.th",
  "protocol": "sftp",
  "host": "45.91.xxx.x",
  "port": 22,
  "username": "kpmn",
  "password": "<รหัสผ่านของ System User>",
  "remotePath": "/home/kpmn/webapps/kpmn/",
  "uploadOnSave": true,
  "ignore": ["developer", ".vscode", ".DS_Store", ".gitignore", ".git", "node_modules", "package-lock.json", "package.json", "README.md"]
}
```

ไฟล์นี้มีรหัสผ่าน ให้ใส่ `.vscode/` ใน `.gitignore` ก่อน commit

## ขั้นที่ 5: ตั้งค่าหลังบ้านก่อนพัฒนา

| ตั้งค่า | ไปที่ | ทำอย่างไร |
| --- | --- | --- |
| URL | `/index.php/dashboard/system/seo/urls` | ติ๊ก **Remove index.php from URLs** |
| Cache | `/index.php/dashboard/system/optimization/cache` | ใน **Cache & Speed Settings** เลือก **Off** ทั้งหมด |

## ขั้นที่ 6: ลง theme และ package

### 6.1 อัปโหลดไฟล์

1. ใน VS Code สร้างโฟลเดอร์ `application/themes`
2. วางโฟลเดอร์ `kos` ใน `application/themes` แล้วอัปโหลดขึ้น server
3. อัปโหลด `application/controllers/page_types/page_global.php` (ใช้ใน `function.php` เรื่องภาษา)
4. อัปโหลด `packages/block_designer`
5. อัปโหลด `packages/block_designer_pro`

### 6.2 ติดตั้ง (หลังอัปโหลดครบ)

1. **Theme ก่อน:** ไปที่ `/index.php/dashboard/pages/themes` กด **Install** แล้วกด **Activate**
2. **Package:** ไปที่ `/index.php/dashboard/extend/install` กด **Install** ทั้งสองตัว

ถ้าไม่มี error ก็พร้อมเขียนโค้ด

## มาตรฐานการเขียนโค้ด

### เริ่มจากดู design

- ลิสต์หน้าทั้งหมดตาม menu เช่น Home, About, Contact แล้วสร้างหน้าตามนั้น (บางหน้ามี child page เช่น News)
- หา base color และ base font แล้วเขียนไว้ใน `_variable.scss` และ `_font.scss`

### ไฟล์ของแต่ละหน้า (ตัวอย่างหน้า Home)

| ไฟล์ | หน้าที่ |
| --- | --- |
| `home.php` | template ของหน้า |
| `application/themes/kos/assets/scss/home.scss` | SCSS ที่เราเขียน ตั้งชื่อตามหน้า |
| `application/themes/kos/assets/css/home.css` | ได้จากการ watch ไม่ต้องแก้เอง |
| `home.js` | JavaScript ที่ใช้เฉพาะหน้านี้ |
| `view.js` ใน block | JavaScript ของ block นั้น |

**JavaScript วางที่ไหน:** ถ้าเป็นของ block ให้ใส่ใน `view.js` ของ block เพื่อให้นำไปใช้หน้าอื่นแล้วยังทำงาน ถ้าใช้หน้าเดียวและไม่เกี่ยวกับ block ให้ใส่ใน `home.js`

### คำสั่ง watch SCSS

รันในโฟลเดอร์ `assets`

```bash
sass --no-source-map --watch scss:css --style compressed
```

### Font

แปลงเป็น `woff` และ `woff2` เสมอเพื่อให้ไฟล์เล็ก ไม่แนะนำ `ttf`

### SVG

ไม่แนะนำให้ export เป็นไฟล์รูป เช่น `logo.svg` ให้ทำดังนี้

1. copy โค้ด SVG
2. บันทึกเป็นไฟล์ PHP เช่น `themes/kos/element/svg/logo_white.php` หรือ `logo_dark.php`
3. เรียกใช้ด้วย `include`

## หัวข้อที่รอเติม

- [ ] ตัวเลือกตอนติดตั้ง: empty site, ภาษา default, time zone
- [ ] page type, attribute และการสร้าง block
- [ ] Bootstrap (`container`, `row`, `col-*`) และ semantic HTML
- [ ] การแยกโฟลเดอร์ upload ตามหน้า, ชื่อรูป, ขนาด, `alt`
- [ ] SEO, schema, robots.txt, SMTP, page speed
- [ ] package `kos_cookie_consent`
- [ ] การย้ายขึ้น production (รวมการเปิด cache กลับ)
- [ ] แนวทางการใช้ AI

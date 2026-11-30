<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Logical Access Control Systems | Int'l Computer Security Day</title>
<style>
  body { font-family: system-ui, "Noto Sans Thai", sans-serif; max-width: 760px; margin: 2rem auto; padding: 0 1rem; line-height: 1.7; color: #222; }
  h1 { margin-bottom: 0.2rem; }
  .sub { color: #666; margin-top: 0; }
  h2 { margin-top: 2rem; border-bottom: 2px solid #ddd; padding-bottom: 0.3rem; }
  blockquote { margin: 1rem 0; padding: 0.6rem 1rem; background: #f4f6f8; border-left: 4px solid #3b6ea5; }
  .src { font-size: 0.9rem; color: #555; }
  .todo { background: #fff3cd; padding: 0.1rem 0.3rem; }
</style>
</head>
<body>

<h1>Logical Access Control Systems</h1>
<p class="sub">International Computer Security Day | ชื่อ: <span class="todo">[พีรณัฐ ทองก้อน 67330200278]</span></p>

<h2>1. Keyword</h2>
<p><strong>Logical access control systems</strong> (ระบบควบคุมการเข้าถึงเชิงตรรกะ)</p>

<h2>2. นิยามตาม CISSP Glossary</h2>
<blockquote>
  Non-physical system that allows access based upon pre-determined policies.
</blockquote>
<p class="src">ที่มา: <a href="https://www.isc2.org/certifications/cissp/cissp-student-glossary">ISC2 CISSP Student Glossary</a></p>

<h2>3. นิยามจากแหล่งอื่น</h2>
<blockquote>
  An automated system that controls an individual's ability to access one or more computer system resources, such as a workstation, network, application, or database. A logical access control system requires the validation of an individual's identity through some mechanism, such as a PIN, card, biometric, or other token. It has the capability to assign different access privileges to different individuals depending on their roles and responsibilities in an organization.
</blockquote>
<p class="src">ที่มา: <a href="https://csrc.nist.gov/glossary/term/logical_access_control_system">NIST CSRC Glossary: logical access control system</a> (อ้างจาก <a href="https://doi.org/10.6028/NIST.SP.800-53r5">NIST SP 800-53 Rev. 5</a>)</p>
<p>
  สรุปเป็นภาษาไทย: ระบบอัตโนมัติที่ควบคุมว่าใครเข้าใช้ทรัพยากรคอมพิวเตอร์ได้ เช่น เครื่องทำงาน เครือข่าย แอปพลิเคชัน หรือฐานข้อมูล
  โดยต้องยืนยันตัวตนก่อน เช่น ด้วย PIN บัตร หรือข้อมูลชีวมิติ และกำหนดสิทธิ์การเข้าถึงต่างกันตามบทบาทและหน้าที่ของแต่ละคนในองค์กรได้
</p>

<h2>4. คำแปลด้วย GenAI</h2>
<p class="src">ข้อความต้นฉบับที่ใช้แปล (นิยามจาก CISSP): Non-physical system that allows access based upon pre-determined policies.</p>

<h3>เครื่องมือที่ 1: Claude</h3>
<p>ระบบที่ไม่ใช่ทางกายภาพ ซึ่งอนุญาตให้เข้าถึงได้ตามนโยบายที่กำหนดไว้ล่วงหน้า</p>

<h3>เครื่องมือที่ 2: ChatGPT</h3>
<p>ระบบที่ไม่ใช่ระบบทางกายภาพ ซึ่งอนุญาตให้เข้าถึงได้ตามนโยบายหรือกฎเกณฑ์ที่กำหนดไว้ล่วงหน้า</p>

<h3>เปรียบเทียบ</h3>
<p>
  ทั้งสองคำแปลมีความหมายตรงกัน ต่างกันที่รายละเอียดการเลือกคำ
  Claude แปลตรงตัวและกระชับกว่า ส่วน ChatGPT ซ้ำคำว่า "ระบบ" และเติม "หรือกฎเกณฑ์" ซึ่งไม่มีในต้นฉบับ
  (policies แปลเป็น "นโยบายหรือกฎเกณฑ์") ทำให้อ่านเป็นธรรมชาติขึ้นเล็กน้อยแต่ห่างจากต้นฉบับเล็กน้อย
</p>

<h2>5. ตัวอย่างในโลกจริง</h2>
<p><strong>ชีวิตประจำวัน:</strong> การปลดล็อกมือถือด้วยลายนิ้วมือหรือใบหน้า และการเข้าแอปธนาคารด้วย PIN บวก OTP ถ้าไม่ผ่านการยืนยันตัวตน แม้ถือเครื่องอยู่ในมือก็เข้าข้อมูลไม่ได้</p>
<p><strong>ชีวิตการทำงาน:</strong> ในบริษัท พนักงานบัญชีล็อกอินระบบการเงินได้ แต่เปิดซอร์สโค้ดของทีมพัฒนาไม่ได้ เพราะระบบกำหนดสิทธิ์ตามบทบาทและหน้าที่ ซึ่งตรงกับนิยามของ NIST ที่ระบุว่าระบบกำหนดสิทธิ์ต่างกันตามบทบาทได้</p>
<p><strong>ข้อสังเกต:</strong> ระบบแบบนี้มักทำงานคู่กับการควบคุมทางกายภาพ เช่น บัตรพนักงานที่ใช้ทั้งผ่านประตูอาคารและล็อกอินเครื่อง</p>

<h2>อ้างอิง</h2>
<ul>
  <li><a href="https://www.isc2.org/certifications/cissp/cissp-student-glossary">ISC2 CISSP Student Glossary</a></li>
  <li><a href="https://csrc.nist.gov/glossary/term/logical_access_control_system">NIST CSRC Glossary: logical access control system</a></li>
  <li><a href="https://doi.org/10.6028/NIST.SP.800-53r5">NIST SP 800-53 Rev. 5, Security and Privacy Controls for Information Systems and Organizations</a></li>
</ul>

</body>
</html>

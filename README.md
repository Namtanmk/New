# <!DOCTYPE html>

<html lang="th">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>🐯 เสือกินเส้น — คิดต้นทุนเมนู</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;600;700;800;900&display=swap" rel="stylesheet"/>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:'Noto Sans Thai',sans-serif;background:#F4EDE2;color:#2B1A10;overflow:hidden}
  ::-webkit-scrollbar{width:5px;height:5px}
  ::-webkit-scrollbar-track{background:#EDE4D7}
  ::-webkit-scrollbar-thumb{background:#C4B4A0;border-radius:3px}
  input[type=number]::-webkit-inner-spin-button{opacity:1}
  .toast{position:fixed;bottom:24px;right:24px;background:#1E6B33;color:#fff;padding:10px 18px;border-radius:10px;font-size:13px;font-weight:700;z-index:9999;animation:fadeIn .2s ease;box-shadow:0 4px 14px #00000022}
  @keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:translateY(0)}}
  button:hover{filter:brightness(0.95)}
</style>
</head>
<body>
<div id="root"></div>
<script type="text/babel">
const {useState,useMemo,useCallback,useEffect,useRef}=React;

const T={
bg:”#F4EDE2”,surface:”#EDE4D7”,card:”#FBF7F2”,card2:”#F0E8DC”,
border:”#D6C8B5”,border2:”#C4B4A0”,
txt:”#2B1A10”,txt2:”#5A3A28”,txt3:”#8A6650”,txt4:”#B09480”,txt5:”#C8B4A0”,
accent:”#8B1A1A”,accentDk:”#6B1010”,accentLt:”#B22222”,
profit:”#1E6B33”,profitBg:”#1E6B3322”,
warn:”#B45309”,warnBg:”#B4530922”,
danger:”#991B1B”,dangerBg:”#991B1B22”,
};

const INGREDIENTS_DB=[
{id:“ING0001”,name:“บะหมี่เส้นแบน อย่างดี”,unit:“ห่อ”,costPerUnit:40},
{id:“ING0002”,name:“เส้นหมี่แชมป์”,unit:“g”,costPerUnit:0.034},
{id:“ING0003”,name:“เส้นใหญ่น้ำหนึ่งโล”,unit:“g”,costPerUnit:0.025},
{id:“ING0004”,name:“เส้นเล็กอาทิตย์”,unit:“g”,costPerUnit:0.032},
{id:“ING0005”,name:“เส้นเล็กดอกบัว”,unit:“g”,costPerUnit:0.035},
{id:“ING0006”,name:“วุ้นเส้นกิเลน”,unit:“g”,costPerUnit:0.032},
{id:“ING0007”,name:“มาม่าต้มยำ (ห่อสีเงิน)”,unit:“ห่อ”,costPerUnit:185},
{id:“ING0008”,name:“ลูกชิ้นหมูโฮเด้งลูกใหญ่”,unit:“คู่”,costPerUnit:205},
{id:“ING0009”,name:“ลูกชิ้นเนื้อโฮเด้งลูกใหญ่”,unit:“คู่”,costPerUnit:205},
{id:“ING0010”,name:“ลูกชิ้นเอ็นเนื้อโฮเด้งลูกใหญ่”,unit:“คู่”,costPerUnit:205},
{id:“ING0011”,name:“ถั่วงอก”,unit:“g”,costPerUnit:0.022},
{id:“ING0012”,name:“ผักคึ่นช่าย”,unit:“g”,costPerUnit:0.08},
{id:“ING0013”,name:“ผักกาดหอม”,unit:“g”,costPerUnit:0.08},
{id:“ING0014”,name:“กระเพราแดง”,unit:“g”,costPerUnit:0.06},
{id:“ING0015”,name:“พริกแดงจินดา”,unit:“g”,costPerUnit:0.095},
{id:“ING0016”,name:“พริกขี้หนูสวนสีเขียว”,unit:“g”,costPerUnit:0.18},
{id:“ING0017”,name:“ใบเตย”,unit:“g”,costPerUnit:0.06},
{id:“ING0018”,name:“กระเทียมกลีบเล็ก”,unit:“g”,costPerUnit:0.09},
{id:“ING0019”,name:“กระเทียมกลีบใหญ่”,unit:“g”,costPerUnit:0.09},
{id:“ING0020”,name:“น้ำตาลปี๊บอย่างดี”,unit:“g”,costPerUnit:0.045},
{id:“ING0021”,name:“น้ำส้มหมัก”,unit:“ขวด”,costPerUnit:25},
{id:“ING0022”,name:“ตุ๋นเนื้อ ส.เพิ่มทรัพย์”,unit:“แผง”,costPerUnit:80},
{id:“ING0023”,name:“ตุ๋นหมู ส.เพิ่มทรัพย์”,unit:“แผง”,costPerUnit:80},
{id:“ING0024”,name:“ผงหมักหมูนุ่ม”,unit:“แผง”,costPerUnit:85},
{id:“ING0025”,name:“พริกน้ำตาลไร่ทิพย์”,unit:“Pack”,costPerUnit:27},
{id:“ING0026”,name:“พริกไทยขาวไร่ทิพย์”,unit:“P.”,costPerUnit:60},
{id:“ING0027”,name:“พริกป่นไร่ทิพย์”,unit:“ห่อ”,costPerUnit:110},
{id:“ING0028”,name:“ซีอิ๊วขาวเห็ดหอม (ขวด)”,unit:“ขวด”,costPerUnit:75},
{id:“ING0029”,name:“รสดีเนื้อ”,unit:“Pack”,costPerUnit:150},
{id:“ING0030”,name:“เนื้อสามชั้น”,unit:“g”,costPerUnit:0.22},
{id:“ING0031”,name:“ชายโครง”,unit:“g”,costPerUnit:0.22},
{id:“ING0032”,name:“เนื้อสด”,unit:“g”,costPerUnit:0.22},
{id:“ING0033”,name:“ตับเนื้อ”,unit:“g”,costPerUnit:0.23},
{id:“ING0034”,name:“ผ้าขี้ริ้ว”,unit:“g”,costPerUnit:0.20},
{id:“ING0035”,name:“เอ็นเนื้อ”,unit:“g”,costPerUnit:0.20},
{id:“ING0036”,name:“ขั้วตับเนื้อ”,unit:“g”,costPerUnit:0.18},
{id:“ING0038”,name:“ขั้วตับหมู”,unit:“g”,costPerUnit:0.185},
{id:“ING0039”,name:“หมูหั่นชิ้น”,unit:“g”,costPerUnit:0.14},
{id:“ING0041”,name:“ซีอิ๊วขาวเห็ดหอม (ml)”,unit:“ml”,costPerUnit:0.07},
{id:“ING0042”,name:“น้ำซุปปรุงรสสำเร็จ”,unit:“ml”,costPerUnit:0.075},
{id:“ING0043”,name:“ซีอิ๊วดำ ฉลากส้ม”,unit:“ml”,costPerUnit:0.066},
{id:“ING0044”,name:“กระเทียมเจียวเล็ก”,unit:“g”,costPerUnit:0.60},
{id:“ING0045”,name:“กระเทียมเจียวเม็ดใหญ่”,unit:“g”,costPerUnit:0.45},
{id:“ING0046”,name:“พริกไทย (ไม่ละเอียด)”,unit:“g”,costPerUnit:0.50},
{id:“ING0047”,name:“น้ำตาลปี๊บ (สูตรน้ำสต๊อก)”,unit:“g”,costPerUnit:0.055},
{id:“ING0048”,name:“รสดีเนื้อ 70g”,unit:“g”,costPerUnit:0.357},
{id:“ING0049”,name:“เครื่องปรุงหมู (ท่อ)”,unit:“ท่อ”,costPerUnit:40},
{id:“ING0050”,name:“เครื่องปรุงเนื้อ (ท่อ)”,unit:“ท่อ”,costPerUnit:40},
{id:“ING0053”,name:“น้ำซุปปรุงรสฝาเขียว”,unit:“ml”,costPerUnit:0.075},
{id:“ING0054”,name:“น้ำตาลมะพร้าว”,unit:“g”,costPerUnit:0.055},
{id:“ING_STOCK_PORK”,name:“น้ำสต๊อกหมู (ทำเอง)”,unit:“ml”,costPerUnit:0.00554},
{id:“ING_STOCK_BEEF”,name:“น้ำสต๊อกเนื้อ (ทำเอง)”,unit:“ml”,costPerUnit:0.0051},
{id:“ING_EGG”,name:“ไข่ไก่”,unit:“ฟอง”,costPerUnit:4},
{id:“ING_RICE”,name:“ข้าวหอมมะลิ”,unit:“g”,costPerUnit:0.025},
{id:“ING_PORK_MINCE”,name:“หมูสับ”,unit:“g”,costPerUnit:0.14},
{id:“ING_BEEF_MINCE”,name:“เนื้อสับ”,unit:“g”,costPerUnit:0.22},
{id:“ING_BASIL”,name:“ใบกระเพรา”,unit:“g”,costPerUnit:0.07},
{id:“ING_OYSTER”,name:“น้ำมันหอย”,unit:“ml”,costPerUnit:0.083},
{id:“ING_FISHSAUCE”,name:“น้ำปลา”,unit:“ml”,costPerUnit:0.04},
{id:“ING_SOYSAUCE_W”,name:“ซีอิ๊วขาว”,unit:“ml”,costPerUnit:0.05},
{id:“ING_SOYSAUCE_D”,name:“ซีอิ๊วดำ”,unit:“ml”,costPerUnit:0.057},
{id:“ING_SUGAR”,name:“น้ำตาลทราย”,unit:“g”,costPerUnit:0.025},
{id:“ING_OIL”,name:“น้ำมันพืช”,unit:“ml”,costPerUnit:0.055},
{id:“ING_TOFU”,name:“เต้าหู้เหลือง”,unit:“g”,costPerUnit:0.04},
{id:“ING_COCONUT”,name:“กะทิ”,unit:“ml”,costPerUnit:0.05},
{id:“ING_DRIED_CHILI”,name:“พริกแห้ง”,unit:“g”,costPerUnit:0.40},
{id:“ING_PEPPER_W”,name:“พริกไทยขาวเม็ด”,unit:“g”,costPerUnit:0.424},
{id:“ING_PEPPER_B”,name:“พริกไทยดำเม็ด”,unit:“g”,costPerUnit:0.342},
{id:“ING_CORIANDER”,name:“เม็ดผักชี”,unit:“g”,costPerUnit:0.25},
{id:“ING_GALANGAL”,name:“ข่า”,unit:“g”,costPerUnit:0.06},
{id:“ING_LEMONGRASS”,name:“ตะไคร้”,unit:“g”,costPerUnit:0.05},
{id:“ING_PHALO”,name:“ผงพะโล้”,unit:“P.”,costPerUnit:10},
{id:“ING_ROSEDEE_MOO”,name:“รสดีหมู (g)”,unit:“g”,costPerUnit:0.15},
{id:“ING_PORKBALL”,name:“ลูกชิ้นหมูปิ้ง”,unit:“ลูก”,costPerUnit:4},
{id:“ING_BEEFBALL”,name:“ลูกชิ้นเนื้อ”,unit:“ลูก”,costPerUnit:5},
{id:“ING_PORK_BOILED”,name:“หมูตุ๋น”,unit:“g”,costPerUnit:0.16},
{id:“ING_BEEF_BOILED”,name:“เนื้อตุ๋น”,unit:“g”,costPerUnit:0.25},
{id:“ING_VINEGAR”,name:“น้ำส้มสายชู”,unit:“ml”,costPerUnit:0.021},
{id:“ING_SESAME”,name:“น้ำมันงา”,unit:“ml”,costPerUnit:0.26},
{id:“ING_LIME”,name:“มะนาว”,unit:“ลูก”,costPerUnit:3},
{id:“ING_VERMICELLI”,name:“เส้นหมี่ (หมี่คลุก)”,unit:“g”,costPerUnit:0.034},
{id:“ING_CRISPY_PORK”,name:“หมูกรอบ”,unit:“g”,costPerUnit:0.30},
{id:“ING_BANANA”,name:“กล้วย”,unit:“ลูก”,costPerUnit:5},
{id:“ING_PAPAYA”,name:“มะละกอ”,unit:“g”,costPerUnit:0.02},
{id:“ING_JACKFRUIT”,name:“ขนุน”,unit:“g”,costPerUnit:0.05},
{id:“ING_COCONUT_MILK”,name:“มะพร้าวทั้งลูก”,unit:“ลูก”,costPerUnit:20},
];

const MENUS_DATA=[
{id:“M00”,cat:“รายการเสริม”,name:“สั่งทำข้าวกล่อง+น้ำขวด”,name2:“Custom Lunch Box + Bottled Water”,price:70,recommended:false},
{id:“M01”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“ชาไทย”,name2:“Thai Milk Tea”,price:25,recommended:false},
{id:“M02”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“ชเวปส์ น้ำอัดลม มะนาวโซดา”,name2:“Schweppes”,price:25,recommended:false},
{id:“M03”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“น้ำมะพร้าว”,name2:“Coconut”,price:30,recommended:true},
{id:“M04”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“น้ำส้ม”,name2:“Orange Juice”,price:15,recommended:false},
{id:“M05”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“น้ำส้ม SPLASH”,name2:“SPLASH Orange Juice”,price:20,recommended:false},
{id:“M06”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“น้ำเขียว”,name2:“Green Soda”,price:15,recommended:false},
{id:“M07”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“น้ำเปล่า”,name2:“Bottled Water”,price:10,recommended:false},
{id:“M08”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“น้ำแดง”,name2:“Red Soda”,price:15,recommended:false},
{id:“M09”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“น้ำเก๊กฮวย”,name2:“Chrysanthemum Tea”,price:25,recommended:false},
{id:“M10”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“สไปร์ท”,name2:“Sprite”,price:15,recommended:false},
{id:“M11”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“โค้ก”,name2:“Coke”,price:15,recommended:false},
{id:“M12”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“โค้กซีโร่”,name2:“Coke Zero”,price:15,recommended:false},
{id:“M13”,cat:“เครื่องดื่ม (น้ำแข็งฟรี)”,name:“โออิชิ”,name2:“Oishi Green Tea”,price:15,recommended:false},
{id:“M14”,cat:“เมนูข้าว”,name:“ข้าวกระเพราหมูตุ๋น”,name2:“Pork Boiled Basil with Rice”,price:60,recommended:false},
{id:“M15”,cat:“เมนูข้าว”,name:“ข้าวกระเพราหมูนุ่ม”,name2:“Pork Basil with Rice”,price:60,recommended:false},
{id:“M16”,cat:“เมนูข้าว”,name:“ข้าวกระเพราหมูสับ”,name2:“Pork mince Basil with Rice”,price:60,recommended:false},
{id:“M17”,cat:“เมนูข้าว”,name:“ข้าวกระเพราเนื้อตุ๋น”,name2:“Beef Boiled Basil with Rice”,price:70,recommended:false},
{id:“M18”,cat:“เมนูข้าว”,name:“ข้าวกระเพราเนื้อสับ”,name2:“Beef mince Basil with Rice”,price:70,recommended:false},
{id:“M19”,cat:“เมนูข้าว”,name:“ข้าวกระเพราเนื้อแดดเดียว”,name2:“Basil Stir-Fry with Sun-Dried Beef”,price:99,recommended:true},
{id:“M20”,cat:“เมนูข้าว”,name:“ข้าวตับ(เนื้อ)กระเทียม”,name2:“Beef (Liver) Garlic Rice”,price:70,recommended:false},
{id:“M21”,cat:“เมนูข้าว”,name:“ข้าวหมูกระเทียม”,name2:“Pork Garlic Rice”,price:60,recommended:false},
{id:“M22”,cat:“เมนูข้าว”,name:“ข้าวเนื้อกระเทียม”,name2:“Beef Garlic Rice”,price:70,recommended:false},
{id:“M23”,cat:“เมนูข้าว”,name:“ข้าวเปล่า”,name2:“Steamed Rice”,price:10,recommended:false},
{id:“M24”,cat:“เมนูข้าว”,name:“บะหมี่ลวก”,name2:“Blanched Noodle”,price:25,recommended:false},
{id:“M25”,cat:“เมนูข้าว”,name:“ผัดกระเทียม (กับข้าว) L”,name2:“Stir-fry Garlic (L)”,price:100,recommended:false},
{id:“M26”,cat:“เมนูข้าว”,name:“ผัดกระเพรา (กับข้าว) L”,name2:“Stir-fry Basil (L)”,price:100,recommended:false},
{id:“M27”,cat:“เมนูข้าว”,name:“ลูกชิ้นลวก”,name2:“Blanched Ball”,price:50,recommended:false},
{id:“M28”,cat:“เมนูข้าว”,name:“ไข่ดาว”,name2:“Fried Egg”,price:10,recommended:false},
{id:“M29”,cat:“ก๋วยเตี๋ยวเนื้อ”,name:“ก๋วยเตี๋ยวเนื้อ”,name2:“Beef Noodle”,price:70,recommended:false},
{id:“M30”,cat:“ก๋วยเตี๋ยวเนื้อ”,name:“ลวกจิ้มรวม”,name2:“Beef Boiled Platter”,price:120,recommended:false},
{id:“M31”,cat:“ก๋วยเตี๋ยวเนื้อ”,name:“หม้อไฟเนื้อ”,name2:“Beef Hot Pot”,price:299,recommended:false},
{id:“M32”,cat:“ก๋วยเตี๋ยวเนื้อ”,name:“เกาเหลาเนื้อ”,name2:“Beef Soup”,price:100,recommended:false},
{id:“M33”,cat:“ก๋วยเตี๋ยวหมู”,name:“ก๋วยเตี๋ยวเด็ก”,name2:“Kids Noodle Soup”,price:35,recommended:false},
{id:“M34”,cat:“ก๋วยเตี๋ยวหมู”,name:“ก๋วยเตี๋ยวหมู”,name2:“Pork Noodles”,price:60,recommended:true},
{id:“M35”,cat:“ก๋วยเตี๋ยวหมู”,name:“หมี่คลุกหมูนุ่ม”,name2:“Vermicelli with Spicy Pork”,price:89,recommended:true},
{id:“M36”,cat:“ก๋วยเตี๋ยวหมู”,name:“หม้อไฟหมู”,name2:“Pork Hot Pot”,price:269,recommended:false},
{id:“M37”,cat:“ก๋วยเตี๋ยวหมู”,name:“เกาเหลาหมู”,name2:“Thai Pork Soup (No Noodles)”,price:80,recommended:false},
{id:“M38”,cat:“ขนมหวาน”,name:“กล้วยอบ เซทคริสมาส”,name2:“Baked Banana Christmas Set”,price:99,recommended:false},
{id:“M39”,cat:“ขนมหวาน”,name:“ขนมถ้วย คู่ละ 20 บาท”,name2:“Thai Coconut Milk Custard”,price:20,recommended:false},
{id:“M40”,cat:“ขนมหวาน”,name:“ขนมบ้าบิ่น”,name2:“Khanom Baa Bin”,price:50,recommended:true},
{id:“M41”,cat:“ขนมหวาน”,name:“ขนุนปอกพร้อมทาน”,name2:“Ready-to-eat Jackfruit”,price:50,recommended:true},
{id:“M42”,cat:“ขนมหวาน”,name:“ผลไม้ชั่งกิโล”,name2:“Fresh Fruit (by weight)”,price:0,recommended:false},
{id:“M43”,cat:“ขนมหวาน”,name:“มะละกอทั้งลูก (L)”,name2:“Ripe Papaya (L)”,price:30,recommended:false},
{id:“M44”,cat:“ขนมหวาน”,name:“มะละกอปอกพร้อมทาน (M)”,name2:“Ripe Papaya (M)”,price:50,recommended:false},
{id:“M45”,cat:“ขนมหวาน”,name:“ลอดช่องน้ำกะทิ”,name2:“Pandan Jelly with Coconut Milk”,price:35,recommended:false},
{id:“M46”,cat:“ขนมหวาน”,name:“ส้มสดลูกใหญ่ กิโลละ 40”,name2:“Fresh Large Oranges (40/kg)”,price:40,recommended:false},
{id:“M47”,cat:“อาหารว่าง”,name:“กล้วยฉาบ L”,name2:“Banana Chips (L)”,price:60,recommended:false},
{id:“M48”,cat:“อาหารว่าง”,name:“กล้วยตาก (แบบซองแยกชิ้น)”,name2:“Dried Banana (Individually Packed)”,price:69,recommended:false},
{id:“M49”,cat:“อาหารว่าง”,name:“กล้วยตาก พลังงานแสงอาทิตย์”,name2:“Solar Dried Banana”,price:120,recommended:false},
{id:“M50”,cat:“อาหารว่าง”,name:“ลูกชิ้นหมูปิ้ง จัดเซท”,name2:“Grilled Pork Ball”,price:60,recommended:true},
{id:“M51”,cat:“อาหารว่าง”,name:“เต้าหู้ ต้ามู่”,name2:“Tofu”,price:60,recommended:true},
{id:“M52”,cat:“อาหารว่าง”,name:“เนื้อทอดแดดเดียว”,name2:“Fried Sun-Dried Beef”,price:99,recommended:true},
{id:“M53”,cat:“อาหารว่าง”,name:“แคปวัว”,name2:“Crispy Beef Skin”,price:35,recommended:false},
{id:“M54”,cat:“Promotion”,name:“หมี่คลุกหมูนุ่ม+มะละกอ”,name2:“Vermicelli Spicy Pork + Ripe Papaya”,price:99,recommended:false},
{id:“M55”,cat:“Promotion”,name:“หมี่คลุกเนื้อนุ่มหนังไก่กรอบ”,name2:“Spicy Vermicelli Beef & Crispy Chicken”,price:109,recommended:false},
];

const CAT_COLOR={
“รายการเสริม”:”#7C4D8A”,“เครื่องดื่ม (น้ำแข็งฟรี)”:”#1E7A8A”,“เมนูข้าว”:”#9B6B10”,
“ก๋วยเตี๋ยวเนื้อ”:”#8B1A1A”,“ก๋วยเตี๋ยวหมู”:”#A03820”,
“ขนมหวาน”:”#9C3870”,“อาหารว่าง”:”#4A7A20”,“Promotion”:”#8B5E00”,
};
const CAT_ICON={
“รายการเสริม”:“📦”,“เครื่องดื่ม (น้ำแข็งฟรี)”:“🧋”,“เมนูข้าว”:“🍚”,
“ก๋วยเตี๋ยวเนื้อ”:“🥩”,“ก๋วยเตี๋ยวหมู”:“🍜”,“ขนมหวาน”:“🍮”,“อาหารว่าง”:“🍢”,“Promotion”:“🎯”,
};
const ING_CATS={
“เส้น & แป้ง”:[“ING0001”,“ING0002”,“ING0003”,“ING0004”,“ING0005”,“ING0006”,“ING0007”,“ING_VERMICELLI”],
“เนื้อวัว”:[“ING0030”,“ING0031”,“ING0032”,“ING0033”,“ING0034”,“ING0035”,“ING0036”,“ING_BEEF_MINCE”,“ING_BEEF_BOILED”],
“หมู”:[“ING0038”,“ING0039”,“ING_PORK_MINCE”,“ING_PORK_BOILED”,“ING_CRISPY_PORK”],
“ลูกชิ้น”:[“ING0008”,“ING0009”,“ING0010”,“ING_PORKBALL”,“ING_BEEFBALL”],
“ผัก & เครื่องเทศ”:[“ING0011”,“ING0012”,“ING0013”,“ING0014”,“ING0015”,“ING0016”,“ING0017”,“ING0018”,“ING0019”,“ING_BASIL”,“ING_GALANGAL”,“ING_LEMONGRASS”,“ING_LIME”],
“ซอส & เครื่องปรุง”:[“ING0020”,“ING0041”,“ING0042”,“ING0043”,“ING0047”,“ING0053”,“ING0054”,“ING_FISHSAUCE”,“ING_OYSTER”,“ING_SOYSAUCE_W”,“ING_SOYSAUCE_D”,“ING_SUGAR”,“ING_OIL”,“ING_VINEGAR”,“ING_SESAME”],
“เครื่องเทศแห้ง”:[“ING0044”,“ING0045”,“ING0046”,“ING_PEPPER_W”,“ING_PEPPER_B”,“ING_CORIANDER”,“ING_DRIED_CHILI”,“ING0025”,“ING0026”,“ING0027”],
“ซอสสำเร็จรูป”:[“ING0021”,“ING0022”,“ING0023”,“ING0024”,“ING0028”,“ING0029”,“ING0049”,“ING0050”,“ING0048”,“ING_ROSEDEE_MOO”,“ING_PHALO”],
“น้ำสต๊อก”:[“ING_STOCK_PORK”,“ING_STOCK_BEEF”],
“อื่นๆ”:[“ING_EGG”,“ING_RICE”,“ING_TOFU”,“ING_COCONUT”,“ING_COCONUT_MILK”,“ING_BANANA”,“ING_PAPAYA”,“ING_JACKFRUIT”],
};

const LS_KEY=“suakinsens_data_v1”;
const pColor=p=>p>50?T.profit:p>30?T.warn:T.danger;
const pBg=p=>p>50?T.profitBg:p>30?T.warnBg:T.dangerBg;
const pLabel=p=>p>50?“✅ ดีมาก”:p>30?“⚠️ พอใช้”:“❌ แก้ไข”;

function Toast({msg,onDone}){
useEffect(()=>{const t=setTimeout(onDone,2000);return()=>clearTimeout(t)},[]);
return <div className="toast">{msg}</div>;
}

function App(){
const saved=useMemo(()=>{try{return JSON.parse(localStorage.getItem(LS_KEY)||”{}”)}catch{return{}}},[]);
const [recipes,setRecipes]=useState(saved.recipes||{});
const [settings,setSettings]=useState(saved.settings||{wastePct:0.03,packaging:0,labor:0,other:0,platformPct:0});
const [selectedMenu,setSelectedMenu]=useState(saved.selectedMenu||“M34”);
const [activeTab,setActiveTab]=useState(“recipe”);
const [menuSearch,setMenuSearch]=useState(””);
const [selectedCat,setSelectedCat]=useState(“ทั้งหมด”);
const [ingSearch,setIngSearch]=useState(””);
const [ingCategory,setIngCategory]=useState(“ทั้งหมด”);
const [showIngPanel,setShowIngPanel]=useState(true);
const [toast,setToast]=useState(null);

// Auto-save
useEffect(()=>{
const data={recipes,settings,selectedMenu};
localStorage.setItem(LS_KEY,JSON.stringify(data));
},[recipes,settings,selectedMenu]);

const showToast=msg=>setToast(msg);

const calcCost=useCallback((menuId)=>{
const recipe=recipes[menuId]||[];
const raw=recipe.reduce((s,r)=>{
const ing=INGREDIENTS_DB.find(i=>i.id===r.ingId);
return s+(ing?ing.costPerUnit*r.qty:0);
},0);
const afterWaste=raw*(1+settings.wastePct);
const menu=MENUS_DATA.find(m=>m.id===menuId);
const platFee=(menu?.price||0)*settings.platformPct;
const total=afterWaste+settings.packaging+settings.labor+settings.other+platFee;
const profit=(menu?.price||0)-total;
const profitPct=(menu?.price||0)>0?(profit/menu.price)*100:0;
return{raw,afterWaste,total,profit,profitPct};
},[recipes,settings]);

const filteredMenus=useMemo(()=>MENUS_DATA.filter(m=>
(selectedCat===“ทั้งหมด”||m.cat===selectedCat)&&
(m.name.toLowerCase().includes(menuSearch.toLowerCase())||m.name2.toLowerCase().includes(menuSearch.toLowerCase()))
),[selectedCat,menuSearch]);

const filteredIngs=useMemo(()=>{
let list=ingCategory===“ทั้งหมด”?INGREDIENTS_DB:INGREDIENTS_DB.filter(i=>(ING_CATS[ingCategory]||[]).includes(i.id));
if(ingSearch)list=list.filter(i=>i.name.toLowerCase().includes(ingSearch.toLowerCase()));
return list;
},[ingSearch,ingCategory]);

const currentMenu=MENUS_DATA.find(m=>m.id===selectedMenu);
const currentRecipe=recipes[selectedMenu]||[];
const currentCost=calcCost(selectedMenu);
const totalWithRecipe=Object.keys(recipes).filter(k=>(recipes[k]||[]).length>0).length;

const addIngredient=useCallback((ing)=>{
setRecipes(prev=>{
const ex=prev[selectedMenu]||[];
if(ex.find(r=>r.ingId===ing.id))return prev;
return{…prev,[selectedMenu]:[…ex,{ingId:ing.id,qty:(ing.unit===“g”||ing.unit===“ml”)?100:1}]};
});
},[selectedMenu]);

const updateQty=useCallback((ingId,val)=>{
setRecipes(prev=>({…prev,[selectedMenu]:(prev[selectedMenu]||[]).map(r=>r.ingId===ingId?{…r,qty:parseFloat(val)||0}:r)}));
},[selectedMenu]);

const removeIng=useCallback((ingId)=>{
setRecipes(prev=>({…prev,[selectedMenu]:(prev[selectedMenu]||[]).filter(r=>r.ingId!==ingId)}));
},[selectedMenu]);

const clearRecipe=useCallback(()=>{
if(!window.confirm(`ล้างสูตร "${currentMenu?.name}" ใช่ไหม?`))return;
setRecipes(prev=>({…prev,[selectedMenu]:[]}));
showToast(“ล้างสูตรแล้ว”);
},[selectedMenu,currentMenu]);

const menusByCategory=useMemo(()=>{
const cats={};
filteredMenus.forEach(m=>{if(!cats[m.cat])cats[m.cat]=[];cats[m.cat].push(m);});
return cats;
},[filteredMenus]);

const allMenuCosts=useMemo(()=>MENUS_DATA.map(m=>({…m,…calcCost(m.id),hasRecipe:(recipes[m.id]||[]).length>0})),[calcCost,recipes]);

return(
<div style={{display:“flex”,height:“100vh”,fontFamily:”‘Noto Sans Thai’,sans-serif”,background:T.bg,color:T.txt,overflow:“hidden”}}>
{/* ── SIDEBAR ── */}
<div style={{width:230,background:T.surface,borderRight:`1px solid ${T.border}`,display:“flex”,flexDirection:“column”,flexShrink:0,boxShadow:“2px 0 8px #00000010”}}>
<div style={{padding:“12px 14px 10px”,borderBottom:`1px solid ${T.border}`,background:`linear-gradient(135deg,${T.accentDk},${T.accent})`}}>
<div style={{fontSize:17,fontWeight:900,color:”#FFF8F0”}}>🐯 เสือกินเส้น</div>
<div style={{fontSize:9,color:”#FFCFAF”,marginTop:1,letterSpacing:1.5,textTransform:“uppercase”}}>Menu Cost Calculator</div>
<div style={{marginTop:7,display:“inline-flex”,alignItems:“center”,gap:5,background:”#FFFFFF22”,borderRadius:20,padding:“2px 9px”}}>
<span style={{fontSize:11,color:”#FFE4D0”,fontWeight:700}}>{totalWithRecipe}</span>
<span style={{fontSize:10,color:”#FFCFAF”}}>/ {MENUS_DATA.length} มีสูตรแล้ว</span>
</div>
</div>

```
    <div style={{padding:"8px 8px 3px"}}>
      <input value={menuSearch} onChange={e=>setMenuSearch(e.target.value)} placeholder="🔍 ค้นหาเมนู..."
        style={{width:"100%",background:T.card,border:`1px solid ${T.border}`,borderRadius:7,padding:"5px 9px",color:T.txt,fontSize:11,outline:"none",boxSizing:"border-box"}}/>
    </div>

    <div style={{padding:"2px 7px 5px",display:"flex",flexWrap:"wrap",gap:3}}>
      {["ทั้งหมด","ก๋วยเตี๋ยวหมู","ก๋วยเตี๋ยวเนื้อ","เมนูข้าว","อาหารว่าง","เครื่องดื่ม (น้ำแข็งฟรี)","ขนมหวาน","Promotion"].map(cat=>(
        <button key={cat} onClick={()=>setSelectedCat(cat)} style={{fontSize:9,padding:"2px 7px",borderRadius:20,border:"none",cursor:"pointer",fontFamily:"inherit",transition:"all 0.15s",
          background:selectedCat===cat?(CAT_COLOR[cat]||T.accent):T.card2,color:selectedCat===cat?"#fff":T.txt3}}>
          {cat==="ทั้งหมด"?"ทั้งหมด":cat.replace("เครื่องดื่ม (น้ำแข็งฟรี)","เครื่องดื่ม").replace("ก๋วยเตี๋ยวหมู","ก๋วยเตี๋ยว หมู").replace("ก๋วยเตี๋ยวเนื้อ","ก๋วยเตี๋ยว เนื้อ")}
        </button>
      ))}
    </div>

    <div style={{flex:1,overflowY:"auto"}}>
      {Object.entries(menusByCategory).map(([cat,menus])=>(
        <div key={cat}>
          <div style={{padding:"6px 12px 2px",fontSize:9,fontWeight:800,color:CAT_COLOR[cat]||T.txt3,textTransform:"uppercase",letterSpacing:1}}>
            {CAT_ICON[cat]} {cat}
          </div>
          {menus.map(menu=>{
            const hasCost=(recipes[menu.id]||[]).length>0;
            const cost=hasCost?calcCost(menu.id):null;
            const isSel=selectedMenu===menu.id;
            return(
              <div key={menu.id} onClick={()=>setSelectedMenu(menu.id)} style={{
                padding:"6px 10px 6px 12px",cursor:"pointer",
                borderLeft:`3px solid ${isSel?(CAT_COLOR[cat]||T.accent):"transparent"}`,
                background:isSel?T.card:"transparent",transition:"all 0.12s"}}>
                <div style={{fontSize:11,fontWeight:isSel?700:500,color:isSel?T.txt:T.txt2,lineHeight:1.3}}>{menu.name}</div>
                <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginTop:1}}>
                  <span style={{fontSize:10,color:T.txt4}}>฿{menu.price}</span>
                  {hasCost
                    ?<span style={{fontSize:9,fontWeight:700,color:pColor(cost.profitPct)}}>{cost.profitPct.toFixed(0)}% กำไร</span>
                    :<span style={{fontSize:9,color:T.txt5}}>ยังไม่มีสูตร</span>}
                </div>
              </div>
            );
          })}
        </div>
      ))}
    </div>

    <div style={{borderTop:`1px solid ${T.border}`,padding:8,display:"flex",gap:5}}>
      <button onClick={()=>setActiveTab("summary")} style={{flex:1,background:activeTab==="summary"?T.accent:T.card2,
        border:`1px solid ${activeTab==="summary"?T.accent:T.border}`,borderRadius:7,padding:"7px",fontFamily:"inherit",
        color:activeTab==="summary"?"#fff":T.txt2,fontSize:11,cursor:"pointer",fontWeight:activeTab==="summary"?700:400}}>
        📊 สรุปรวม
      </button>
      <button onClick={()=>setActiveTab("settings")} style={{flex:1,background:activeTab==="settings"?T.accent:T.card2,
        border:`1px solid ${activeTab==="settings"?T.accent:T.border}`,borderRadius:7,padding:"7px",fontFamily:"inherit",
        color:activeTab==="settings"?"#fff":T.txt2,fontSize:11,cursor:"pointer",fontWeight:activeTab==="settings"?700:400}}>
        ⚙️ ตั้งค่า
      </button>
    </div>
  </div>

  {/* ── MAIN ── */}
  <div style={{flex:1,display:"flex",flexDirection:"column",overflow:"hidden"}}>
    {currentMenu&&(
      <div style={{padding:"10px 18px",borderBottom:`1px solid ${T.border}`,background:T.card,display:"flex",alignItems:"center",justifyContent:"space-between",flexShrink:0,boxShadow:"0 1px 3px #00000010"}}>
        <div>
          <div style={{display:"flex",alignItems:"center",gap:5,marginBottom:3}}>
            <span style={{background:(CAT_COLOR[currentMenu.cat]||T.accent)+"22",color:CAT_COLOR[currentMenu.cat]||T.accent,
              fontSize:9,fontWeight:700,padding:"2px 8px",borderRadius:20,border:`1px solid ${(CAT_COLOR[currentMenu.cat]||T.accent)}33`}}>
              {CAT_ICON[currentMenu.cat]} {currentMenu.cat}
            </span>
            {currentMenu.recommended&&<span style={{background:"#9B6B1022",color:"#9B6B10",fontSize:9,fontWeight:700,padding:"2px 8px",borderRadius:20,border:"1px solid #9B6B1033"}}>⭐ แนะนำ</span>}
          </div>
          <div style={{fontSize:18,fontWeight:900,color:T.txt}}>{currentMenu.name}</div>
          <div style={{fontSize:11,color:T.txt3}}>{currentMenu.name2}</div>
        </div>
        <div style={{textAlign:"right"}}>
          <div style={{fontSize:24,fontWeight:900,color:T.accent}}>฿{currentMenu.price}</div>
          {currentRecipe.length>0&&(
            <div style={{fontSize:11,fontWeight:700,color:pColor(currentCost.profitPct)}}>
              ต้นทุน ฿{currentCost.total.toFixed(2)} · กำไร {currentCost.profitPct.toFixed(1)}%
            </div>
          )}
        </div>
      </div>
    )}

    <div style={{display:"flex",padding:"0 18px",background:T.card,borderBottom:`1px solid ${T.border}`,flexShrink:0}}>
      {[["recipe","📝 สูตร"],["summary","📊 สรุปรวม"],["settings","⚙️ ตั้งค่า"]].map(([tab,label])=>(
        <button key={tab} onClick={()=>setActiveTab(tab)} style={{
          padding:"8px 14px",background:"transparent",border:"none",
          borderBottom:`2px solid ${activeTab===tab?T.accent:"transparent"}`,
          color:activeTab===tab?T.accent:T.txt3,
          fontWeight:activeTab===tab?700:400,fontSize:12,cursor:"pointer",fontFamily:"inherit"}}>
          {label}
        </button>
      ))}
    </div>

    <div style={{flex:1,overflow:"hidden",display:"flex",background:T.bg}}>
      {activeTab==="recipe"&&(
        <RecipeTab
          currentMenu={currentMenu} currentRecipe={currentRecipe}
          filteredIngs={filteredIngs} ingSearch={ingSearch} setIngSearch={setIngSearch}
          ingCategory={ingCategory} setIngCategory={setIngCategory}
          addIngredient={addIngredient} updateQty={updateQty} removeIng={removeIng}
          clearRecipe={clearRecipe}
          currentCost={currentCost} settings={settings}
          showIngPanel={showIngPanel} setShowIngPanel={setShowIngPanel}
        />
      )}
      {activeTab==="settings"&&<SettingsTab settings={settings} setSettings={setSettings} currentMenu={currentMenu} showToast={showToast}/>}
      {activeTab==="summary"&&<SummaryTab allMenuCosts={allMenuCosts} setSelectedMenu={setSelectedMenu} setActiveTab={setActiveTab}/>}
    </div>
  </div>

  {toast&&<Toast msg={toast} onDone={()=>setToast(null)}/>}
</div>
```

);
}

function RecipeTab({currentMenu,currentRecipe,filteredIngs,ingSearch,setIngSearch,ingCategory,setIngCategory,addIngredient,updateQty,removeIng,clearRecipe,currentCost,settings,showIngPanel,setShowIngPanel}){
if(!currentMenu)return<div style={{padding:24,color:T.txt3}}>เลือกเมนู</div>;
return(
<div style={{display:“flex”,flex:1,overflow:“hidden”}}>
<div style={{flex:1,overflowY:“auto”,padding:“14px 18px”}}>
<div style={{display:“flex”,justifyContent:“space-between”,alignItems:“center”,marginBottom:10}}>
<span style={{fontSize:12,fontWeight:700,color:T.txt}}>
📋 วัตถุดิบในสูตร <span style={{color:T.accent}}>({currentRecipe.length} รายการ)</span>
</span>
<div style={{display:“flex”,gap:5}}>
{currentRecipe.length>0&&(
<button onClick={clearRecipe} style={{background:T.dangerBg,border:`1px solid ${T.danger}44`,borderRadius:7,padding:“4px 10px”,color:T.danger,fontSize:11,cursor:“pointer”,fontFamily:“inherit”}}>
🗑 ล้างสูตร
</button>
)}
<button onClick={()=>setShowIngPanel(p=>!p)} style={{background:showIngPanel?T.accent:T.card2,border:`1px solid ${showIngPanel?T.accent:T.border}`,
borderRadius:7,padding:“4px 12px”,color:showIngPanel?”#fff”:T.txt2,fontSize:11,cursor:“pointer”,fontFamily:“inherit”}}>
{showIngPanel?“← ซ่อนคลัง”:”+ เปิดคลัง”}
</button>
</div>
</div>

```
    {currentRecipe.length===0?(
      <div style={{textAlign:"center",padding:"50px 24px"}}>
        <div style={{fontSize:48}}>🧾</div>
        <div style={{fontSize:14,color:T.txt3,marginTop:10}}>ยังไม่มีวัตถุดิบในสูตร</div>
        <div style={{fontSize:11,color:T.txt4,marginTop:3}}>กดที่วัตถุดิบในคลังด้านขวาเพื่อเพิ่ม</div>
      </div>
    ):(
      <>
        <div style={{display:"flex",flexDirection:"column",gap:5}}>
          {currentRecipe.map(r=>{
            const ing=INGREDIENTS_DB.find(i=>i.id===r.ingId);
            if(!ing)return null;
            const lineCost=ing.costPerUnit*r.qty;
            const step=(ing.unit==="g"||ing.unit==="ml")?10:1;
            return(
              <div key={r.ingId} style={{background:T.card,borderRadius:8,padding:"8px 12px",display:"flex",alignItems:"center",gap:9,border:`1px solid ${T.border}`}}>
                <div style={{flex:1,minWidth:0}}>
                  <div style={{fontSize:12,fontWeight:600,color:T.txt,whiteSpace:"nowrap",overflow:"hidden",textOverflow:"ellipsis"}}>{ing.name}</div>
                  <div style={{fontSize:10,color:T.txt3}}>฿{ing.costPerUnit.toFixed(3)}/{ing.unit}</div>
                </div>
                <div style={{display:"flex",alignItems:"center",gap:4}}>
                  <button onClick={()=>updateQty(r.ingId,Math.max(0,r.qty-step))} style={{width:26,height:26,background:T.card2,border:`1px solid ${T.border}`,borderRadius:6,color:T.txt2,fontSize:16,cursor:"pointer",display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>−</button>
                  <input type="number" value={r.qty} onChange={e=>updateQty(r.ingId,e.target.value)} min="0"
                    style={{width:62,textAlign:"center",background:T.surface,border:`1px solid ${T.border2}`,borderRadius:6,color:T.accent,fontSize:13,fontWeight:700,padding:"3px 4px",outline:"none"}}/>
                  <span style={{fontSize:10,color:T.txt4,minWidth:18}}>{ing.unit}</span>
                  <button onClick={()=>updateQty(r.ingId,r.qty+step)} style={{width:26,height:26,background:T.card2,border:`1px solid ${T.border}`,borderRadius:6,color:T.txt2,fontSize:16,cursor:"pointer",display:"flex",alignItems:"center",justifyContent:"center",flexShrink:0}}>+</button>
                </div>
                <div style={{minWidth:64,textAlign:"right",fontSize:12,fontWeight:700,color:T.accent}}>฿{lineCost.toFixed(2)}</div>
                <button onClick={()=>removeIng(r.ingId)} style={{width:24,height:24,background:T.dangerBg,border:`1px solid ${T.danger}33`,borderRadius:6,color:T.danger,fontSize:14,cursor:"pointer"}}>×</button>
              </div>
            );
          })}
        </div>

        <div style={{marginTop:12,background:T.card,borderRadius:10,padding:"11px 13px",border:`1px solid ${T.border}`}}>
          <div style={{fontSize:10,fontWeight:700,color:T.txt3,marginBottom:7,textTransform:"uppercase",letterSpacing:0.8}}>สรุปต้นทุน</div>
          {[
            ["วัตถุดิบ",currentCost.raw],
            [`+ ของเสีย (${(settings.wastePct*100).toFixed(0)}%)`,currentCost.raw*settings.wastePct],
            ["+ ค่าแพ็คเกจ",settings.packaging],
            ["+ ค่าแรง",settings.labor],
            ["+ ค่าใช้จ่ายอื่นๆ",settings.other],
            [`+ แพลตฟอร์ม (${(settings.platformPct*100).toFixed(0)}%)`,(currentMenu?.price||0)*settings.platformPct],
          ].filter(([,v])=>v>0).map(([l,v])=>(
            <div key={l} style={{display:"flex",justifyContent:"space-between",padding:"2px 0",fontSize:11}}>
              <span style={{color:T.txt3}}>{l}</span>
              <span style={{color:T.txt2}}>฿{v.toFixed(2)}</span>
            </div>
          ))}
          <div style={{height:1,background:T.border,margin:"8px 0"}}/>
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center"}}>
            <span style={{fontSize:13,fontWeight:700,color:T.txt}}>ต้นทุนรวม</span>
            <span style={{fontSize:17,fontWeight:900,color:T.accentLt}}>฿{currentCost.total.toFixed(2)}</span>
          </div>
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"center",marginTop:5}}>
            <span style={{fontSize:13,fontWeight:700,color:T.txt}}>กำไร / จาน</span>
            <span style={{fontSize:17,fontWeight:900,color:pColor(currentCost.profitPct)}}>
              ฿{currentCost.profit.toFixed(2)} <span style={{fontSize:11,opacity:0.8}}>({currentCost.profitPct.toFixed(1)}%)</span>
            </span>
          </div>
          <div style={{marginTop:8,height:6,background:T.surface,borderRadius:3,overflow:"hidden",border:`1px solid ${T.border}`}}>
            <div style={{height:"100%",width:`${Math.min(100,Math.max(0,currentCost.profitPct))}%`,
              background:`linear-gradient(90deg,${pColor(currentCost.profitPct)},${pColor(currentCost.profitPct)}cc)`,
              borderRadius:3,transition:"width 0.5s"}}/>
          </div>
          <div style={{marginTop:4,fontSize:10,color:pColor(currentCost.profitPct),fontWeight:600}}>{pLabel(currentCost.profitPct)}</div>
        </div>
      </>
    )}
  </div>

  {showIngPanel&&(
    <div style={{width:252,borderLeft:`1px solid ${T.border}`,background:T.surface,display:"flex",flexDirection:"column",flexShrink:0}}>
      <div style={{padding:"10px 10px 7px",borderBottom:`1px solid ${T.border}`}}>
        <div style={{fontSize:11,fontWeight:700,color:T.txt,marginBottom:6}}>🥘 คลังวัตถุดิบ</div>
        <input value={ingSearch} onChange={e=>setIngSearch(e.target.value)} placeholder="ค้นหาวัตถุดิบ..."
          style={{width:"100%",background:T.card,border:`1px solid ${T.border}`,borderRadius:7,padding:"5px 9px",color:T.txt,fontSize:11,outline:"none",boxSizing:"border-box",marginBottom:6}}/>
        <div style={{display:"flex",flexWrap:"wrap",gap:3}}>
          {["ทั้งหมด",...Object.keys(ING_CATS)].map(cat=>(
            <button key={cat} onClick={()=>setIngCategory(cat)} style={{fontSize:9,padding:"2px 6px",borderRadius:20,border:`1px solid ${ingCategory===cat?T.accent:T.border}`,
              cursor:"pointer",fontFamily:"inherit",background:ingCategory===cat?T.accent:T.card2,color:ingCategory===cat?"#fff":T.txt3}}>
              {cat}
            </button>
          ))}
        </div>
      </div>
      <div style={{flex:1,overflowY:"auto",padding:7}}>
        {filteredIngs.map(ing=>{
          const inRecipe=currentRecipe.find(r=>r.ingId===ing.id);
          return(
            <button key={ing.id} onClick={()=>addIngredient(ing)} style={{
              width:"100%",textAlign:"left",background:inRecipe?T.profitBg:T.card,
              border:`1px solid ${inRecipe?T.profit+"66":T.border}`,
              borderRadius:7,padding:"6px 9px",marginBottom:3,
              color:inRecipe?T.profit:T.txt,cursor:"pointer",transition:"all 0.12s",fontFamily:"inherit"}}>
              <div style={{fontSize:11,fontWeight:600,lineHeight:1.3}}>{ing.name}</div>
              <div style={{fontSize:9,color:inRecipe?T.profit:T.txt3,marginTop:1}}>
                ฿{ing.costPerUnit.toFixed(3)}/{ing.unit}{inRecipe?" ✓ เพิ่มแล้ว":""}
              </div>
            </button>
          );
        })}
      </div>
    </div>
  )}
</div>
```

);
}

function SettingsTab({settings,setSettings,currentMenu,showToast}){
const update=(key,val)=>setSettings(prev=>({…prev,[key]:parseFloat(val)||0}));
const ex=25,price=currentMenu?.price||60;
const exTotal=ex*(1+settings.wastePct)+settings.packaging+settings.labor+settings.other+price*settings.platformPct;
return(
<div style={{flex:1,overflowY:“auto”,padding:“16px 20px”,maxWidth:520}}>
<div style={{fontSize:16,fontWeight:800,color:T.txt,marginBottom:2}}>⚙️ ตั้งค่าต้นทุน</div>
<div style={{fontSize:11,color:T.txt3,marginBottom:16}}>ค่าใช้จ่ายเหล่านี้จะถูกเพิ่มในทุกเมนู — บันทึกอัตโนมัติ 💾</div>
<div style={{display:“flex”,flexDirection:“column”,gap:8}}>
{[
{key:“wastePct”,label:”% ของเสีย”,desc:“ความสูญเสียในกระบวนการทำอาหาร”,icon:“🗑️”,suffix:”%”,mul:100},
{key:“packaging”,label:“ค่าแพ็คเกจ / กล่อง”,desc:“กล่อง ถุง อุปกรณ์บรรจุภัณฑ์”,icon:“📦”,suffix:“บาท/เมนู”,mul:1},
{key:“labor”,label:“ค่าแรง”,desc:“ค่าจ้างพ่อครัว + พนักงาน”,icon:“👨‍🍳”,suffix:“บาท/เมนู”,mul:1},
{key:“other”,label:“ค่าใช้จ่ายอื่นๆ”,desc:“ค่าน้ำ ค่าไฟ ค่าเช่า ฯลฯ”,icon:“💡”,suffix:“บาท/เมนู”,mul:1},
{key:“platformPct”,label:”% ค่าธรรมเนียมแพลตฟอร์ม”,desc:“Grab, LINE MAN ฯลฯ”,icon:“🚚”,suffix:”%”,mul:100},
].map(({key,label,desc,icon,suffix,mul})=>(
<div key={key} style={{background:T.card,borderRadius:9,padding:“10px 13px”,border:`1px solid ${T.border}`,display:“flex”,justifyContent:“space-between”,alignItems:“center”}}>
<div>
<div style={{fontSize:12,fontWeight:600,color:T.txt}}>{icon} {label}</div>
<div style={{fontSize:10,color:T.txt3,marginTop:1}}>{desc}</div>
</div>
<div style={{display:“flex”,alignItems:“center”,gap:6}}>
<input type=“number” value={(settings[key]*mul).toFixed(1)} onChange={e=>update(key,parseFloat(e.target.value)/mul)} min=“0” step=“0.1”
style={{width:70,textAlign:“center”,background:T.surface,border:`1px solid ${T.border2}`,borderRadius:7,color:T.accent,fontSize:14,fontWeight:700,padding:“5px 6px”,outline:“none”}}/>
<span style={{fontSize:10,color:T.txt3,minWidth:48}}>{suffix}</span>
</div>
</div>
))}
</div>
<div style={{marginTop:16,background:T.card,borderRadius:10,padding:“12px 14px”,border:`1px solid ${T.border}`}}>
<div style={{fontSize:11,fontWeight:700,color:T.txt3,marginBottom:8}}>ตัวอย่าง: ต้นทุนวัตถุดิบ ฿{ex} จากเมนู ฿{price}</div>
{[[“วัตถุดิบ”,ex],[`+ ของเสีย ${(settings.wastePct*100).toFixed(0)}%`,ex*settings.wastePct],[”+ แพ็คเกจ”,settings.packaging],[”+ ค่าแรง”,settings.labor],[”+ อื่นๆ”,settings.other],[`+ แพลตฟอร์ม ${(settings.platformPct*100).toFixed(0)}%`,price*settings.platformPct]].filter(([,v])=>v>0).map(([l,v])=>(
<div key={l} style={{display:“flex”,justifyContent:“space-between”,fontSize:11,color:T.txt3,padding:“2px 0”}}>
<span>{l}</span><span style={{color:T.txt2}}>฿{v.toFixed(2)}</span>
</div>
))}
<div style={{height:1,background:T.border,margin:“7px 0”}}/>
<div style={{display:“flex”,justifyContent:“space-between”,fontSize:12,fontWeight:700}}>
<span style={{color:T.txt}}>ต้นทุนรวม</span>
<span style={{color:T.accentLt}}>฿{exTotal.toFixed(2)}</span>
</div>
<div style={{display:“flex”,justifyContent:“space-between”,fontSize:12,fontWeight:700,marginTop:4}}>
<span style={{color:T.txt}}>กำไร</span>
<span style={{color:pColor(((price-exTotal)/price)*100)}}>฿{(price-exTotal).toFixed(2)} ({(((price-exTotal)/price)*100).toFixed(1)}%)</span>
</div>
</div>
</div>
);
}

function SummaryTab({allMenuCosts,setSelectedMenu,setActiveTab}){
const [sortBy,setSortBy]=useState(“profitPct”);
const [filterCat,setFilterCat]=useState(“ทั้งหมด”);
const withRecipe=allMenuCosts.filter(m=>m.hasRecipe);
const filtered=withRecipe.filter(m=>filterCat===“ทั้งหมด”||m.cat===filterCat);
const sorted=[…filtered].sort((a,b)=>{
if(sortBy===“profitPct”)return b.profitPct-a.profitPct;
if(sortBy===“profit”)return b.profit-a.profit;
if(sortBy===“cost”)return a.total-b.total;
return b.price-a.price;
});
const avgProfit=filtered.length?filtered.reduce((s,m)=>s+m.profitPct,0)/filtered.length:0;
const noRecipe=allMenuCosts.filter(m=>!m.hasRecipe);
return(
<div style={{flex:1,overflowY:“auto”,padding:“14px 16px”}}>
{withRecipe.length===0?(
<div style={{textAlign:“center”,padding:“60px 24px”}}>
<div style={{fontSize:48}}>📊</div>
<div style={{fontSize:15,color:T.txt3,marginTop:10}}>ยังไม่มีเมนูที่มีสูตร</div>
<div style={{fontSize:12,color:T.txt4,marginTop:4}}>ไปแท็บ “สูตร” แล้วเพิ่มวัตถุดิบในเมนูก่อน</div>
</div>
):(
<>
<div style={{display:“grid”,gridTemplateColumns:“repeat(4,1fr)”,gap:8,marginBottom:12}}>
{[
{l:“เมนูมีสูตร”,v:`${withRecipe.length}`,u:`/ ${allMenuCosts.length}`,c:T.accent},
{l:“กำไรเฉลี่ย”,v:`${avgProfit.toFixed(1)}%`,c:pColor(avgProfit)},
{l:“กำไรสูงสุด”,v:sorted[0]?.name||”-”,u:sorted[0]?`${sorted[0].profitPct.toFixed(0)}%`:””,c:T.profit},
{l:“กำไรต่ำสุด”,v:sorted[sorted.length-1]?.name||”-”,u:sorted[sorted.length-1]?`${sorted[sorted.length-1].profitPct.toFixed(0)}%`:””,c:T.danger},
].map(({l,v,u,c})=>(
<div key={l} style={{background:T.card,borderRadius:9,padding:“10px 12px”,border:`1px solid ${c}44`}}>
<div style={{fontSize:9,color:T.txt3,marginBottom:3,textTransform:“uppercase”,letterSpacing:0.6}}>{l}</div>
<div style={{fontSize:v.length>10?11:18,fontWeight:800,color:c,lineHeight:1.2}}>{v}</div>
{u&&<div style={{fontSize:10,color:T.txt3,marginTop:2}}>{u}</div>}
</div>
))}
</div>
<div style={{display:“flex”,flexWrap:“wrap”,gap:5,marginBottom:10,alignItems:“center”}}>
<span style={{fontSize:11,color:T.txt3}}>เรียง:</span>
{[[“profitPct”,”% กำไร”],[“profit”,“กำไร/จาน”],[“cost”,“ต้นทุน”],[“price”,“ราคา”]].map(([k,l])=>(
<button key={k} onClick={()=>setSortBy(k)} style={{padding:“3px 10px”,borderRadius:20,border:`1px solid ${sortBy===k?T.accent:T.border}`,
cursor:“pointer”,fontSize:11,fontFamily:“inherit”,background:sortBy===k?T.accent:T.card2,color:sortBy===k?”#fff”:T.txt2}}>{l}</button>
))}
<div style={{flex:1}}/>
{[“ทั้งหมด”,…Object.keys(CAT_COLOR)].map(cat=>(
<button key={cat} onClick={()=>setFilterCat(cat)} style={{padding:“2px 8px”,borderRadius:20,border:`1px solid ${filterCat===cat?(CAT_COLOR[cat]||T.accent):T.border}`,
cursor:“pointer”,fontSize:10,fontFamily:“inherit”,background:filterCat===cat?(CAT_COLOR[cat]||T.accent):T.card2,color:filterCat===cat?”#fff”:T.txt2}}>
{cat}
</button>
))}
</div>
<div style={{background:T.card,borderRadius:10,border:`1px solid ${T.border}`,overflow:“hidden”,marginBottom:12}}>
<table style={{width:“100%”,borderCollapse:“collapse”}}>
<thead>
<tr style={{background:T.surface,borderBottom:`1px solid ${T.border}`}}>
{[“เมนู”,“หมวด”,“ราคา”,“ต้นทุน”,“กำไร/จาน”,”% กำไร”,””].map((h,i)=>(
<th key={i} style={{padding:“7px 11px”,textAlign:“left”,fontSize:9,fontWeight:700,color:T.txt3,textTransform:“uppercase”,letterSpacing:0.8}}>{h}</th>
))}
</tr>
</thead>
<tbody>
{sorted.map((m,i)=>(
<tr key={m.id} onClick={()=>{setSelectedMenu(m.id);setActiveTab(“recipe”);}}
style={{borderBottom:`1px solid ${T.border}`,cursor:“pointer”,background:i%2===0?T.card:T.surface+“88”}}
onMouseEnter={e=>e.currentTarget.style.background=T.card2}
onMouseLeave={e=>e.currentTarget.style.background=i%2===0?T.card:T.surface+“88”}>
<td style={{padding:“7px 11px”,fontSize:12,fontWeight:600,color:T.txt}}>{m.name}</td>
<td style={{padding:“7px 11px”}}>
<span style={{fontSize:9,background:(CAT_COLOR[m.cat]||T.accent)+“22”,color:CAT_COLOR[m.cat]||T.accent,padding:“2px 6px”,borderRadius:20,fontWeight:700,border:`1px solid ${(CAT_COLOR[m.cat]||T.accent)}33`}}>{m.cat}</span>
</td>
<td style={{padding:“7px 11px”,fontSize:11,color:T.txt2}}>฿{m.price}</td>
<td style={{padding:“7px 11px”,fontSize:11,fontWeight:700,color:T.accentLt}}>฿{m.total.toFixed(2)}</td>
<td style={{padding:“7px 11px”,fontSize:11,fontWeight:700,color:pColor(m.profitPct)}}>฿{m.profit.toFixed(2)}</td>
<td style={{padding:“7px 11px”}}>
<div style={{display:“flex”,alignItems:“center”,gap:6}}>
<div style={{flex:1,height:4,background:T.surface,borderRadius:2,overflow:“hidden”,minWidth:40,border:`1px solid ${T.border}`}}>
<div style={{height:“100%”,width:`${Math.min(100,Math.max(0,m.profitPct))}%`,background:pColor(m.profitPct),borderRadius:2}}/>
</div>
<span style={{fontSize:11,fontWeight:700,color:pColor(m.profitPct),minWidth:38}}>{m.profitPct.toFixed(1)}%</span>
</div>
</td>
<td style={{padding:“7px 11px”}}>
<span style={{fontSize:9,padding:“2px 7px”,borderRadius:20,fontWeight:700,background:pBg(m.profitPct),color:pColor(m.profitPct),border:`1px solid ${pColor(m.profitPct)}33`}}>
{pLabel(m.profitPct)}
</span>
</td>
</tr>
))}
</tbody>
</table>
</div>
{noRecipe.length>0&&(
<div style={{padding:“10px 12px”,background:T.card,borderRadius:9,border:`1px solid ${T.border}`}}>
<div style={{fontSize:11,color:T.txt3,marginBottom:6}}>⬜ เมนูที่ยังไม่มีสูตร ({noRecipe.length} เมนู)</div>
<div style={{display:“flex”,flexWrap:“wrap”,gap:4}}>
{noRecipe.map(m=>(
<button key={m.id} onClick={()=>{setSelectedMenu(m.id);setActiveTab(“recipe”);}}
style={{fontSize:10,padding:“2px 9px”,borderRadius:20,background:T.card2,border:`1px solid ${T.border}`,color:T.txt3,cursor:“pointer”,fontFamily:“inherit”}}>
{m.name}
</button>
))}
</div>
</div>
)}
</>
)}
</div>
);
}

ReactDOM.createRoot(document.getElementById(“root”)).render(<App/>);
</script>

</body>
</html>
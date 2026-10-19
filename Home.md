Welcome to the help_pages wiki![from flask import Flask, render_template, request, redirect, url_for, flash
import urllib.parse

app = Flask(__name__)
app.secret_key = 'safe_carrier_secret_key'

# أرقام الواتساب الرسمية للمنصة التي زودتنا بها
WHATSAPP_NUMBERS = ["9647710819390", "9647865070017"]

# قاعدة بيانات مؤقتة في الذاكرة (لغرض المحاكاة الاحترافية)
PROVINCES_PRICES = {
    "بغداد": 8000, "البصرة": 4000, "النجف": 7000, "كربلاء": 7000,
    "أربيل": 12000, "الموصل": 12000, "ذي قار": 6000, "ميسان": 6000
}

orders = [
    {
        "id": 1,
        "client_name": "شركة البواسل التجارية",
        "from_location": "أم قصر - ميناء البصرة",
        "to_province": "بغداد",
        "doc_type": "أوراق شحن ومنافيست",
        "status": "قيد المعالجة",
        "price": 8000
    }
]

# 1. الصفحة الرئيسية ولوحة تحكم الإدارة (Dashboard)
@app.route('/')
def admin_dashboard():
    return f"""
    <html>
    <head>
        <title>منصة الناقل الآمن - لوحة التحكم</title>
        <style>
            body {{ font-family: Arial, sans-serif; direction: rtl; text-align: right; background-color: #f4f6f9; padding: 20px; }}
            .container {{ max-width: 1000px; margin: auto; background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }}
            h1, h2 {{ color: #2c3e50; border-bottom: 2px solid #34495e; padding-bottom: 10px; }}
            table {{ width: 100%; border-collapse: collapse; margin-top: 20px; }}
            th, td {{ border: 1px solid #ddd; padding: 12px; text-align: center; }}
            th {{ background-color: #34495e; color: white; }}
            .btn {{ padding: 8px 12px; border: none; border-radius: 4px; color: white; text-decoration: none; cursor: pointer; }}
            .btn-whatsapp {{ background-color: #25D366; font-weight: bold; }}
            .btn-add {{ background-color: #2980b9; display: inline-block; margin-bottom: 15px; }}
            .form-group {{ margin-bottom: 15px; }}
            label {{ display: block; margin-bottom: 5px; font-weight: bold; }}
            input, select {{ width: 100%; padding: 8px; box-sizing: border-box; }}
        </style>
    </head>
    <body>
        <div class="container">
            <h1>🚚 منصة الناقل الآمن لتوصيل الأوراق التجارية</h1>
            <p><strong>مركز العمليات الرئيسي:</strong> من أم قصر إلى كافة المحافظات</p>
            
            <h2>➕ إضافة طلب توصيل جديد</h2>
            <form action="/add-order" method="POST">
                <div class="form-group">
                    <label>اسم العميل / الشركة:</label>
                    <input type="text" name="client_name" required placeholder="مثال: شركة النورس للاستيراد">
                </div>
                <div class="form-group">
                    <label>نوع الوثائق التجارية:</label>
                    <input type="text" name="doc_type" required placeholder="مثال: سندات شحن، فواتير، تصاريح">
                </div>
                <div class="form-group">
                    <label>المحافظة المستهدفة:</label>
                    <select name="to_province">
                        {"".join([f'<option value="{prov}">{prov} ({price} دينار)</option>' for prov, price in PROVINCES_PRICES.items()])}
                    </select>
                </div>
                <button type="submit" class="btn btn-add">تسجيل الشحنة وتوليد البيانات</button>
            </form>

            <h2>📦 الشحنات الحالية والمتابعة</h2>
            <table>
                <tr>
                    <th>رقم الشحنة</th>
                    <th>العميل</th>
                    <th>من</th>
                    <th>إلى</th>
                    <th>نوع الوثيقة</th>
                    <th>التكلفة</th>
                    <th>الحالة</th>
                    <th>تحديث عبر الواتساب</th>
                </tr>
                {"".join([f'''
                <tr>
                    <td>#{order["id"]}</td>
                    <td>{order["client_name"]}</td>
                    <td>{order["from_location"]}</td>
                    <td>{order["to_province"]}</td>
                    <td>{order["doc_type"]}</td>
                    <td>{order["price"]} د.ع</td>
                    <td><span style="color: orange; font-weight: bold;">{order["status"]}</span></td>
                    <td>
                        <a href="/send-whatsapp/{order["id"]}/0" target="_blank" class="btn btn-whatsapp">الرقم 1</a>
                        <a href="/send-whatsapp/{order["id"]}/1" target="_blank" class="btn btn-whatsapp" style="background-color: #128C7E;">الرقم 2</a>
                    </td>
                </tr>
                ''' for order in orders])}
            </table>
        </div>
    </body>
    </html>
    """

# 2. إجراء إضافة الطلب وحساب السعر تلقائياً
@app.route('/add-order', methods=['POST'])
def add_order():
    client_name = request.form.get('client_name')
    doc_type = request.form.get('doc_type')
    to_province = request.form.get('to_province')
    
    price = PROVINCES_PRICES.get(to_province, 5000)
    
    new_order = {
        "id": len(orders) + 1,
        "client_name": client_name,
        "from_location": "أم قصر",
        "to_province": to_province,
        "doc_type": doc_type,
        "status": "قيد التجهيز للخروج مع المندوب",
        "price": price
    }
    orders.append(new_order)
    return redirect(url_for('admin_dashboard'))

# 3. محرك ربط الواتساب وتوليد رسائل التوصيل الفورية
@app.route('/send-whatsapp/<int:order_id>/<int:phone_index>')
def send_whatsapp(order_id, phone_index):
    order = next((o for o in orders if o["id"] == order_id), None)
    if not order:
        return "الطلب غير موجود", 404
    
    # صياغة رسالة احترافية لإرسالها للمندوب أو العميل
    message_text = (
        f"📋 *منصة الناقل الآمن - تفاصيل شحنة أوراق تجارية*\n\n"
        f"🆔 *رقم الطلب:* {order['id']}\n"
        f"🏢 *العميل:* {order['client_name']}\n"
        f"📍 *نقطة الانطلاق:* {order['from_location']}\n"
        f"🗺️ *الوجهة:* محافظة {order['to_province']}\n"
        f"📄 *المستندات:* {order['doc_type']}\n"
        f"💰 *تكلفة التوصيل:* {order['price']} دينار عراقي\n"
        f"⚡ *حالة الطلب:* {order['status']}\n\n"
        f"_تم التوليد تلقائياً عبر نظام إدارة الناقل الآمن._"
    )
    
    encoded_message = urllib.parse.quote(message_text)
    target_phone = WHATSAPP_NUMBERS[phone_index]
    
    # توجيه المستخدم مباشرة إلى رابط واتساب ويب أو التطبيق
    whatsapp_url = f"https://whatsapp.com{target_phone}&text={encoded_message}"
    return redirect(whatsapp_url)

if __name__ == '__main__':
    app.run(debug=True, port=5000)

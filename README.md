from flask import Flask, render_template_string, request, redirect, session, url_for
import random
import re

app = Flask(__name__)
app.secret_key = 'super_secret_key_123'

# Данные пользователей: логин -> пароль
USERS = {
    "student": "1234",
    "student2": "1234",
    "student3": "1234",
    "director": "1234"
}

# Ожидающие одобрения пользователи
PENDING_USERS = {}

# Одобренные пользователи
APPROVED_USERS = {"student", "student2", "student3", "director"}

# Специальности и их предметы
SPECIALTIES = {
    100: ["Инженерия", "Высшая математика", "Физика", "Черчение", "Основы IT", "Механика"],
    200: ["Анатомия", "Биология", "Химия", "Латынь", "Основы медицины", "Физиология"],
    300: ["Экономика", "Бухгалтерский учет", "Финансы", "Статистика", "Менеджмент", "Право"],
    400: ["Иностранный язык", "Лингвистика", "Переводоведение", "Культурология", "Фонетика", "Грамматика"],
    600: ["Психология", "Социология", "Педагогика", "Возрастная психология", "Философия", "Логика"]
}

ALL_SUBJECTS = list(set(subj for subs in SPECIALTIES.values() for subj in subs))

# Данные студентов
STUDENTS = {
    "student": {"group": "К520С9-1", "specialty": "General", "schedule": {}, "consultations": {}, "grades": {}},
    "student2": {"group": "К520С9-2", "specialty": "General", "schedule": {}, "consultations": {}, "grades": {}},
    "student3": {"group": "К520С9-3", "specialty": "General", "schedule": {}, "consultations": {}, "grades": {}}
}

room_ranges = [
    list(range(100, 116)),
    list(range(200, 217)),
    list(range(300, 317)),
    list(range(400, 416))
]

week_days = ["Понедельник", "Вторник", "Среда", "Четверг", "Пятница", "Суббота"]
time_slots = [(8,9),(9,10),(10,11),(11,12),(12,13),(14,15),(15,16),(16,17),(17,18)]

def format_time(t):
    h = int(t)
    m = int((t - h) * 60)
    return f"{h:02d}:{m:02d}"

def get_specialty_code(group_name):
    if not group_name: return None
    match = re.search(r'К(\d+)', group_name)
    if match:
        code = int(match.group(1))
        return (code // 100) * 100
    return None

def generate_group_name(specialty_code=None):
    if specialty_code:
        num = specialty_code + random.randint(0, 99)
    else:
        num = random.choice([100, 200, 300, 400, 600]) + random.randint(0, 99)
    
    letter = random.randint(1, 9)
    suffix = random.randint(1, 3)
    return f"К{num}С{letter}-{suffix}"

def generate_data_for_student(username, specialty_code):
    subjects = SPECIALTIES.get(specialty_code, ["Общий предмет", "Физкультура"])
    
    schedule = {}
    for day in week_days:
        lessons = []
        if day == "Суббота":
            lessons = [(random.choice(subjects), "", "Лекция", None)]
        else:
            count = random.randint(2, 4)
            used_slots = sorted(random.sample(time_slots, min(count, len(time_slots))), key=lambda x: x[0])
            for start, end in used_slots:
                subj = random.choice(subjects)
                room = random.choice(random.choice(room_ranges))
                lessons.append((subj, room, f"{format_time(start)}-{format_time(end)}", start))
        schedule[day] = lessons
    
    consultations = {}
    for day in ["Понедельник", "Вторник", "Среда", "Четверг", "Пятница"]:
        start = random.choice([8, 9, 10, 11, 12, 13, 14, 15])
        room = random.choice(random.choice(room_ranges))
        subj = random.choice(subjects)
        consultations[day] = (subj, room, f"{start}:00-{start+1}:00")
    
    grades = {}
    for subj in subjects:
        max_pz = random.randint(10, 20)
        pz = [random.randint(40, 100) if i < max_pz else None for i in range(20)]
        grades[subj] = {"pz": pz, "max_pz": max_pz}
    
    if username in STUDENTS:
        STUDENTS[username]["schedule"] = schedule
        STUDENTS[username]["consultations"] = consultations
        STUDENTS[username]["grades"] = grades
        STUDENTS[username]["specialty"] = specialty_code

def register_user(username, password):
    if username in USERS or username in PENDING_USERS:
        return False, "Пользователь уже существует"

    if username == "director":
        USERS[username] = password
        if username not in APPROVED_USERS:
            APPROVED_USERS.add(username)
        if username not in STUDENTS:
            STUDENTS[username] = {"group": "Директор", "specialty": "Admin", "schedule": {}, "consultations": {}, "grades": {}}
        return True, "Аккаунт директора создан"
    else:
        PENDING_USERS[username] = password
        return True, "Заявка отправлена на одобрение"

def approve_user(username):
    if username in PENDING_USERS:
        password = PENDING_USERS.pop(username)
        USERS[username] = password
        APPROVED_USERS.add(username)
        
        spec_codes = [100, 200, 300, 400, 600]
        chosen_spec = random.choice(spec_codes)
        
        group = generate_group_name(chosen_spec)
        attempts = 0
        while group in [s["group"] for s in STUDENTS.values()] and attempts < 100:
            group = generate_group_name(chosen_spec)
            attempts += 1
            
        STUDENTS[username] = {"group": group, "specialty": chosen_spec, "schedule": {}, "consultations": {}, "grades": {}}
        generate_data_for_student(username, chosen_spec)
        return True
    return False

def reject_user(username):
    if username in PENDING_USERS:
        del PENDING_USERS[username]
        return True
    return False

# Инициализация данных для старых студентов при запуске
def init_students_data():
    for username in ["student", "student2", "student3"]:
        if not STUDENTS[username]["schedule"]:
            group = STUDENTS[username]["group"]
            spec_code = get_specialty_code(group)
            if not spec_code or spec_code not in SPECIALTIES:
                spec_code = 100
            generate_data_for_student(username, spec_code)

init_students_data()

CHAT = []
NOTIFICATIONS = ["Добро пожаловать в систему колледжа!"]

STYLE = """
<style>
body{
    margin:0;
    font-family: Inter, system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
    background: url('https://images.macrumors.com/article-new/2025/07/iOS-26-CarPlay-Wallpaper-10.jpeg') no-repeat center center fixed;
    background-size: cover;
    color:#e5e7eb;
    line-height:1.5;
}
.container{
    padding:30px;
    margin:90px auto 40px auto;
    max-width:1100px;
}
.glass{
    background:rgba(255,255,255,0.08);
    border-radius:20px;
    backdrop-filter:blur(14px);
    padding:22px;
    margin:18px 0;
    box-sizing:border-box;
}
input,textarea,button{
    width:100%;
    padding:10px;
    border-radius:10px;
    border:none;
    margin-top:6px;
    box-sizing:border-box;
}
/* Улучшенная таблица оценок */
.table-wrap {
    overflow-x: auto;
    margin-top: 20px;
}
table{
    width:100%;
    border-collapse:separate;
    border-spacing:0;
    font-size: 14px;
    table-layout:auto;
    min-width: 1200px;
    border-radius:14px;
    overflow: hidden;
}
th{
    background:rgba(255,255,255,0.2);
    padding:12px 8px;
    font-weight:700;
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}
td{
    padding:10px 8px;
    border:1px solid rgba(255,255,255,0.15);
    text-align:center;
    word-wrap:break-word;
    font-size: 13px;
}
tr:nth-child(even) td {
    background: rgba(255,255,255,0.03);
}
tr:hover td{
    background:rgba(255,255,255,0.1);
}
.navbar{
    position:fixed;
    top:10px;
    left:50%;
    transform:translateX(-50%);
    display:flex;
    gap:10px;
    padding:10px 14px;
    border-radius:50px;
    background:rgba(255,255,255,0.12);
    backdrop-filter:blur(20px);
    z-index:999;
    flex-wrap:wrap;
}
.navbar a{
    color:#fff;
    text-decoration:none;
    padding:8px 14px;
    border-radius:20px;
    font-weight:500;
    white-space:nowrap;
}
.navbar a:hover{
    background:rgba(255,255,255,0.2);
}
.rightpanel{
    position:fixed;
    right:20px;
    bottom:20px;
    width:240px;
    display:flex;
    flex-direction:column;
    gap:10px;
    z-index: 100;
}
.search{
    position:fixed;
    right:20px;
    bottom:260px;
    width:240px;
    display:flex;
    flex-direction:column;
    gap:10px;
    z-index: 100;
}
.glass a{
    color:white;
    text-decoration:none;
    display:block;
    padding:10px;
    border-radius:12px;
}
.glass a:hover{
    background:rgba(255,255,255,0.12);
}
.action-buttons { display: flex; gap: 10px; align-items: center; }
.action-btn {
    width: 40px; height: 40px; border-radius: 50%; border: 2px solid rgba(255,255,255,0.5);
    background: transparent; cursor: pointer; display: flex; align-items: center; justify-content: center;
    font-size: 20px; text-decoration: none; transition: all 0.2s ease; color: white;
}
.action-btn:hover { transform: scale(1.15); background: rgba(255,255,255,0.1); }
.approve-btn:hover { border-color: #4ade80; color: #4ade80; background: rgba(74, 222, 128, 0.1); }
.reject-btn:hover { border-color: #f87171; color: #f87171; background: rgba(248, 113, 113, 0.1); }

.group-list, .student-list { list-style: none; padding: 0; margin: 0; }
.group-item, .student-item {
    padding: 15px; margin: 10px 0; background: rgba(255,255,255,0.1); border-radius: 12px;
    cursor: pointer; transition: background 0.2s, transform 0.2s;
    display: flex; justify-content: space-between; align-items: center;
}
.group-item:hover, .student-item:hover { background: rgba(255,255,255,0.2); transform: translateX(5px); }
.view-btn {
    padding: 8px 16px; background: rgba(255,255,255,0.2); border-radius: 8px;
    text-decoration: none; color: white; transition: background 0.2s; display: inline-block; margin: 5px;
}
.view-btn:hover { background: rgba(255,255,255,0.3); }
.contact-info {
    margin-top: 20px; padding: 15px; background: rgba(255,255,255,0.05);
    border-radius: 12px; font-size: 13px; line-height: 1.6;
}
.search-result-card {
    background: rgba(255,255,255,0.15); padding: 20px; border-radius: 15px;
    margin-top: 20px; border: 1px solid rgba(255,255,255,0.3);
}
.search-info-row { margin: 10px 0; font-size: 16px; }
.search-actions { display: flex; gap: 10px; margin-top: 15px; flex-wrap: wrap; }
.search-stat { margin-top: 15px; font-size: 14px; opacity: 0.8; font-style: italic; }

.public-header { text-align: center; margin-bottom: 30px; }
.public-nav { display: flex; justify-content: center; gap: 15px; margin-bottom: 20px; }
.public-btn {
    padding: 10px 20px; background: rgba(255,255,255,0.2); border-radius: 20px;
    color: white; text-decoration: none; font-weight: 600; transition: background 0.2s;
}
.public-btn:hover { background: rgba(255,255,255,0.3); }
.group-select-container {
    margin: 20px 0; padding: 15px; background: rgba(0,0,0,0.3); border-radius: 12px;
}
select {
    width: 100%; padding: 12px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.3);
    background: rgba(255,255,255,0.1); color: white; font-size: 16px; cursor: pointer;
}
option { background: #333; color: white; }

/* Левая панель информации */
.left-panel {
    position: fixed;
    left: 0;
    top: 0;
    bottom: 0;
    width: 300px;
    background: rgba(0, 0, 0, 0.4);
    backdrop-filter: blur(15px);
    padding: 30px 20px;
    overflow-y: auto;
    z-index: 90;
    border-right: 1px solid rgba(255,255,255,0.1);
}
.left-panel h2 { font-size: 18px; margin-top: 0; color: #fff; border-bottom: 1px solid rgba(255,255,255,0.3); padding-bottom: 10px; }
.left-panel h3 { font-size: 16px; margin-top: 20px; color: #e0e0e0; }
.left-panel p, .left-panel li { font-size: 13px; line-height: 1.6; color: #ccc; }
.left-panel ul { padding-left: 20px; }
</style>
"""

LEFT_PANEL_CONTENT = """
<div class='left-panel'>
    <h2>Обучение в колледже</h2>
    <p>В нашем колледже студенты получают не только теоретические знания, но и практические навыки, которые помогают уверенно чувствовать себя в будущей профессии.</p>
    <p>Образовательные программы направлены на развитие профессиональных компетенций и включают изучение профильных дисциплин, работу с современными технологиями и выполнение реальных практических заданий.</p>
    
    <h3>Что изучают студенты</h3>
    <p>В зависимости от выбранной специальности студенты углублённо изучают:</p>
    <ul>
        <li>информационные технологии и программирование</li>
        <li>математику, физику и прикладные науки</li>
        <li>экономику и основы бизнеса</li>
        <li>инженерные и технические дисциплины</li>
        <li>гуманитарные и социальные науки</li>
    </ul>

    <h3>Практика и развитие навыков</h3>
    <p>Большое внимание уделяется практике:</p>
    <ul>
        <li>лабораторные и проектные работы</li>
        <li>стажировки на предприятиях и в организациях</li>
        <li>участие в конкурсах и профессиональных чемпионатах</li>
        <li>работа над реальными проектами</li>
    </ul>

    <h3>Возможности для студентов</h3>
    <p>Студенты колледжа получают:</p>
    <ul>
        <li>актуальные знания, востребованные на рынке труда</li>
        <li>опыт работы с современным оборудованием и программами</li>
        <li>подготовку к дальнейшему обучению в вузах</li>
        <li>развитие самостоятельности и профессионального мышления</li>
    </ul>

    <h3>Почему это важно</h3>
    <p>Колледж — это первый шаг к профессии. Здесь формируется база, которая помогает не просто получить диплом, а реально понимать свою специальность и уверенно двигаться дальше — в работу или высшее образование.</p>
</div>
"""

def get_nav_for_user(username):
    if username == "director":
        return """<div class='navbar'><a href='/'>Главная</a><a href='/schedule'>Расписание</a><a href='/consultations'>Консультации</a><a href='/grades'>Оценки</a><a href='/materials'>Материалы</a><a href='/admin'>Панель директора</a><a href='/logout'>Выход</a></div>"""
    else:
        return """<div class='navbar'><a href='/'>Главная</a><a href='/schedule'>Расписание</a><a href='/consultations'>Консультации</a><a href='/grades'>Оценки</a><a href='/materials'>Материалы</a><a href='/logout'>Выход</a></div>"""

def get_right_panel_for_user(username):
    if username == "director":
        return """<div class='rightpanel glass'><a href='/faq'>❓ FAQ</a><a href='/notifications-director'>📢 Оповещение кураторам</a><a href='/notifications'>🔔 Уведомления</a></div><div class='search glass'><form action='/director-search' method='GET'><input name='q' placeholder='Поиск студента/группы'></form></div>"""
    else:
        return """<div class='rightpanel glass'><a href='/faq'>❓ FAQ</a><a href='/chat'>💬 Чат с куратором</a><a href='/notifications'>🔔 Уведомления</a></div><div class='search glass'><form action='/search'><input name='q' placeholder='Поиск раздела'></form></div>"""

@app.route('/search')
def search():
    q = request.args.get('q', '').lower()
    routes = {
        "главная": "/", "расписание": "/schedule", "консультации": "/consultations",
        "оценки": "/grades", "материалы": "/materials", "faq": "/faq",
        "чат": "/chat", "уведомления": "/notifications"
    }
    found = False
    for k, v in routes.items():
        if k in q:
            return redirect(v)
    
    # Если ничего не найдено - показываем ошибку
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)
    
    error_html = f"""
    <div class='container' style='margin-top:90px;'>
        <div class='glass'>
            <h2>Ничего не найдено</h2>
            <p>Раздел по запросу "<b>{request.args.get('q', '')}</b>" не найден.</p>
            <p>Попробуйте ввести: "расписание", "оценки", "чат" и т.д.</p>
            <a href='/' class='view-btn'>На главную</a>
        </div>
    </div>
    """
    # Для обычных пользователей добавляем левую панель
    if username != 'director':
        return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + error_html
    else:
        return STYLE + nav + right_panel + error_html

@app.route('/director-search')
def director_search():
    if 'user' not in session or session['user'] != 'director': return redirect('/login')
    query = request.args.get('q', '').strip()
    if not query: return redirect('/admin')
    
    nav = get_nav_for_user('director')
    right_panel = get_right_panel_for_user('director')
    
    found_users = []
    query_lower = query.lower()
    for user, data in STUDENTS.items():
        if user == 'director': continue
        group = data.get('group', '')
        if query_lower in user.lower() or query_lower in group.lower():
            found_users.append((user, data))
    
    html = "<div class='container' style='margin-top:90px;'><h1>Результаты поиска</h1>"
    if not found_users:
        html += f"<div class='glass'><p>Ничего не найдено по запросу '{query}'</p><a href='/admin'>Назад в панель</a></div>"
    else:
        for user, data in found_users:
            group = data.get('group', 'Нет группы')
            password = USERS.get(user, 'Неизвестен')
            group_count = sum(1 for u, d in STUDENTS.items() if d.get('group') == group and u != 'director')
            
            html += f"""
            <div class='search-result-card'>
                <h2 style='margin-top:0;'>{user}</h2>
                <div class='search-info-row'><strong>Группа:</strong> {group}</div>
                <div class='search-info-row'><strong>Пароль:</strong> {password}</div>
                <div class='search-stat'>В этой группе всего студентов: {group_count}</div>
                <div class='search-actions'>
                    <a href='/grades/student/{user}' class='view-btn'>📊 Оценки</a>
                    <a href='/schedule/group/{group}?source=search' class='view-btn'>📅 Расписание группы</a>
                    <a href='/consultations/group/{group}?source=search' class='view-btn'>💬 Консультации группы</a>
                </div>
            </div>
            """
    html += "</div>"
    return STYLE + nav + right_panel + html

@app.route('/public-schedule')
def public_schedule():
    groups = sorted(list(set(d['group'] for d in STUDENTS.values() if d['group'] != 'Директор')))
    selected_group = request.args.get('group', groups[0] if groups else '')
    
    schedule_data = {}
    if selected_group:
        for u, d in STUDENTS.items():
            if d['group'] == selected_group:
                schedule_data = d.get('schedule', {})
                break
    
    html = f"""
    <div class='container' style='margin-top:100px;'>
        <div class='public-header'>
            <h1>Публичное расписание колледжа</h1>
            <div class='public-nav'>
                <a href='/login' class='public-btn'>Вход</a>
                <a href='/register' class='public-btn'>Регистрация</a>
            </div>
        </div>
        
        <div class='glass'>
            <h2>Выберите группу</h2>
            <div class='group-select-container'>
                <form method='GET' action='/public-schedule'>
                    <select name='group' onchange='this.form.submit()'>
                        {''.join([f"<option value='{g}' {'selected' if g == selected_group else ''}>{g}</option>" for g in groups])}
                    </select>
                </form>
            </div>
        </div>
        
        {render_schedule_content(selected_group, schedule_data) if selected_group else "<div class='glass'>Выберите группу для просмотра расписания</div>"}
    </div>
    """
    return STYLE + html

def render_schedule_content(group_name, schedule):
    if not schedule:
        return "<div class='glass'>Расписание для этой группы пока пусто или формируется.</div>"
    
    html = f"<div class='glass'><h2>Расписание группы: {group_name}</h2></div>"
    for day, lessons in schedule.items():
        html += f"<div class='glass'><h3>{day}</h3>"
        if not lessons:
            html += "<p>Пар нет</p>"
        else:
            for item in lessons:
                subj, room, time = item[0], item[1], item[2]
                room_display = room if room else "—"
                html += f"<p style='border-bottom:1px solid rgba(255,255,255,0.1); padding:8px 0;'>{time} | <b>{subj}</b> — кабинет {room_display}</p>"
        html += "</div>"
    return html

@app.route('/login', methods=['GET','POST'])
def login():
    if request.method=='POST':
        username = request.form.get('username', '')
        password = request.form.get('password', '')
        if USERS.get(username) == password:
            session['user'] = username
            return redirect('/')
        return STYLE+"<div class='container'><div class='glass'><h2>Ошибка</h2><p>Неверное имя пользователя или пароль</p><a href='/login'>Назад</a></div></div>"

    contact_info = """
    <div class='contact-info'>
        <strong>📞 Контакты для связи:</strong><br>
        Телефон директора: +7 116 116 67 52<br>
        Почта колледжа: college@mail.com
    </div>
    """
    # Убрали LEFT_PANEL_CONTENT из страницы входа
    return STYLE+f"""<div class='container'><div class='glass'><h2>Вход</h2>
    <form method='post'>
        <input name='username' placeholder='Имя пользователя'>
        <input name='password' type='password' placeholder='Пароль'>
        <button>Войти</button>
    </form>
    <p style='margin-top:15px;'>Нет аккаунта? <a href='/register' style='color:#fff;text-decoration:underline;'>Зарегистрироваться</a></p>
    <div style="margin-top:20px; text-align:center;">
        <a href='/public-schedule' class='public-btn' style='display:inline-block; width:auto;'>👀 Посмотреть расписание групп</a>
    </div>
    """ + contact_info + """
    </div></div>"""

@app.route('/register', methods=['GET','POST'])
def register():
    if request.method=='POST':
        username = request.form.get('username', '')
        password = request.form.get('password', '')
        confirm_password = request.form.get('confirm_password', '')

        if not username or not password:
            return STYLE+"<div class='container'><div class='glass'><h2>Ошибка</h2><p>Заполните все поля</p><a href='/register'>Назад</a></div></div>"
        if password != confirm_password:
            return STYLE+"<div class='container'><div class='glass'><h2>Ошибка</h2><p>Пароли не совпадают</p><a href='/register'>Назад</a></div></div>"

        success, message = register_user(username, password)
        if success:
            if username == "director":
                return STYLE+f"""<div class='container'><div class='glass'><h2>Успешно!</h2><p>{message}</p><a href='/login' style='display:inline-block;margin-top:10px;padding:10px 20px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;text-decoration:none;'>Войти</a></div></div>"""
            else:
                return STYLE+f"""<div class='container'><div class='glass'><h2>Заявка отправлена!</h2><p>{message}</p><p>Дождитесь одобрения от директора.</p><a href='/login' style='display:inline-block;margin-top:10px;padding:10px 20px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;text-decoration:none;'>На вход</a></div></div>"""
        else:
            return STYLE+f"<div class='container'><div class='glass'><h2>Ошибка</h2><p>{message}</p><a href='/register'>Назад</a></div></div>"

    contact_info = """
    <div class='contact-info'>
        <strong>📞 Контакты для связи:</strong><br>
        Телефон директора: +7 116 116 67 52<br>
        Почта колледжа: college@mail.com
    </div>
    """
    # Убрали LEFT_PANEL_CONTENT из страницы регистрации
    return STYLE+f"""<div class='container'><div class='glass'><h2>Регистрация</h2>
    <form method='post'>
        <input name='username' placeholder='Придумайте имя пользователя'>
        <input name='password' type='password' placeholder='Придумайте пароль'>
        <input name='confirm_password' type='password' placeholder='Подтвердите пароль'>
        <button>Зарегистрироваться</button>
    </form>
    <p style='margin-top:15px;'>Уже есть аккаунт? <a href='/login' style='color:#fff;text-decoration:underline;'>Войти</a></p>
    <div style="margin-top:20px; text-align:center;">
        <a href='/public-schedule' class='public-btn' style='display:inline-block; width:auto;'>👀 Посмотреть расписание групп</a>
    </div>
    """ + contact_info + """
    </div></div>"""

@app.route('/')
def index():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)
    
    content = """
    <div class='container' style='margin-top:90px;'>
        <div class='glass'><h2>О колледже</h2><p>Мы новый, современный колледж!<br>Где студентов научать программированию молодые и опытные преподаватели, с новым, улучшенным оборудованием для студентов и современной техникой обучения.<br><br>Так-же мы предоставляем бесплатные ноутбуки студентам за счет колледжа для комфортной учебы <font><3</font></p></div>
        <div class='glass'><h3>Контакты</h3><p>Номер телефона директора для связи: <br> +7 116 116 67 52</p><p> Почта колледжа: <br> college@mail.com</p></div>
    </div>
    """
    
    if username == 'director':
        return STYLE + nav + right_panel + content
    else:
        return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + content

@app.route('/schedule')
def schedule_page():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    all_groups = sorted(list(set(d['group'] for d in STUDENTS.values() if d['group'] != 'Директор')))
    
    if username == "director":
        html = "<div class='container' style='margin-top:90px;'><h1>Расписание</h1>"
        html += "<div class='glass'><h2>Выберите группу</h2>"
        html += "<ul class='group-list'>"
        for group in all_groups:
            html += f"<li class='group-item' onclick=\"window.location.href='/schedule/group/{group}'\"><span>{group}</span> <span style='opacity:0.6;font-size:0.8em;'>→</span></li>"
        html += "</ul></div></div>"
        return STYLE + nav + right_panel + html

    student_data = STUDENTS.get(username, {})
    current_group = student_data.get("group", "")
    schedule = student_data.get("schedule", {})
    
    options = "".join([f"<option value='{g}' {'selected' if g == current_group else ''}>{g}</option>" for g in all_groups])
    
    html = f"""
    <div class='container' style='margin-top:90px;'>
        <h1>Расписание</h1>
        <div class='glass'>
            <h3>Моя группа: {current_group}</h3>
            <p>Посмотреть расписание другой группы:</p>
            <div class='group-select-container' style='margin:0; padding:10px 0; background:none;'>
                <select onchange="if(this.value) window.location.href='/schedule/group/'+this.value">
                    <option value="" disabled>Выберите группу...</option>
                    {options}
                </select>
            </div>
        </div>
        {render_schedule_content(current_group, schedule)}
    </div>
    """
    return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + html

@app.route('/schedule/group/<group_name>')
def schedule_group(group_name):
    if 'user' not in session: return redirect('/login')
    username = session['user']
    source = request.args.get('source', '')
    
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    target_username = None
    for user, data in STUDENTS.items():
        if data["group"] == group_name:
            target_username = user
            break

    if not target_username:
        msg = "<div class='container'><div class='glass'><h2>Ошибка</h2><p>Группа не найдена</p><a href='/schedule'>Назад</a></div></div>"
        if username == 'director': return STYLE + nav + right_panel + msg
        else: return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + msg

    schedule = STUDENTS[target_username].get("schedule", {})
    
    back_link = f"<a href='/schedule' style='display:inline-block;margin-top:15px;padding:10px 20px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;text-decoration:none;'>← Назад к списку групп</a>"
    if source == 'search' and username == 'director':
        back_link = f"<a href='/director-search?q={group_name}' style='display:inline-block;margin-top:15px;padding:10px 20px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;text-decoration:none;'>← Назад к поиску</a>"

    html = f"<div class='container' style='margin-top:90px;'><h1>Расписание группы {group_name}</h1>"
    html += render_schedule_content(group_name, schedule)
    html += back_link + "</div>"
    
    if username == 'director': return STYLE + nav + right_panel + html
    else: return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + html

@app.route('/consultations')
def consultations_page():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    if username == "director":
        groups = sorted(list(set(d['group'] for d in STUDENTS.values() if d['group'] != 'Директор')))
        html = "<div class='container' style='margin-top:90px;'><h1>Консультации</h1>"
        html += "<div class='glass'><h2>Выберите группу</h2>"
        html += "<ul class='group-list'>"
        for group in groups:
            html += f"<li class='group-item' onclick=\"window.location.href='/consultations/group/{group}'\"><span>{group}</span> <span style='opacity:0.6;font-size:0.8em;'>→</span></li>"
        html += "</ul></div></div>"
        return STYLE + nav + right_panel + html

    consultations = STUDENTS.get(username, {}).get("consultations", {})
    html="<div class='container' style='margin-top:90px;'><h1>Консультации</h1>"
    if not consultations:
        html += "<div class='glass'>Консультации еще не назначены.</div>"
    else:
        for day,data in consultations.items():
            subj,room,time=data
            html+=f"<div class='glass'><h3>{day}</h3><p>{time} | {subj} — кабинет {room}</p></div>"
    
    if username == 'director': return STYLE + nav + right_panel + html + "</div>"
    else: return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + html + "</div>"

@app.route('/consultations/group/<group_name>')
def consultations_group(group_name):
    if 'user' not in session: return redirect('/login')
    username = session['user']
    if username != "director": return redirect('/consultations')

    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    target_username = None
    for user, data in STUDENTS.items():
        if data["group"] == group_name:
            target_username = user
            break
            
    if not target_username:
        return STYLE+nav+right_panel+"<div class='container'><div class='glass'><h2>Ошибка</h2><p>Группа не найдена</p><a href='/consultations'>Назад</a></div></div>"

    consultations = STUDENTS[target_username].get("consultations", {})
    html = f"<div class='container' style='margin-top:90px;'><h1>Консультации группы {group_name}</h1>"
    if not consultations:
        html += "<div class='glass'>Консультации еще не назначены.</div>"
    else:
        for day,data in consultations.items():
            subj,room,time=data
            html+=f"<div class='glass'><h3>{day}</h3><p>{time} | {subj} — кабинет {room}</p></div>"

    html += f"<a href='/consultations' style='display:inline-block;margin-top:15px;padding:10px 20px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;text-decoration:none;'>← Назад к списку групп</a>"
    html += "</div>"
    return STYLE+nav+right_panel+html

@app.route('/grades')
def grades_page():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    if username == "director":
        groups_map = {}
        for user, data in STUDENTS.items():
            if user == "director": continue
            g = data.get("group", "Без группы")
            if g not in groups_map: groups_map[g] = []
            groups_map[g].append(user)
        
        html = "<div class='container' style='margin-top:100px;'><h1>Оценки</h1>"
        html += "<div class='glass'><h2>Список групп</h2>"
        html += "<ul class='group-list'>"
        for group in sorted(groups_map.keys()):
            count = len(groups_map[group])
            html += f"<li class='group-item' onclick=\"window.location.href='/grades/group/{group}'\"><span>{group}</span> <span style='opacity:0.6;font-size:0.8em;'>({count} чел.) →</span></li>"
        html += "</ul></div></div>"
        return STYLE+nav+right_panel+html

    student_grades = STUDENTS.get(username, {}).get("grades", {})
    if not student_grades:
        msg = "<div class='container'><div class='glass'><h2>Нет оценок</h2></div></div>"
        return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + msg

    html="<div class='container' style='margin-top:100px;'><h1>Мои оценки</h1><div class='glass table-wrap'><table>"
    html+="<tr><th>Предмет</th>"
    for i in range(1,21): html+=f"<th>ПЗ.{i}</th>"
    html+="<th>Контрольная точка</th><th>Итог</th></tr>"

    for subj,data in student_grades.items():
        html+=f"<tr><td>{subj}</td>"
        pz=data["pz"]
        filled=[x for x in pz if x is not None]
        for v in pz:
            html+=f"<td>{v if v else ''}</td>"
        avg = int(sum(filled)/len(filled)) if filled else 0
        html+=f"<td>{avg}</td><td>{avg}</td></tr>"

    html+="</table></div></div>"
    return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + html

@app.route('/grades/group/<group_name>')
def grades_group_list(group_name):
    if 'user' not in session or session['user'] != 'director':
        return redirect('/grades')
    
    nav = get_nav_for_user('director')
    right_panel = get_right_panel_for_user('director')
    
    students_in_group = [u for u, d in STUDENTS.items() if d.get('group') == group_name and u != 'director']
    
    html = f"<div class='container' style='margin-top:100px;'><h1>Группа {group_name}</h1>"
    html += "<div class='glass'><h2>Студенты</h2>"
    html += "<ul class='student-list'>"
    for student in sorted(students_in_group):
        html += f"<li class='student-item' onclick=\"window.location.href='/grades/student/{student}'\"><span>{student}</span> <span style='opacity:0.6;font-size:0.8em;'>→</span></li>"
    html += "</ul>"
    html += f"<a href='/grades' style='display:inline-block;margin-top:15px;padding:10px 20px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;text-decoration:none;'>← Назад к группам</a>"
    html += "</div></div>"
    
    return STYLE+nav+right_panel+html

@app.route('/grades/student/<student_username>')
def grades_student(student_username):
    if 'user' not in session: return redirect('/login')
    username = session['user']
    if username != "director": return redirect('/grades')

    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    if student_username not in STUDENTS:
        return STYLE+nav+right_panel+"<div class='container'><div class='glass'><h2>Ошибка</h2><p>Студент не найден</p><a href='/grades'>Назад</a></div></div>"

    student_grades = STUDENTS[student_username].get("grades", {})
    group = STUDENTS[student_username].get("group", "Неизвестная группа")

    html=f"<div class='container' style='margin-top:100px;'><h1>Оценки: {student_username}</h1>"
    html += f"<div class='glass' style='margin-bottom:20px;'><strong>Группа:</strong> {group}</div>"
    
    if not student_grades:
        html += "<div class='glass'>Нет данных об оценках</div>"
    else:
        html+="<div class='glass table-wrap'><table>"
        html+="<tr><th>Предмет</th>"
        for i in range(1,21): html+=f"<th>ПЗ.{i}</th>"
        html+="<th>Контрольная точка</th><th>Итог</th></tr>"

        for subj,data in student_grades.items():
            html+=f"<tr><td>{subj}</td>"
            pz=data["pz"]
            filled=[x for x in pz if x is not None]
            for v in pz:
                html+=f"<td>{v if v else ''}</td>"
            avg = int(sum(filled)/len(filled)) if filled else 0
            html+=f"<td>{avg}</td><td>{avg}</td></tr>"
        html+="</table></div>"
    
    back_link = f'/grades/group/{group}' if group != "Неизвестная группа" else '/grades'
    html += f"<a href='{back_link}' style='display:inline-block;margin-top:15px;padding:10px 20px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;text-decoration:none;'>← Назад</a>"
    html += "</div>"
    return STYLE+nav+right_panel+html

@app.route('/materials')
def materials():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)
    
    html="<div class='container' style='margin-top:90px;'><h1>Материалы</h1>"
    
    if username == "director":
        all_subs = set()
        for subs in SPECIALTIES.values(): all_subs.update(subs)
        for s in sorted(all_subs): html+=f"<div class='glass'>{s}</div>"
    else:
        subs = STUDENTS.get(username, {}).get("schedule", {})
        user_subjects = set()
        for day_lessons in subs.values():
            for lesson in day_lessons:
                user_subjects.add(lesson[0])
        if not user_subjects: user_subjects = ["Общие материалы"]
        for s in sorted(user_subjects): html+=f"<div class='glass'>{s}</div>"
            
    if username == 'director': return STYLE + nav + right_panel + html + "</div>"
    else: return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + html + "</div>"

@app.route('/faq')
def faq():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)
    content = "<div class='container'><div class='glass'><h2>FAQ</h2><b>1. Какие документы нужны для поступления?</b><br>Паспорт, аттестат/диплом, фото, заявление и иногда медсправка — зависит от колледжа.<br><br><b>2. Как получить место в общежитии?</b><br>Подать заявку при поступлении через деканат/куратора.<br><br><b>3. Как начисляется стипендия?</b><br>По успеваемости — обычно нужен минимум без &#34;хвостов&#34;.<br><br><br>Если есть дополнительные вопросы то свяжитесь с куратором через чат, он вам со вем поможет! :3</div></div>"
    
    if username == 'director': return STYLE + nav + right_panel + content
    else: return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + content

@app.route('/chat',methods=['GET','POST'])
def chat():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    if username == "director": return redirect('/')

    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    if request.method=='POST':
        msg = request.form.get('msg', '')
        if msg: CHAT.append(msg)
    msgs="".join([f"<div class='glass'>{m}</div>" for m in CHAT[-10:]])
    content = f"<div class='container'><h2>Чат с куратором для вопросов</h2>{msgs}<form method='post'><textarea name='msg'></textarea><button>Отправить</button></form></div>"
    return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + content

@app.route('/notifications')
def notifications():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)
    content = """
    <div class='container'>
        <div class='glass'>
            <h2>Уведомления</h2>
            <div class='glass' style='margin-top:20px;text-align:center;opacity:0.8;'>🔕 Сейчас у тебя нет уведомлений :с</div>
        </div>
    </div>
    """
    if username == 'director': return STYLE + nav + right_panel + content
    else: return STYLE + LEFT_PANEL_CONTENT + nav + right_panel + content

@app.route('/notifications-director', methods=['GET', 'POST'])
def notifications_director():
    if 'user' not in session: return redirect('/login')
    username = session['user']
    if username != "director": return redirect('/')

    nav = get_nav_for_user(username)
    right_panel = get_right_panel_for_user(username)

    message_sent = False
    if request.method == 'POST':
        msg = request.form.get('message', '')
        if msg:
            NOTIFICATIONS.append(f"📢 Оповещение от директора: {msg}")
            message_sent = True

    html = """
    <div class='container'>
        <div class='glass'>
            <h2>📢 Оповещение кураторам</h2>
            <p>Отправьте важное сообщение всем кураторам</p>
    """
    if message_sent:
        html += "<div class='glass' style='background:rgba(74,222,128,0.2);margin-top:15px;'>Сообщение успешно отправлено!</div>"

    html += """
            <form method='post' style='margin-top:20px;'>
                <textarea name='message' placeholder='Введите текст оповещения...' rows='5' style='width:100%;padding:15px;border-radius:12px;border:none;background:rgba(255,255,255,0.1);color:white;resize:vertical;'></textarea>
                <button type='submit' style='margin-top:15px;padding:12px 24px;background:rgba(255,255,255,0.2);border-radius:10px;color:white;border:none;cursor:pointer;font-weight:600;'>Отправить оповещение</button>
            </form>
            <div class='glass' style='margin-top:25px;'>
                <h3>Последние оповещения</h3>
    """
    director_notifications = [n for n in NOTIFICATIONS if "📢 Оповещение от директора" in n][-5:]
    if director_notifications:
        for notif in reversed(director_notifications):
            html += f"<div style='padding:10px;margin:8px 0;background:rgba(255,255,255,0.05);border-radius:8px;'>{notif}</div>"
    else:
        html += "<p style='opacity:0.7;'>Пока нет отправленных оповещений</p>"

    html += "</div></div></div>"
    return STYLE+nav+right_panel+html

@app.route('/logout')
def logout():
    session.clear()
    return redirect('/login')

@app.route('/admin')
def admin_panel():
    if 'user' not in session: return redirect('/login')
    if session['user'] != 'director':
        return STYLE+get_nav_for_user(session['user'])+get_right_panel_for_user(session['user'])+"<div class='container'><div class='glass'><h2>Доступ запрещён</h2><p>Только директор может управлять пользователями.</p><a href='/'>На главную</a></div></div>"

    nav = get_nav_for_user('director')
    right_panel = get_right_panel_for_user('director')

    html = "<div class='container' style='margin-top:90px;'><h1>Панель директора</h1>"

    html += "<div class='glass'><h2>Заявки на одобрение</h2>"
    if PENDING_USERS:
        for username in PENDING_USERS:
            html += f"""
            <div style='display:flex;justify-content:space-between;align-items:center;padding:10px;margin:5px 0;background:rgba(255,255,255,0.1);border-radius:10px;'>
                <span>{username}</span>
                <div class='action-buttons'>
                    <a href='/approve/{username}' class='action-btn approve-btn' title='Одобрить'>✓</a>
                    <a href='/reject/{username}' class='action-btn reject-btn' title='Отклонить'>✗</a>
                </div>
            </div>
            """
    else:
        html += "<p>Нет заявок на одобрение</p>"
    html += "</div>"

    html += "<div class='glass'><h2>Одобренные пользователи</h2>"
    if APPROVED_USERS:
        for username in sorted(APPROVED_USERS):
            if username == 'director': continue
            group = STUDENTS.get(username, {}).get("group", "Неизвестная группа")
            html += f"<div style='padding:10px;margin:5px 0;background:rgba(255,255,255,0.1);border-radius:10px;'>{username} — Группа: {group}</div>"
    else:
        html += "<p>Пока нет одобренных пользователей</p>"
    html += "</div>"

    return STYLE+nav+right_panel+html+"</div>"

@app.route('/approve/<username>')
def approve(username):
    if 'user' not in session or session['user'] != 'director': return redirect('/login')
    if approve_user(username):
        NOTIFICATIONS.append(f"Пользователь {username} был одобрен директором!")
        return redirect('/admin')
    return redirect('/admin')

@app.route('/reject/<username>')
def reject(username):
    if 'user' not in session or session['user'] != 'director': return redirect('/login')
    if reject_user(username):
        NOTIFICATIONS.append(f"Заявка пользователя {username} была отклонена.")
        return redirect('/admin')
    return redirect('/admin')

if __name__=='__main__': 
    app.run(debug=True)

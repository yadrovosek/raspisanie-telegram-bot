# Telegram-бот учебного расписания

Бот показывает учебное расписание на день или неделю и позволяет выбрать подгруппу. Данные загружаются из API расписания при каждом запросе.

## Запуск на Windows

1. Установи Python 3.11 или новее.
2. Создай бота у `@BotFather` в Telegram командой `/newbot` и скопируй выданный токен.
3. В этой папке открой PowerShell и выполни:

   ```powershell
   py -m venv .venv
   .venv\Scripts\python.exe -m pip install -r requirements.txt
   Copy-Item .env.example .env
   notepad .env
   ```

4. В `.env` укажи токен, код группы и базовый URL API:

   ```text
   BOT_TOKEN=токен_от_BotFather
   SCHEDULE_GROUP=код_группы
   SCHEDULE_API_URL=https://example.com/origins
   ```

   Укажи адрес своего источника расписания вместо примера. Бот ожидает JSON API с методами `get_now` и `get_rasp_student`.

5. Запусти бота:

   ```powershell
   .\.venv\Scripts\python.exe main.py
   ```

Пока окно PowerShell открыто, бот работает. Напиши ему `/start`, чтобы увидеть меню.

## Команды

- `/today` — пары на сегодня.
- `/tomorrow` — пары на завтра.
- `/thisweek` (или `/week`) — расписание на текущую учебную неделю.
- `/nextweek` — расписание на следующую неделю.
- `/day 1` — расписание на выбранный день; 1 — понедельник, 7 — воскресенье. Можно написать название, например `/day пятница`.
- `/subgroup` — выбрать все занятия, 1-ю или 2-ю подгруппу.
- `/help` — список команд.

Настройки хранятся локально в `.env`. Этот файл исключён из Git.

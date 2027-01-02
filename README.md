# School Planner 2.0: user manual

School Planner reads your school emails, puts the dates into a Google Calendar and reminds your family in Telegram.

**Contents**

1. [What it does](#1-what-it-does)
2. [Before you start](#2-before-you-start)
3. [Set up, step by step](#3-set-up-step-by-step)
   - [Groq key](#groq-key)
4. [Every day](#4-every-day)
5. [Reading the calendar](#5-reading-the-calendar)
6. [To-dos and muting](#6-to-dos-and-muting)
7. [Add, change, delete](#7-add-change-delete)
8. [When the planner asks you something](#8-when-the-planner-asks-you-something)
9. [Settings](#9-settings)
10. [The planner in a browser](#10-the-planner-in-a-browser)
11. [Family members](#11-family-members)
12. [Something is wrong](#12-something-is-wrong)
13. [Privacy and leaving](#13-privacy-and-leaving)
- [Quick reference](#quick-reference)

---

## 1. What it does

School email goes in. Calendar events and reminders come out. You talk to the planner in a private chat in Telegram.
If your planner offers it, you can also use the **family portal**, a web page for your family: see
[The planner in a browser](#10-the-planner-in-a-browser). Reminders always arrive in Telegram.

| Role | Can |
|---|---|
| **admin** | everything, including settings, members and waiting emails |
| **caregiver** | see the schedule, tick off to-dos, mute, add, change and delete events |
| **viewer** | see the week ahead, and change their own notifications |

It never changes or deletes your emails. With Google sign-in it can only reach the calendar it made itself. With a
shared calendar it can only reach the calendar you shared.

## 2. Before you start

Setting up takes about 20 minutes. A computer helps for the Google parts. Have these ready:

- [ ] **Telegram** on your phone.
- [ ] **A new Gmail used only for school mail.** The planner reads everything in it, so don't use your own.
- [ ] **2-Step Verification** turned on for that new Gmail, so that you can create an app password.
- [ ] **A Google account for the calendar.** Your own is fine.
- [ ] **A free Groq key** (optional, strongly recommended). [How to get one](#groq-key).
- [ ] For each child: school, grade, class and teacher.
- [ ] The email addresses the school and clubs write from.

## 3. Set up, step by step

In each step the planner asks a question and you answer with a message or a button. **‹ Back** returns to the step
before. You can stop at any time and send `/setup` later to carry on.

### Step 1. Ask for a family

1. Open the planner's bot in Telegram and send `/start`.
2. Tap **Set up a new family**, then type a name or use the one offered.
3. Wait. The person who runs the planner approves it, and the bot tells you.
4. Read what is stored about you, then tap **✅ I agree**.
5. Send `/setup`.

### Step 2. Time zone

Tap your city, or send the name of your time zone, such as `Europe/Paris`.

### Step 3. Schools and activities

Send one message for each school or club, as `Name | email addresses`: the addresses it sends email from. For example:

```text
Oak School | @oakschool.example, coach@example.com
```

- `@oakschool.example` means anyone with an address at that domain. Use it only for a domain that belongs to the school.
  For gmail.com and similar, send the full address.
- No email, for example a school or club that only uses Telegram? Send just its name, **without `|`**:
  `Chess Club`. To get its events in, forward its messages to the bot (see [Add, change, delete](#7-add-change-delete)).
- Sending the same name again replaces its email addresses.

Tap **Done** when all are in.

### Step 4. Children

<img src="images/setup-children.png" width="300" alt="The bot asks for a child, with an example">

Send one message for each child. The first line is the first name. The other lines are optional:

```text
Robin
grade: 3
class: 3B
teachers: Ms. Lee
groups: choir, soccer
ignore: pizza lunch
include: grade 4 choir
```

- **grade, class, teachers, groups** pick your child's date when an email lists several.
- **ignore** is for things to leave out. **include** is for things to always add.
- With more than one school, the planner asks which one. A child at two schools has a profile for each: send the
  name again and pick the other school.
- To change a child, send the same name with only the lines to change.

Tap **Done**.

### Step 5. Parents' addresses

Send the addresses the parents forward school mail from, separated by spaces. Mail from them counts for all your
schools. Tap **Skip** if you won't forward by hand.

### Step 6. The school mailbox

1. Send the address of the new Gmail.
2. In that Gmail's Google Account, open **Security**, turn on **2-Step Verification**, then open
   **App passwords** and create one.
3. Send the 16 letters to the bot. It deletes your message at once.

Google's help: [2-Step Verification](https://support.google.com/accounts/answer/185839), [app passwords](https://support.google.com/accounts/answer/185833).

The planner checks that it can open the mailbox. Then it shows the **forwarding guide**, which is step 10 below. You
can do it now or later from **⚙️ Settings → 📬 Email → Forwarding guide**.

### Step 7. Calendar

**The easy way: Google sign-in (beta).** If you see **🔗 Connect Google Calendar (beta)**:

1. Tap it, read what it means, tap **✅ I agree**, then **Open Google**.
2. Allow the calendar permission.
3. On the page you land on, tap **Back to Telegram** and press **Send**. The link works for 10 minutes.
4. The planner makes a calendar called **School Planner** in your account. Share it with your family in Google
   Calendar.

**Or share a calendar of yours.** On a computer, in Google Calendar, open the calendar's settings:

1. Under **Share with specific people**, add the address the bot shows you, with **Make changes to events**.
2. Put the code the bot shows you into the calendar's name or description, and save.
3. Under **Integrate calendar**, copy the **Calendar ID** and send it to the bot.

Google's help: [share your calendar](https://support.google.com/calendar/answer/37082).

### Step 8. Your Groq key

Send your key, or tap **Skip: use the shared key**. [Why it is worth having, and how to get one](#groq-key).

### Step 9. Family portal

Should your family also use the planner as a [web page](#10-the-planner-in-a-browser)? Tap **✅ Enable** or **Not now**.
Away from home, which is the only way in for members, it also needs outside access from the person who runs your
planner, and your family's own switch under **⚙️ Settings → 🔒 Privacy & data**. You can change your answer later. This
question is left out if your planner has no browser pages, or the person who runs it switched them off for your family.

### Step 10. Forwarding school mail

You can have the school write to the new Gmail directly. If school mail comes to your own address, forward it. The
bot's forwarding guide has your addresses ready to copy. It is done in your own Gmail, on a computer.

**Forward only school mail.** Never choose "Forward a copy of incoming mail": your personal mail would go to the
planner.

1. ⚙️ **Settings → See all settings → Forwarding and POP/IMAP → Add a forwarding address**: add the school Gmail.
2. Gmail emails a code to that mailbox. In the bot, tap **Get Gmail's confirmation code**, paste the code into the
   same Gmail page and press **Verify**.
3. Leave **Disable forwarding** selected. The filter does the forwarding.
4. In Gmail's search box, open **Show search options**. Put the school senders into **From**, separated by `OR`.
5. Press **Create filter**, tick **Forward it to**, choose the school Gmail, and press **Create filter**.

The filter only catches new emails. Forward older ones by hand. You can also skip the filter and forward each school
email by hand, from a parent's address you gave in step 5.

Google's help: [forwarding](https://support.google.com/mail/answer/10957), [filters](https://support.google.com/mail/answer/6579).

### Step 11. Did it work?

The bot says **All set**. It checks the mailbox every 15 minutes (your administrator may set it longer) and, the first time, reads the last 3 days of mail.
Tap **📅 Today** or **🗓 Week** to see what is on the calendar. An email from a sender you didn't list is not read: it
waits for you under **📭 Waiting emails**.

## Groq key

<img src="images/setup-groq.png" width="300" alt="The bot asks for your Groq key">

Groq is the AI company whose service reads your school emails. Without a key of your own, your family uses a shared
key.

**Why get your own**

- Your family has its own limits, so other families can't use them up. The shared key's free limits run out fast,
  and then your emails wait.
- Your emails are processed under your own Groq account and settings.
- **🤖 Suggestions** for waiting emails work only with your own key.

**Get one** (free, about 2 minutes)

1. Open <https://console.groq.com/keys> and sign up or sign in.
2. Press **Create API Key** and give it a name, such as `school planner`.
3. Copy the key. It starts with `gsk_`. Groq shows it only once.
4. Recommended: in Groq's settings, under **Data Controls**, turn on **Zero Data Retention**.
5. Send the key to the bot: during setup at the Groq step, or later under
   **⚙️ Settings → 📅 Calendar & AI → Groq key**.

The bot deletes your message and stores the key encrypted. Never send it to anyone else.

Groq's own pages: [getting started](https://console.groq.com/docs/quickstart),
[what Groq does with your data](https://console.groq.com/docs/your-data),
[free limits](https://console.groq.com/docs/rate-limits).

**If it is refused:** copy it again with nothing missing, or create a new key. To go back to the shared key, open
**Groq key** again and tap **Skip**.

## 4. Every day

<img src="images/home.png" width="300" alt="The home screen"> <img src="images/today.png" width="300" alt="The message for today">

Three buttons are always under the typing box: **📅 Today**, **🗓 Week** and **🏠 Menu**. `/menu` opens the home screen
too. **❓ Help** has a **📖 Manual** button that opens this page.

| On the home screen | Shows |
|---|---|
| **📅 Today**, **🌙 Tomorrow** | that day |
| **🗓 Week** | the next 7 days |
| **🗓 Month** | the next 30 days |
| **🗓 Year** | the next 12 months |
| **🔎 Dates** | any dates: send one, or two like `Jan 5 - Feb 10`. A past date needs its year |

**Messages the planner sends by itself**

| Message | When (you can change it, see below) | Who gets it |
|---|---|---|
| Today | 06:00, Monday to Friday | admins, caregivers |
| Tomorrow | 19:30, Sunday to Thursday | admins, caregivers |
| The week ahead | Sunday 18:00 | admins, caregivers, viewers |

**Your own settings.** Tap **⏰ Notifications** on the home screen to change the time and days of your messages, how
far ahead to-dos are listed, whether cancelled events show, or to pause them. This changes only what you get.
Until you change a setting you follow the family's, which an admin sets. A setting you changed is marked **✏️ yours**
and no longer follows the family's changes to it. Tap **↩ Follow the family** to go back.

A day with nothing on it gets no message. **⚡ School update** comes at once when an email changes something for today
or tomorrow.

**🚨 Urgent school email** goes to admins, caregivers and the family group as soon as a new email from a listed school
or parent address speaks of a lockdown or an evacuation, of an early pickup or a closure today, or of school being closed
tomorrow. The planner only matches words, in English, French, Russian and Ukrainian, in the subject and text, not in
attachments, so it can miss one or raise one for a drill. Keep the school's own alerts on. For a ticked language (see
[Settings](#9-settings)) it also says in English what the words are about.

**The family group.** To get the messages in a family chat, add the bot to the group and send `/link_group` there.
Everyone in the group can read what the bot posts, also someone you removed from the family. To stop it, tap
**👥 Unlink the Telegram group** under **⚙️ Settings → 👧 Kids & schools**.

In a school email, "today", "tomorrow" and weekday names are counted from when the email was sent.

## 5. Reading the calendar

<img src="images/week.png" width="300" alt="The next 7 days">

| You see | It means |
|---|---|
| **ACTION –** | something to do, a few days before it is due |
| **DEADLINE –** | the last day to do it |
| **NO SCHOOL –** | no school that day |
| **EARLY DISMISSAL** | school ends earlier; the time is in the title |
| **CHECK –** or ❓ | the planner isn't sure. Check the school's email |
| **CANCELLED** | the school called it off. See [Cancelled events](#cancelled-events) |
| **DONE –** | a to-do you ticked off |
| **FYI –** | nothing for your children to do or attend |
| ⚠️ | early pickup or no school, or two things at the same time |
| 📝 | a to-do |
| 🔕 | muted |

A reminder that only says school runs as usual adds nothing to the calendar.

**When the school changes a date**, the planner moves the event. If you had changed that event by hand, it asks you
first. **When you delete an event, it stays deleted**, even if the school writes about it again.

### Cancelled events

When you **ask** for a schedule, in the bot or in the family portal, a cancelled event is always there, struck through
and marked **(cancelled)**, without the things to bring.

The messages the planner sends by itself (the morning message, the evening message and the Sunday week ahead) **leave
cancelled events out** unless you switch them on under **⏰ Notifications**. It is off at first.

Two warnings don't depend on that switch: **⚡ School update**, when an email cancels something for today or tomorrow,
and **🚨 Urgent school email**. A muted or **FYI** event gets no ⚡ message, except a muted early dismissal. If you had
changed the event by hand, the planner asks you about it instead.

## 6. To-dos and muting

**Mark a to-do done**

1. Tap **✅ To-dos** (or send `/action_done`).
2. Tap the item. It gets **DONE** in the calendar. **↩ Undo** takes that back.

`/actions` lists the to-dos coming up.

**A cancelled to-do** leaves the list of things to do and is shown under **Completed**, struck through and marked
**(cancelled)**. That is not the same as **DONE –**, a to-do you ticked off: a cancelled one has no **Done** and no
**Undo**.

**Mute an event** you don't want to hear about

1. Tap **🔕 Mute** (or send `/event_mute`).
2. Tap the event.

A muted event is left out of the daily and weekly messages. It stays in the calendar and still shows, with 🔕, when
you ask. Early dismissals are still announced. Muting counts for the whole family. To bring one back, tap
**🔕 Muted** at the bottom of that list, then **🔔 Unmute**.

## 7. Add, change, delete

<img src="images/add-event.png" width="300" alt="Add event: what is it?">

Admins and caregivers, in the private chat.

**Add by hand**

1. Tap **➕ Add event**.
2. Choose **📅 Event**, **👕 Dress-up day**, **🏖 No school**, **🏃 Early dismissal** or **📝 To-do**.
3. Answer: who, title, date, time, repeat, place, what to bring.
4. Check the summary and tap **✅ Save**.

**Weekly events.** At "Does it happen again?" tap **Every week**, pick the days, then the last date. Tap the day
before one of the next three school breaks, or the day that break ends, or type a date. An event that ends before the
next break moves with it if the break's dates change; another date stays as you chose it.

A question or draft left unanswered for an hour is dropped. Start it again.

**Add from a message.** Type or forward a message to the bot, however short, or send it a picture, a PDF, a Word, PowerPoint or Excel file, or a calendar
invite (up to 20 MB, up to 10 messages at once).

1. The bot reads it and shows what it understood. Nothing is written yet.
2. Tap **✅ Add all**, or **Choose** to tick some and then **✅ Add ticked**.

A typed message is handled the same as a forwarded one. While the bot waits for your answer, such as in **Add event**,
setup or settings, what you type is that answer. Messages in the family group are not read.

It reads anything with a date or a time, personal plans too, not only school events. "Today", "tomorrow" and weekday
names count from when the message was first sent, in English, French, Russian and Ukrainian. For an hour that could be
morning or evening, such as "from 8 to 9", it shows **❓** and both readings. A time already gone today shows **❓ That
time has already passed**.

**If there is not enough to add**, because it finds no date, or a change or cancellation matches nothing, it asks what
you would like to do. When it shows a single item, **🧭 Use wizard** under it offers the same choices:

| Button | What happens |
|---|---|
| **➕ Add event** | it asks only for what is missing. Check the summary, change the title, date or time there, and tap **✅ Save** |
| **✏️ Edit event** | pick the event; a new date or time from your message is filled in. Tap **✅ Save** to keep it |
| **🗑 Delete event** | pick the event, then confirm |
| **✖ Cancel** | nothing changes |

**Edit** and **Delete** list the coming events that match by name or day, with **Show all** for the rest.

For a weekly event, **📆 End date** under the preview sets its last day before you add it, with the same break
buttons. **✏️ Edit event → Change the end date** has them too. If an old message gives no end date and its break is
already over, the event starts on its next day from today on. While it reads, the bot shows **🤔 Thinking…**.

You can forward reminders too, such as "practice this week as usual, none on 1 January". The preview says what each part
would do:

| The preview says | It means |
|---|---|
| **✖ Cancel** | that one date is cancelled when you tap **✅ Add all**; the other weeks stay |
| **🔁 Change** | the event on the calendar is changed when you tap **✅ Add all** |
| **Already on the calendar** | nothing is added |
| **Already past** | the date has gone; nothing is added |
| **⚠️ I can't find what to change** | nothing is on the calendar that day, or more than one event fits. Nothing changes |
| **⚠️ Every date is already past** | nothing is added |

**Change an event:** tap **✏️ Edit event**, pick it, change the fields, tap **✅ Save**.

**Delete an event:** tap **🗑 Delete event**, pick it, tap **🗑 Yes, delete**. For a weekly event you can delete one date
or **All from now on**.

## 8. When the planner asks you something

### 📭 Waiting emails

<img src="images/waiting.png" width="300" alt="Waiting emails with suggestions">

An email from a sender you haven't listed is not read until you say so. So is an email whose sender can't be verified,
marked ⚠️: its address can be faked. You get one reminder in the evening when something new is waiting.

Tap **📭 Waiting emails** (or send `/held`). Admins only.

| Button | Does |
|---|---|
| a number | opens the email and shows how it starts |
| ✅ | reads it, this once |
| ⭐ | reads it and always reads that sender |
| ⏭ | skips this email |
| 🚫 | skips it and everything else from that sender |

**▶ One by one** shows one email at a time with **◀ Prev** and **Next ▶**. **☰ List** goes back.

### 🤖 Suggestions

<img src="images/email.png" width="300" alt="One email with its suggestion"> <img src="images/apply-all.png" width="300" alt="Apply all suggestions">

The AI can suggest what to do with a waiting email, and for which child and school. You need
[your own Groq key](#groq-key). The first time, the bot asks before it sends anything. It sends the sender, the
subject, the first part of the text and the names of files to Groq. It does not send the files.

**One email:** open it and tap **🤖 Suggest**, then **🤖 Apply: …** or any other button.

**All of them:**

1. Under the list, tap **🤖 Suggest for all**. From 10 emails it warns you first, because checking uses your key's
   limits. **⏹ Stop** ends it.
2. 👉 marks the suggested button under each email.
3. Tap **🤖 Apply all suggestions**. It lists up to 10, each with what will happen.
4. Tap **✅ Apply**.

Nothing is decided until you tap. A suggestion can be wrong: check the address before you choose ⭐ or 🚫. If your
key reaches its limit, **🤖 Continue** appears.

### 📇 Senders: change your mind

<img src="images/senders.png" width="300" alt="The Senders screen">

Tap **📇 Senders** on the home screen. It has **⭐ Always read**, **👪 Parents**, **🚫 Always skip** and **⏭ Skipped**.

- Open a list and tap a number to move that sender or **🗑 Remove from the list**.
- **➕ Add a sender**: send an address, or a whole domain like `@oakschool.example`.
- Under **⏭ Skipped**, tap **↩** and a number to make that email wait again.

### Two things at once

"⚠️ Robin has two things on …": tap **Going:** and the one your child goes to, or **Both**.

### The school changed an event you edited

Tap **Use the school's** or **Keep mine**.

### A document it can't open

When an email links a document the planner can't open, it asks for it. **Reply to that message** with the file or a
photo, or forward it to the school Gmail.

### Weekly events and breaks

| It says | Tap |
|---|---|
| 🔁 Added, and the email gave no end date | **Keep this** or **Another end date** |
| 🔁 It ends soon. Continue after the break? | **Continue** or **Let it end** |
| 🔁 One of its last three dates is tomorrow | **Change the end date** or **Let it end** (no more reminders) |
| 🔁 The school's email changes or stops it | **Yes, change all** / **Yes, stop it**, or **Keep as it is** |
| 🏖 The school's break differs from yours | **Use the school's** or **Keep mine** |

## 9. Settings

<img src="images/settings.png" width="300" alt="The settings screen">

Admins only. Tap **⚙️ Settings** or send `/settings`.

### 👧 Kids & schools

**Kids**, **Schools** and **Family name**. **🌐 Browser access** turns [the browser pages](#10-the-planner-in-a-browser)
on or off for your family, if your planner offers them. **🏖 Breaks** shows each school's coming breaks with their
dates. Those marked *(default)* are usual dates. Tap a school to change them:

- **✏️** changes the dates of a break. **🗑 Remove** deletes one you or the school added.
- With more than one school, a saved break can be for **that school only** or **All schools**.
- **➕ Add a break**: send `Name | first day | last day`, such as `Winter break | 21 Dec | 3 Jan`.
- **Fall**, **Winter**, **Spring** switch a usual date on or off for that school. Winter is on at first, and summer
  is always on. **Default dates** changes the usual dates, for every year.
- A break, your own or a usual one, lasts at most 100 days.

### 📬 Email

**Mailbox**, **📇 Senders**, **📭 Waiting emails**, **Forwarding guide** and **Gmail's confirmation code**.

**🕒 Last check** shows when your mailbox was last looked in and whether it worked, and below it how often that happens.
Your administrator sets how often: every 15 minutes, 30 minutes, hour or 3 hours. **Check now** looks at once, and tells
you what it found. One mailbox can be checked once in 5 minutes. Only family admins see this.

**🌍 Translate to English:** emails in English, French, Russian or Ukrainian are all read, and the language is found by
itself. Tap **French**, **Russian** or **Ukrainian** to choose which of them are turned into English; at first only French.

- **Ticked:** the title is English with the school's title after it, such as `Museum trip (Sortie au musée)`. Details are English.
- **Not ticked:** everything stays in the email's language.
- It is for the whole family and for new emails. Events already on the calendar keep their text.

### 📅 Calendar & AI

**Calendar**, **Groq key**, **Time zone**.

- **From a shared calendar to Google sign-in:** tap **🔗 Connect Google Calendar (beta)**. Upcoming events the planner
  added are copied into the School Planner calendar.
- **From Google sign-in to sharing:** tap **🔌 Share a calendar instead**. Best is to share the School Planner calendar
  itself, so nothing needs copying.

After a copy, the old calendar still has those events: hide it in Google Calendar.

### ⏰ Notifications

These are the family's settings: they reach everyone who has not changed them under their own **⏰ Notifications** on
the home screen. The family group always follows them.

- **Apply family settings to everyone** clears the changes people made for themselves, yours too. It names them and asks
  you to confirm.
- **↩ Use the default times** appears when your family chose its own times. It goes back to the planner's default ones.
- A time that has passed today starts on its next day, and the screen says when.

- The time and days of each message: tap the buttons, or type `07:00 mon tue wed` or `off`.
- **To-do days ahead**: how far ahead the morning message lists to-dos.
- **Cancelled events**: whether the automatic morning and evening messages (and the week ahead) show them. Off unless
  you switch it on. See [Cancelled events](#cancelled-events).
- **Pause messages**: for a day, a week, two weeks, a month, or until a date. School updates and "two things at once"
  questions still come, and emails are still read. Urgent emails always come. Someone who resumes or pauses for
  themselves keeps their own choice. Admin reminders about waiting emails and ending events follow the family's pause.

### 🔒 Privacy & data

**📝 My agreement**, **🗑 Delete family** and, if your planner offers it, **🌍 Enable family portal**: see
[The planner in a browser](#10-the-planner-in-a-browser).

## 10. The planner in a browser

You can also use the planner as a web page, on a phone or a computer. Telegram stays where reminders arrive.

**It is there only when all of these are on.** If not, you see no button for it.

1. The family portal is on for your family. You choose at [step 9 of setup](#step-9-family-portal); the person who runs
   your planner can turn it on or off. Away from home, which is the only way in for members, also needs that person's
   own switch for outside access, and step 2.
2. An admin of your family turns on **⚙️ Settings → 🔒 Privacy & data → 🌍 Enable family portal**. It is also under
   **🏡 My families**. Read the notice first: the pages travel through Cloudflare, a US company, and so does anything an
   admin types there, passwords and keys included.
3. If you belong to more than one family that has the browser pages, each of them has it turned on.

### Signing in

1. Tap **🌐 Open in browser** on the home screen, or send `/portal`.
2. Tap the button in the bot's message, or open the address it shows and type the code.
3. Tick **This is my own device** only if it is yours. A shared computer is then signed out sooner.

A code works once, for 5 minutes. **Never give it to anyone:** it opens the planner as you. **Sign out** on the page ends
that one browser. Once a code no longer works, the bot takes its message out of the chat.

### Away from home: the sign-in message and confirming

This applies only when your family turned on use away from home.

- **A message at every sign-in from outside** names the browser, the country and the time. If it wasn't you, press
  **Not me**: every browser is signed out. If it was you,
  press **It was me**; nothing changes. Either way the message is then taken out of the chat. An admin can switch these
  messages off under **⚙️ Settings → 🔒 Privacy & data → 🛡 New sign-in alerts**; they are on to start with.
- **Some changes wait for your yes in Telegram.** The page says "Confirm this in Telegram. It waits 5 minutes." and the bot
  sends you **Confirm** and **Not me**. Press **Confirm** only if you just did it yourself. **Not me** changes nothing and
  signs out every browser.

| Waits for a yes | Does not |
|---|---|
| Making someone an admin, or an invite link for an admin | Other role changes and invites, removing a member |
| Accepting anyone who asked to join | Refusing them |
| Replacing the mailbox or its password, the calendar, or your Groq key; removing the key | The first one, during setup |
| Deleting the family | |

  Your family's other admins are told what was confirmed. An invite link for a new admin comes to you in Telegram only. **Connect Google** is finished in Telegram, not on the page.
- **A family admin stays signed in from outside for at most a day**, and is signed out after 2 hours without use.
- **Too many wrong codes** from one network address block it for 7 days, also for people at home, who reach this address
  through the same network. The person who runs your planner can lift it.
- **A mailbox password, calendar or key entered in a browser** is checked at most 10 times an hour.

### Who is signed in

- **Signed-in browsers**, in the menu behind the person icon, lists your own, each with **Sign out**.
- A family admin also sees **Signed in now** at the bottom of **Family**: every member's browsers, at home or outside, the
  country and when. The network address is not shown there.

### What you can do there

| Page | What it is for | Who |
|---|---|---|
| **Today** | what to do, bring and wear; today and tomorrow; two things at once; the school's changes to events you edited | admin, caregiver |
| **Calendar** | events and to-dos together, by [day, week, month or year](#the-calendar-page), or your own dates; muted events, with **Unmute** | admin, caregiver; a viewer sees the next 7 days |
| **To-dos** | overdue, coming and completed: the next 30 days to start with, or another range | admin, caregiver |
| **Inbox** | **Waiting** and **Skipped** emails, and the **Senders** lists | admin |
| **Add from a message** | paste a message, or choose a file or photo; a button on Today, Calendar and To-dos | admin, caregiver |
| **Notifications** | **My notifications**: your own message times, to-do days, cancelled events, pause | everyone |
| **Family** | members, roles, invitations and requests to join | admin |
| **Settings**, **Setup** | the family's settings, mailbox, calendar and key | admin |
| **My families** | add, rename and delete families | admin |

On a phone, the bar at the bottom holds the main pages and **More** the rest. For an admin, **Inbox** carries the number
of emails waiting. The **Account** button (top right) has **Signed-in browsers**, the theme (**Auto**, **Light** or
**Dark**) and **Sign out**. On a wider screen the theme button is in the top bar. The browser's own bar takes the same
light or dark colour.

With more than one child, a button at the top of Today, Calendar and To-dos picks whose events you see, and the choice
stays as you move between the three.

Today, Calendar and To-dos have the same top. On all three:

- **Day**, **Week**, **Month** and **Year**, on Today and Calendar, show that view of [the calendar](#the-calendar-page).
- **Next 7 days**, **Next 30 days** and **Next 12 months**, on To-dos, pick a range.
- **Search & filter** opens the search, the lists to narrow by and **From** and **To** for your own dates (on Today
  they take you to the calendar). It is already open while one of them is in use,
  apart from a child picked at the top.
- **Tap a title** to open or change the event.
- A row shows the time, the title and, in small print, the place and what to bring. The bin deletes; on a phone, tap the
  title and delete it there.
- **Done** ticks a to-do off. To write a comment first, tap **Add comment**. A to-do and its deadline are ticked together.
- **Completed** lists what was ticked off, and [cancelled to-dos](#6-to-dos-and-muting), to those who may tick off.
- **Undo** brings it back. **Delete** asks you first.
- **Search** looks through titles, descriptions, places, things to bring, children's and schools' names and comments.
  Then press **Find**. On Calendar, once you have picked a view or a date, it looks inside that; otherwise it covers the
  last 30 days and the next 11 months.
- **Child** and **School** narrow the list, where your family has more than one. **Reset filters** clears them all.
- **Back** from an event, and saving it, return to the same view, dates and filters.

**Today** reads from the top:

- **No school** and **early dismissal** come first, with their day.
- **Now** and **Next** say what is on and what starts next, except on a day with one of those two.
- **To do, bring, wear** holds the to-dos, and one line of what to bring. A class is listed once, under its day.
- A class that is over is dimmed and marked **Ended**. **Done at** in a day's heading is when its last class ends.
- After the last class, **Tomorrow** comes first and today's list is folded under it.
- Beside the schedule on a wide screen (1024 pixels or more), and under it on a narrower one: **Next 7 days**, a line a
  day to tap, and for an admin **Inbox**, how many emails wait. Questions to answer are counted there too.
- A day with nothing on names the next thing coming that week and, if you may add events, offers **Add event**. Empty
  lists on Calendar and To-dos offer it too.

#### The calendar page

**Calendar** shows events and to-dos together. A to-do is on the day it is due, marked **To-do**. A cancelled item is
struck through and marked **(cancelled)**.

| View | Shows |
|---|---|
| **Day** | one date |
| **Week** | 7 days from the chosen date, today to start with |
| **Month** | the calendar month |
| **Year** | 365 days from the chosen date |

- One line holds **‹**, the dates on show, **›**, **Today** and **Day** to **Year**; on a narrow screen it wraps.
  **‹** and **›** step by one day, week, month or year. **Today** comes back.
- **Search & filter** also holds **Go to**, to jump to a date.
- **Type** shows only events, to-dos, **CHECK –**, **NO SCHOOL**, cancelled or muted items.
- On a wide screen (1200 pixels or more) a week and a month have seven columns. Narrower screens list the days one under
  another. In the columns and in the month view, tap the title for **Done** and **Delete**.
- Viewers see only the next 7 days.
- Past events are shown, but can't be opened or changed.
- A to-do you ticked off is under **Completed**. A cancelled to-do is on its day and under **Completed**.

**Add event** and **Add from a message** work as in Telegram: you see what was found and choose before anything is added.
The **Add / Edit / Delete** questions and **🧭 Use wizard** are in Telegram only.

Comments are seen in the browser only, not in Telegram or Google Calendar, and are deleted after a year.

#### Inbox, Settings and Setup

In **Inbox**, each waiting email has **Read** and **Skip**; **Always…** opens **Always read** and **Always skip**.

**Settings** has five tabs: **Kids & schools** (also breaks and the family's name), **Email**, **Calendar & AI**,
**Notifications** and **Privacy & access**. Fill in the form and press **Save**. **Edit** and **Remove** are beside each
item; removing asks first. A password or key is never shown back: the page only says that it is saved. On
**Kids & schools**, **Breaks** and **Usual break dates** are closed until you tap them. **New sign-in alerts** can be
switched off under **Privacy & access**.

<img src="images/portal-settings.png" width="600" alt="Settings in the browser, the Kids & schools tab">

**Setup** has the same steps as Telegram, one page each: time zone, schools and activities, children, parents'
addresses, school mailbox, calendar, AI key and family portal. You can start in one and finish in the other. **Not now**
on the last page turns browser access off and signs you out there.

<img src="images/portal-setup.png" width="600" alt="Step 2 of setup in the browser">

**My families** lists your families, with **Rename** and **Members**, **Delete** for one that is switched off or never
finished setup, and a box to ask for a new family. A Telegram group is still linked in the group itself.

## 11. Family members

Admins only. Tap **👪 Members** or send `/members`.

**Invite someone**

1. Tap **➕ Invite** (or send `/invite`) and choose **admin**, **caregiver** or **viewer**.
   The person you invite reads what is stored and taps **✅ I agree** before you are asked to confirm them.
2. Send the link to that person. It works once, for 48 hours.
3. When they open it, tap **Confirm**.

**Change a role or remove someone:** tap the name. A family always needs one admin. After removing someone, remove
them from your Telegram group too.

**Two families.** One person can belong to two. **⇄ Other family** on the home screen switches, and **🏠 Menu** opens the
one you used last. **🏡 My families** adds, renames and deletes families (family admins).

## 12. Something is wrong

| What you see | What to do |
|---|---|
| An email isn't in the calendar | Look in **📭 Waiting emails** and **📇 Senders → ⏭ Skipped**. Check it reached the school Gmail. **📬 Email** shows when the mailbox was last checked; **Check now** looks at once. |
| A date or child is wrong | Fix it with **✏️ Edit event**. Check the child's grade, class and teachers under **Kids**. |
| "I can't write to your calendar" | Under **Calendar**, check the calendar is still shared with **Make changes to events**. |
| "Google no longer lets me use the calendar" | Tap **🔗 Reconnect Google**, or **Share a calendar instead**. Your emails wait; nothing is lost. |
| "Gmail did not accept the mailbox password" | Create a new app password and set it under **⚙️ Settings → 📬 Email → Mailbox**. |
| Away from home the portal only says "Refused." | Too many wrong codes came from your network. Ask the person who runs your planner to unblock it. Telegram still works. |
| "Your Groq key has reached its limit" | Nothing to do. The emails wait and are tried again. |
| "… was moved in the mailbox before I read it" | Open `/held` and allow it again, if you know the sender. |
| "… has been waiting for over a day" | Usually the AI's limit. [Your own Groq key](#groq-key) helps. |
| **🔁 Retry failed emails** on the home screen | Tap it. If it fails again, read that email yourself. |
| No messages arrive | Check your own **⏰ Notifications** on the home screen isn't paused or off. An empty day sends nothing. |
| A button does nothing | It is from an old message. Send `/menu`. |
| No **🌐 Open in browser** button | See [what has to be on](#10-the-planner-in-a-browser). |
| The browser says the code doesn't work | It works once, for 5 minutes. Send `/portal` for a new one. |

### Problems and ideas

Still stuck, or have an idea? Ask the person who runs your planner first, or email us:

- [Report a problem](mailto:LimeBitLabs@gmail.com?subject=SchoolPlanner%3A%20issue&body=What%20I%20tapped%20or%20did%3A%0D%0A%0D%0AWhat%20I%20saw%3A%0D%0A%0D%0AWhat%20I%20expected%3A%0D%0A%0D%0AWhen%20%28day%20and%20time%29%3A%0D%0A%0D%0AMy%20role%20%28admin%2C%20caregiver%20or%20viewer%29%3A%0D%0A%0D%0APhone%20or%20computer%3A%0D%0A%0D%0APlease%20don%27t%20include%20passwords%20or%20keys.%20Cover%20children%27s%20names%2C%20schools%20and%20addresses%20in%20screenshots.)
- [Suggest an idea](mailto:LimeBitLabs@gmail.com?subject=SchoolPlanner%3A%20idea&body=What%20I%20would%20like%20the%20planner%20to%20do%3A%0D%0A%0D%0AWhen%20it%20would%20help%3A%0D%0A%0D%0AWhat%20I%20do%20today%20instead%3A%0D%0A%0D%0APlease%20don%27t%20include%20passwords%2C%20keys%2C%20or%20children%27s%20names.)

Each link opens an email with the subject and a short form to fill in. Attach a screenshot if you can.

If a link opens nothing, write to `LimeBitLabs@gmail.com`, start the subject with `SchoolPlanner: issue` or
`SchoolPlanner: idea`, and include:

- **for a problem:** what you tapped, what you saw, what you expected, when, your role, phone or computer
- **for an idea:** what you'd like, when it would help, what you do today instead

**Never send a password or key.** Cover children's names, schools and addresses in screenshots.

## 13. Privacy and leaving

**Stored on the server of the person who runs your planner:** your children and schools, parents' addresses, family
members, and which events came from which email. The mailbox password, Groq key and Google access are stored
encrypted. Whoever runs the server can technically read what is stored.

- Whole emails and attachments are not kept. A waiting email stays in your mailbox.
- The note of an email's sender, subject and date is deleted after 90 days.
- An event keeps the line of the email it came from. The words behind an urgent alert are kept until it is sent, for about
  a day at most.
- To find dates, the text of school emails and documents, and what you send to the bot, goes to **Groq**. To tell which
  dates are for whom, your children's names, grades, classes and teachers, their groups and your notes about them are
  sent too.
- Your events are in Google Calendar.
- If your family uses [the browser pages](#10-the-planner-in-a-browser), what you see there travels through Cloudflare,
  which can technically read it. Comments on finished to-dos are stored on the server.
- The person who runs your planner keeps a security log of sign-ins, codes, access switches and changes to members, for
  up to 90 days. It holds no network addresses and nothing from your emails or calendar.

**No guarantee.** The planner does its best, but it can miss an email or get it wrong, and a notification, including an
urgent one, can be late or not arrive. Whoever runs your planner, and LimeBit Labs, accept no responsibility for that,
or for any missed email. Keep your school's own alerts switched on and check important emails yourself.

`/privacy` shows what you agreed to. When the agreement changes, the bot asks a family admin again, once a day until
someone answers. After a no, nothing more is sent to Groq: school emails wait until an admin agrees, or you leave.

**Leaving**

1. Send `/delete_family` and type the family name to confirm. This can't be undone. Copies stay in backups for up to
   7 days, and the record of your agreement is kept.
2. Delete the [app password](https://myaccount.google.com/apppasswords) of the school Gmail.
3. Stop sharing your calendar, or check [your Google connections](https://myaccount.google.com/connections).
4. Turn off the forwarding filter in your own Gmail.

Events already in your calendar stay there.

---

## Quick reference

| Button | Command | Who |
|---|---|---|
| 🏠 Menu | `/menu`, `/start` | everyone |
| 🌐 Open in browser | `/portal` | everyone, when it is on |
| 📅 Today, 🌙 Tomorrow | `/today`, `/tomorrow` | admin, caregiver |
| 🗓 Week | `/week` | everyone |
| 🗓 Month, 🗓 Year, 🔎 Dates | | admin, caregiver |
| ⏰ Notifications (your own) | | everyone |
| ✅ To-dos | `/action_done`, `/actions` | admin, caregiver |
| 🔕 Mute | `/event_mute` | admin, caregiver |
| ➕ Add, ✏️ Edit, 🗑 Delete event | `/add_event`, `/edit_event`, `/delete_event` | admin, caregiver |
| 📭 Waiting emails | `/held` | admin |
| 📇 Senders | | admin |
| 👪 Members, ➕ Invite | `/members`, `/invite` | admin |
| ⚙️ Settings | `/settings`, `/setup` | admin |
| | `/link_group` (in the group) | admin |
| 📝 My agreement | `/privacy` | everyone |
| 🗑 Delete family | `/delete_family` | admin |

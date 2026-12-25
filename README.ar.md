# termux-ghost (`bash-ghost`): اقتراحات تلقائية لـ Bash على ترمكس

[English](README.md) | **العربية**

[![CI](https://github.com/stonxmg-lang/termux-ghost/actions/workflows/ci.yml/badge.svg)](https://github.com/stonxmg-lang/termux-ghost/actions/workflows/ci.yml)

اقتراحات تلقائية من سجل الأوامر لصدفة Bash على ترمكس، تعمل مثل `zsh-autosuggestions`.
مكتوبة بلغة C وتعمل داخل Bash مباشرة عبر مكتبة readline، بلا عمليات خارجية عند كل حرف.

![عرض termux-ghost: يظهر اقتراح باهت من السجل أثناء الكتابة، والسهم → يقبله](docs/demo.gif)

## التثبيت

### عبر pkg (الأسهل)

اسم الحزمة **`bash-ghost`**، وهي في [مستودع مجتمع ترمكس TUR](https://github.com/termux-user-repository/tur):

```sh
pkg install tur-repo
pkg install bash-ghost
```

أضف هذا السطر إلى `~/.bashrc` ثم افتح جلسة جديدة:

```sh
[[ $- == *i* ]] && enable -f "$PREFIX/lib/bash/ghost" ghost 2>/dev/null
```

الإزالة: `pkg uninstall bash-ghost` ثم احذف السطر.

### من المصدر

    pkg install git
    git clone https://github.com/stonxmg-lang/termux-ghost
    cd termux-ghost
    ./install.sh

ثم افتح جلسة جديدة. يبني السكربت الإضافة على جهازك، ويثبّت `clang` و`make` و`readline` إن لم تكن موجودة.

الإزالة: `./install.sh --uninstall`. نفّذه أولًا إذا كنت تنتقل من تثبيت المصدر إلى الحزمة.

## الاستخدام

| المفتاح | الوظيفة |
|---|---|
| `→` أو `End` أو `Ctrl-E` أو `Ctrl-F` | قبول الاقتراح كاملًا |
| `Alt + →` أو `Ctrl + →` أو `Alt-F` | قبول الكلمة التالية فقط |

| الأمر | الوظيفة |
|---|---|
| `ghost on` / `ghost off` | تشغيل أو إيقاف |
| `ghost status` | عرض الحالة |
| `ghost color 38;5;244` | تغيير لون الاقتراح (رموز SGR) |
| `ghost ignore` | عرض أنماط التجاهل |
| `ghost ignore '*نمط*'` | عدم اقتراح أي سطر من السجل يطابق النمط |
| `ghost unignore '*نمط*'` | حذف نمط |
| `ghost ignore --clear` / `--reset` | حذف كل الأنماط / إرجاع الافتراضية |

الأوامر تسري على الجلسة الحالية فقط. لتثبيت لون، أضف أمر `ghost color` إلى `~/.bashrc` بعد سطر التحميل.

الاقتراحات تأتي من السجل المحمّل في الجلسة، وحجمه يحدده `HISTSIZE` و`HISTFILESIZE`.

## إخفاء الأسرار

إذا كتبت مرة كلمة مرور أو توكن في سطر الأوامر، فلن ترغب في ظهورها على الشاشة من جديد. أسطر السجل المطابقة لنمط تجاهل لا تُقترح أبدًا، ويظهر بدلًا منها أحدث سطر آمن.

هذه الأنماط مفعّلة افتراضيًا، ولا تفرّق بين الأحرف الكبيرة والصغيرة:

```
*password*  *passwd*  *secret*  *token*  *api_key*  *apikey*
*authorization:*  *ghp_*  *github_pat_*
```

أضف أنماطك بـ `ghost ignore`. **ضع النمط بين علامتي اقتباس**، وإلا قد يحوّل Bash علامة `*` إلى أسماء ملفات:

```sh
ghost ignore '*mysql -p*' '*aws_secret*'
```

`*` تطابق أي شيء، و`?` تطابق حرفًا واحدًا. مثل باقي الأوامر، يسري هذا على الجلسة الحالية فقط، فأضفه إلى `~/.bashrc` بعد سطر التحميل لتثبيته.

هذا يخفي الاقتراحات فقط، والأوامر تبقى في `~/.bash_history`. لمنع حفظ أمر في السجل أصلًا، اضبط `HISTCONTROL=ignorespace` وابدأ الأمر بمسافة.

## التوافق

تعمل مع Bash فقط، وليس مع Zsh أو Fish.

جُرّبت على: ترمكس، Android 16، aarch64، Bash 5.3، readline 8.3. بُنيت حزمة `bash-ghost` واختُبرت أيضًا في حاويات ترمكس على aarch64 وarm وi686 وx86_64. لم تُجرَّب على إصدارات أخرى. إذا تعذّر تحميلها تعمل الصدفة عادي دون اقتراحات.

## أسئلة شائعة

**كيف أحصل على zsh-autosuggestions في Bash على ترمكس؟**
إضافة `zsh-autosuggestions` تعمل في Zsh فقط. في Bash على ترمكس ثبّت `bash-ghost` كما في قسم التثبيت.

**هذه أم ble.sh؟**
[ble.sh](https://github.com/akinomyoga/ble.sh) محرر أسطر كامل مكتوب بلغة Bash يحل محل Readline، ويضيف تلوين الأوامر وإكمالًا أوسع. أما termux-ghost فتقدّم اقتراحات السجل فقط، بلغة C ومع إبقاء Readline.

**هل ترسل سجل أوامري إلى أي مكان؟**
لا. تقرأ السجل المحمّل في جلسة Bash فقط، ولا تحتوي على أي كود شبكة.

**لماذا يختلف اسم الحزمة عن اسم المستودع؟**
يفضّل TUR ألا تبدأ أسماء حزم المجتمع بكلمة `termux` حتى لا تبدو رسمية. الاسمان لمشروع واحد.

## الاختبارات

    tests/run.sh

تعمل في طرفية حقيقية عبر tmux، بسجل مؤقت لا يمس سجلك.

تحتاج `tmux`.

تشغّلها GitHub Actions مع كل push داخل ترمكس حقيقي ([termux-docker](https://github.com/termux/termux-docker))، على x86_64 وعلى aarch64 عبر QEMU، ومعها اختبارات وحدة تحت AddressSanitizer (`tests/unit.c`). وتعمل أيضًا كل أسبوع، فإذا كسر تحديث لترمكس شيئًا يظهر ذلك بسرعة.

## الرخصة

MIT

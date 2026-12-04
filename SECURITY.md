# Безпека · Security

**Українською**

**Як повідомити про вразливість.** Приватно, через GitHub: вкладка Security → «Report a vulnerability» у цьому репозиторії. Будь ласка, не пишіть про вразливість у звичайних Issues, поки її не виправлено.

**Що особливо важливо.** Сувій приходить від видавця, якому читалка може не довіряти, тож вразливістю є все, що дає підробленому чи пошкодженому файлу або латці: пройти перевірку підпису чи хешів, вийти за межі безпечного HTML, змусити бібліотеку впасти, зависнути чи зайняти надто багато пам'яті. Так само й помилка в специфікації, через яку дві сумлінні реалізації по-різному вирішать, чи файл справжній.

**Строки.**
- Підтвердження, що звіт отримано, — протягом 3 днів.
- Критичну вразливість (обхід підпису, виконання коду, доступ до чужих даних) виправляю протягом 7 днів.
- Решту — у найближчій зміні.

**Що підтримується.** Поки формат у чернетці, лише гілка `main`: виправлення потрапляють туди, окремих випусків немає.

---

**In English**

**How to report a vulnerability.** Privately, through GitHub: the Security tab → Report a vulnerability in this repository. Please do not describe it in public Issues until it is fixed.

**What matters most.** A scroll comes from a publisher the reader may not trust, so a vulnerability is anything that lets a forged or damaged file or patch pass the signature or hash checks, escape the safe-HTML rules, or make the library crash, hang or use too much memory. So is a gap in the specification that lets two careful implementations disagree on whether a file is genuine.

**Timelines.**
- Receipt is confirmed within 3 days.
- A critical vulnerability (bypassing the signature, running code, access to someone's data) is fixed within 7 days.
- Others in the next change.

**Supported versions.** While the format is a draft, only the `main` branch: fixes go there; there are no separate releases.

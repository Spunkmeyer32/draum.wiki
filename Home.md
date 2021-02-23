# Funktionsbeschreibung

Nutzer werden bei erster Interaktion intern anhand ihrer ID und evtl. ihres Nutzernamens gespeichert. Jeder Nutzer hat sog. Cooldown-Zeiten, die ein Überschwemmen des Servers mit Nachrichten verhindern sollen. Die Nutzer können Stimmen abgeben, Beiträge zur Prüfung markieren, Texte schreiben und Feedback abgeben.

Wenn Beiträge geschrieben werden, so werden diese Texte erst automatisiert durch einen Spamfilter geschickt. Bei Ablehnung bekommen die Nutzer ein Feeback. Bei Akzeptanz wird dem Moderator der Text zur Freigabe gezeigt. Wenn der Moderator akzeptiert, wird der nächste freie Veröffentlichungs-Slot verwendet und der Beitrag wird eingereiht. Der Moderator hat auch das Recht den Beitrag zu ändern. In diesem Fall bekommt der Nutzer den geänderten Beitrag zugeschickt und kann die Veränderungen akzeptieren oder ablehnen.

Beiträge werden anhand der abgegebenen Stimmen bewertet. Wenn so viele Bewertungen abgegeben werden, dass es mehr als der Median-Wert aller Beitrags-Stimmen werden und gleichzeitig mindestens 50% Zustimmung existieren, wird der Beitrag ein Top-Post und wird hervorgehoben. Jeden Tag wird der vorhergehende Tag ausgewertet und der Post mit den meisten Stimmen wird in den zweiten Kanal verlinkt. Einmal pro Woche geschieht dies auch mit dem dritten Kanal und den Top-5-Posts.

# Отчёт: контрольная точка «Пользователи, группы и права доступа»

## 1. Цель работы
Научиться читать права доступа и менять их для файлов и каталогов
с помощью команд ls -la и chmod.

## 2. Пользователь и группы

Вывод whoami:
admin123

Вывод id:
uid=1000(admin123) gid=1000(admin123) groups=1000(admin123),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),1001(docker)

Вывод groups:
admin123 adm cdrom sudo dip plugdev users docker

## 3. Права файлов до изменения (ls -la)
total 0
drwxrwxrwx 1 admin123 admin123 4096 Dec  6 21:47 .
drwxrwxrwx 1 admin123 admin123 4096 Dec  6 21:47 ..
-rwxrwxrwx 1 admin123 admin123  696 Dec  6 21:47 notes.txt
-rwxrwxrwx 1 admin123 admin123  117 Dec  6 21:47 run.sh

## 4. Изменение прав
Команды:

    chmod 644 notes.txt
    chmod +x run.sh

## 5. Запуск скрипта
Script started
Running as user: admin123
Hello from run.sh!
Script finished

## 6. Права файлов после изменения (ls -la)
total 0
drwxrwxrwx 1 admin123 admin123 4096 Dec  6 21:47 .
drwxrwxrwx 1 admin123 admin123 4096 Dec  6 21:47 ..
-rwxrwxrwx 1 admin123 admin123  696 Dec  6 21:47 notes.txt
-rwxrwxrwx 1 admin123 admin123  117 Dec  6 21:47 run.sh

## 7. Что поменялось
До изменения оба файла имели права rw-r--r-- (644): владелец мог читать
и изменять, группа и остальные - только читать. Скрипт run.sh не имел
права выполнения, поэтому запуск ./run.sh дал бы ошибку Permission denied.

После chmod +x run.sh права скрипта стали rwxr-xr-x (755): владельцу
добавилось право выполнения, и скрипт успешно запустился через ./run.sh.
Права notes.txt после chmod 644 остались 644 (rw-r--r--) — это стандартные
права для обычного текстового файла.

## 8. Ответы на вопросы из задания
- Команды выполнялись от пользователя: <admin123>.
- Группы пользователя: <admin123 adm cdrom sudo dip plugdev users docker>.
- Права файлов до изменения: notes.txt и run.sh оба -rw-r--r--.
- Права после chmod: notes.txt - 644 (rw-r--r--), run.sh - 755 (rwxr-xr-x).
- Право x нужно, потому что Linux выполняет файл как программу или скрипт
  только при наличии бита выполнения. Без него ./run.sh даёт Permission denied,
  хотя сам файл существует.

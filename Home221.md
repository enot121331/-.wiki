apt-get install yandex-browser-stable
dnf install yandex-browser -y
dnf install -y cups
nano /etc/cups/cupsd.conf
(Внутри) Listen localhost:631 меняаем на listen *:631
На <location/> 
Добавлачаеи на 3 строке Allow all
Location/admin добавляем Allow all
nano /etc/cups/cups-files.conf
Там где printadmins удалить printadm
systemctl enable --now cups
systemctl restart cups
На Hq-cli: заходим в firefox и пишем на строке поиска(сверху) hq-srv:631
Добавляем принтер, cups..., продолжить, ставим галочку на совместный доступ, generic, generic PDF printer, добавить принтер.
Идём на поисковик виндовса и вводим  настройка принтера,  student,  сетевой принтер, поиск сетевого принтера hq-srv, forward
Тыкаем в свойства и печать пробной страницы
Hq-srv: dnf install grafana golang-github-prometheus prometheus-node_export
Відео: https://youtu.be/7AS1UeB8beI

Щоб захиститись і замаскуватись під час здійснення кібератак через інтернет, хакеру потрібен VPN.

# Безкоштовний VPN

Відкриваємо командний рядок (термінал) в ОС Kali Linux.

//коментар: завантажити список пакунків, які можна встановити на ОС<br/> 
`sudo apt-get update`<br/>
//коментар: це інструмент який нам дозволить додати налаштування для нашого ВПН <br/>
`sudo apt install gedit`<br/>
//коментар: встановлюємо OpenVPN <br/>
`sudo apt install openvpn` <br/>
// переходимо в спеціальну папку<br/>
`cd /usr/local/bin`<br/>
//коментар: далі, нам потрібно створити  файл з скриптом, який буде запускати VPN<br/>
`sudo gedit autovpn3.sh`<br/>
//коментар: ставляємо текст скрипта звідси - [англомовна версія](https://en.kali.tools/?p=1227) або [російськомовна версія](https://kali.tools/?p=6362 )<br/>
//коментар: в рядку №8, змінюємо на наступне<br/>
`country=$1 # empty for any or JP, KR, US, TH, etc.`<br/>
//коментар: зберігаємо файл і закриваємо редактор<br/>
//коментар:кажемо лінуксу, що цей файл можна запускати<br/>
`sudo chmod +x autovpn3.sh`<br/>
//коментар: запускаємо<br/>
`sudo autovpn3.sh`<br/>
//коментар: шукаємо двобуквений код країни тут  https://en.wikipedia.org/wiki/ISO_3166-2 <br/>
//коментар: запускаємо ВПН для потрібної країни<br/>
`sudo autovpn3.sh RU`<br/>
//коментар: заходимо на www.whatismyipaddress.com і перевіряємо чи ВПН працює


# Платний ВПН

[ExpressVPN - мій реферрал лінк](https://www.expressrefer.com/refer-a-friend/30-days-free?referrer_id=60098478&utm_campaign=referrals&utm_medium=copy_link&utm_source=referral_dashboard) або [Windscribe](https://windscribe.com/guides/linux)

Інструкція для ExpressVPN (також доступна тут: https://www.expressvpn.com/support/vpn-setup/app-for-linux/)

// цією командою ми переходимо у папку яка називається Downloads<br/>
`cd Downloads (Tab)`<br/>
// розпаковуємо і встановлюємо завантажений файл (у вас ім'я файлу може бути новіше, тому перевірте)<br/>
`sudo dpkg -i expressvpn_3.19.0.13-1_amd64.deb` <br/>
// dpkg - це інструмент, який встановлює програми на лінуксі<br/>
// -і означає інсталювати<br/>
// і потім ми вказуємо звідки власне інсталювати програму (тобто де знаходиться файл встановлювач)<br/><br/>

// активуємо програму<br/>
`expressvpn activate`<br/>
// тут потрібно буде ввести код активації з вашого облікового запису на сайті expressvpn.com<br/>
`expressvpn list all`<br/>
// ця команда покаже нам список усіх доступних VPN серверів в усіх країнах, до яких ми можемо підключитись<br/>
// вибираємо код тієї країни, через сервер якої ми будемо працювати - наприклад для білорусі код `BY`<br/>
`expressvpn connect by`<br/>
//команда щоб побачити статус під’єднання у терміналі<br/>
`expressvpn status`<br/>
//команда щоб від'єднатись від VPN<br/>
`expressvpn disconnect`<br/>

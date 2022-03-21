# Координація

Телеграм-канал [**DDoS по країні СЕПАРІВ**](https://t.me/+97Y45he5lOI2ZTky)<br/>
Телеграм-канал [**IT ARMY of Ukraine**](https://t.me/itarmyofukraine2022)

# Встановлення Docker

Оригінал інструкції - https://tarahtino.notion.site/Linux-Kali-7c1f4add86f5413b9c9aff7247c9780d

Команди для встановлення Docker на Kali Linux:
```
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable docker --now
docker
sudo usermod -aG docker $USER
printf '%s\n' "deb https://download.docker.com/linux/debian bullseye stable" |
  sudo tee /etc/apt/sources.list.d/docker-ce.list
curl -fsSL https://download.docker.com/linux/debian/gpg |
  sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/docker-ce-archive-keyring.gpg
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
sudo systemctl unmask docker.service
sudo systemctl unmask docker.socket
sudo systemctl start docker.service
sudo chmod 666 /var/run/docker.sock
```

Команда для перевірки чи встановлення було успішним
```
sudo docker run hello-world
```



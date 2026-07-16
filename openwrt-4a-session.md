# OpenWrt Xiaomi 4A — шпаргалка (Grok + Lesok)

**Обновлено:** 2026-07-17 (DNS-блоки: slon + SoundCloud adblock)  
**Статус:** роутер в порядке; сессию по 4A можно закрывать  

**Импорт в новый чат (тот же код / продолжение):**  
```
Прочитай ~/Documents/openwrt-4a-session.md и продолжай работу с OpenWrt 4A
```

---

## 0. Снимок «сейчас» (2026-07-17)

| | |
|--|--|
| Uptime | ~**57 мин** (после ребутов в течение дня) |
| RAM available | **~10–11 МБ** (порог mem-watch **9**) |
| Load | ~0.9–1.3 |
| VPN awg1 | handshake live, endpoint Germany |
| podkop | **72** custom domains, subnets twitter/meta **OFF** |
| Cron | reboot **05:00**, mem-watch **\* \* \* \* \***, podkop update **04:00** |

---

## 1. Железо и доступ

| | |
|--|--|
| Модель | **Xiaomi Mi Router 4A (100M Edition)** |
| Чип | MediaTek MT7628AN |
| Система | **OpenWrt 24.10.0** (`r28427-6df0e3d02a`) |
| Target | `ramips/mt76x8` |
| RAM | ~**57 МБ** total |
| LAN / admin | **`192.168.7.1`** |
| SSH | `ssh root@192.168.7.1` |
| Wi‑Fi | SSID **`OpenWrt`** (только 2.4 GHz) |
| LuCI | `http://192.168.7.1` |
| WAN | `192.168.1.73` за **D-Link `192.168.1.1`** → **двойной NAT** |
| Keenetic | **ретранслятор** (не NAT) |

Mac должен быть в сети OpenWrt (gateway `192.168.7.1`).

**Не AX3000T** — апгрейд только обсуждали. Рабочий — **4A**.

---

## 2. VPN (AmneziaWG)

| | |
|--|--|
| Интерфейс | **`awg1`** |
| CLI | **`/usr/bin/amneziawg show`** (не `wg`) |
| Endpoint | **`194.87.29.197:40000`** (Germany / Frankfurt) |
| IP клиента | **`10.8.1.122/24`** |
| Gateway VPN | `10.8.1.1` |
| DNS на awg1 | 8.8.8.8, 8.8.4.4, 1.1.1.1, 77.88.8.8 |
| keepalive | 25 |

podkop: **mode=vpn**, **interface=awg1**  
`fwmark 0x105` → table **podkop** → `default dev awg1`

Ключи в `/etc/config/network` — **не публиковать**.

```bash
amneziawg show
ping -c 2 10.8.1.1
```

---

## 3. Стабильность / reboot

### 3.1 Ночной reboot (ВКЛ)
```
0 5 * * * /sbin/reboot
```
MSK. Вечером 16.07 отключали, **вернули по просьбе** — **05:00 снова активен**.

### 3.2 Mem-watch
| | |
|--|--|
| `/etc/mem-watch.conf` | **`MIN_AVAIL_MB=9`**, **`MIN_UPTIME_MIN=20`** |
| Cron | `* * * * * /usr/bin/mem-watch-reboot.sh` |
| Логи | `logread \| grep mem-watch` |
| При LOW MEM | `mem-watch: LOW MEM: … rebooting` |

Бэкап: `/etc/mem-watch.conf.bak-20260716-1427`

### 3.3 Crontab (актуальный)
```
0 5 * * * /sbin/reboot
* * * * * /usr/bin/mem-watch-reboot.sh
0 4 * * * /etc/init.d/podkop list_update
```

### 3.4 FaceTime / UDP
`/etc/sysctl.d/99-facetime.conf`: udp timeouts 120/300, conntrack_max 16384.  
Apple delist в podkop. Двойной NAT — главный риск VoIP.

### 3.5 Заметки по отвалам (сессия 16–17.07)
- ~13:43 — **ручной** reboot (пропал Wi‑Fi), не mem-watch  
- Вечерние ребуты — **не** cron 05:00; часто **нет** строки LOW MEM (зависание/Wi‑Fi/питание)  
- mem-watch **не** лечит mt76 hang, только OOM-дно  

---

## 4. Podkop (облегчён 2026-07-16)

| | Было | Стало |
|--|------|--------|
| Custom domains | ~172 | **~72** |
| TLD `.at/.cc/.to` | вкл | **выкл** |
| at.cc.to / ah.to + IP | да | **да** |
| twitter+meta subnets | вкл | **OFF** (`subnets_list_enabled=0`) |
| ru_inside | ~1177 | **оставлен** |
| Apple delist | да | **да** |
| Telegram subnets | да | **да** |

Бэкап: `/etc/config/podkop.bak-20260716-1427`

Откат:
```bash
cp /etc/config/podkop.bak-20260716-1427 /etc/config/podkop
/etc/init.d/podkop restart
```

### Не возвращать
- Широкие Cloudflare ranges  
- Целые TLD `.to/.cc/.at` без нужды  

### YouTube
- DNS adblock: `/etc/youtube-adblock.hosts` + dnsmasq addnhosts — **на месте**  
- `youtube-vpn-on/off` — скрипты есть  
- В **ru_inside** есть youtube-домены → часть YT может идти в VPN без custom-пакета  

### SoundCloud — блок рекламы (DNS)
| | |
|--|--|
| Файл на Mac | **`~/Documents/soundcloud-adblock.hosts`** |
| На роутере | `/etc/soundcloud-adblock.hosts` (после деплоя) |
| Деплой | `bash ~/Documents/deploy-soundcloud-adblock.sh` (**нужен Wi‑Fi OpenWrt**) |
| Что режет | `ads.soundcloud.com`, `promoted.soundcloud.com`, `eventlogger…`, doubleclick/pagead… |
| Что **не** режет | `soundcloud.com`, `sndcdn.com`, `soundcloud.cloud` (музыка) |
| Ожидание | баннеры/часть трекеров — да; **аудио-реклама в app — не 100%** |

dnsmasq `addnhosts` (целевой набор):
```
/etc/youtube-adblock.hosts
/etc/slon-block.hosts
/etc/soundcloud-adblock.hosts   # после deploy-скрипта
```

### Блок slon* (серые зеркала / scam)
| | |
|--|--|
| Файл на роутере | **`/etc/slon-block.hosts`** (**уже ставили** 2026-07-17) |
| Домены | `slon5.at`, `slon5.to`, `slon5.cc`, `slon6.at`, `slokn5.cc` (+ www) |
| Эффект | DNS → `0.0.0.0` (не открывается через DNS роутера) |
| Зачем | не ходить на сомнительные «slon» площадки |

**Не** путать с at.cc.to / ah.to (легальные для нас сайты — остаются в podkop).

### at/ah
- IP `211.110.229.22/32`  
- Открывать **http://** (HTTPS часто мёртв)  

---

## 5. Сеть дома

```
Интернет → D-Link (192.168.1.1)
              → OpenWrt 4A (192.168.7.1)  ← мозг
                   → Wi‑Fi OpenWrt / Keenetic repeater
```

---

## 6. Полезные команды

```bash
ssh root@192.168.7.1
uptime; free -m
cat /etc/mem-watch.conf
cat /etc/crontabs/root
amneziawg show
logread | grep mem-watch | tail -15
uci get podkop.main.subnets_list_enabled   # 0
uci get podkop.main.custom_domains_text | wc -l  # ~72
/etc/init.d/podkop restart

# DNS blocks
cat /etc/slon-block.hosts
ls -la /etc/soundcloud-adblock.hosts 2>/dev/null || echo "SC adblock: ещё не залит — deploy с Mac"
uci show dhcp.@dnsmasq[0].addnhosts
nslookup slon5.at 127.0.0.1
nslookup ads.soundcloud.com 127.0.0.1
```

С Mac (в сети OpenWrt), SoundCloud adblock:
```bash
bash ~/Documents/deploy-soundcloud-adblock.sh
```

---

## 7. Апгрейд (не сделано)

| Сейчас | Цель |
|--------|------|
| 4A 100M, 57 МБ | **Xiaomi AX3000T** MT7981 (**RD03/RD23**, не Qualcomm RD03v2) |
| Global vs CN | железо одно; важна ревизия MediaTek |

---

## 8. Чеклист

- [x] Reboot 05:00 MSK (**включён**)  
- [x] Mem-watch ≤**9** МБ  
- [x] AmneziaWG awg1 Germany  
- [x] podkop slim 72, TLD off, meta/twitter off  
- [x] at/ah + IP, Apple delist  
- [x] YouTube DNS adblock  
- [x] **slon\* DNS block** (`/etc/slon-block.hosts`)  
- [ ] **SoundCloud adblock** на роутере (файл+скрипт на Mac готовы; нужен Wi‑Fi OpenWrt + `deploy-soundcloud-adblock.sh`)  
- [x] Тесты PASS (в т.ч. без WARN)  
- [ ] SmartTube на ТВ  
- [ ] DMZ / убрать двойной NAT  
- [ ] AX3000T  

---

## 9. Сессия 2026-07-16…17 — что сделали по роутеру

1. Восстановили контекст из этой шпаргалки  
2. Диагностика «отлетал» — RAM на грани, Wi‑Fi; один ребут ручной  
3. **Облегчили podkop** + mem-watch **9**  
4. Полные self-test, проверка `amneziawg show`  
5. Обсудили AX3000T (global/CN/v2)  
6. Cron 05:00: сбросили → **вернули**  
7. Шпаргалку обновляли  
8. **Блок slon5.at / зеркала** в dnsmasq  
9. **SoundCloud adblock** — hosts + deploy-скрипт (деплой когда Mac в OpenWrt)  

**Другие темы той же сессии (не роутер):** Docker, GitHub lesok333, DJ library `Desktop/sounds`, каталог HTML, **ПЕНЗА-58 PSYCH** slots в `~/Documents/lesok-slots` — отдельно.

---

## 10. Для Grok в новой сессии (роутер)

1. Mac → Wi‑Fi OpenWrt  
2. Прочитай **этот файл**  
3. SSH `root@192.168.7.1`  
4. Не затирать cron 05:00 / mem-watch  
5. Не возвращать CF ranges и TLD  
6. VPN CLI: `amneziawg show`  
7. Ключи не светить  
8. DNS blocks: youtube + slon + (soundcloud после deploy)  
9. Если нет SC adblock на роутере и Mac в OpenWrt → `bash ~/Documents/deploy-soundcloud-adblock.sh`  

---

*Grok + Lesok · OpenWrt 4A · 2026-07-17*

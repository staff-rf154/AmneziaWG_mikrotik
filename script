вроде вот итоговый 
# ============================================================
# 1. СЕТЬ ДЛЯ КОНТЕЙНЕРА
# ============================================================

/interface/bridge add name=Bridge-Docker port-cost-mode=short
/ip/address add address=172.54.0.254/24 interface=Bridge-Docker
/interface/veth add name=veth-awg-easy address=172.54.0.2/24 gateway=172.54.0.254
/interface/bridge/port add bridge=Bridge-Docker interface=veth-awg-easy

# NAT для выхода контейнера в интернет
/ip/firewall/nat add chain=srcnat src-address=172.54.0.0/24 action=masquerade

# ============================================================
# 2. ПАПКИ НА USB
# ============================================================

/file add name=/usb1/docker/awg-easy-data type=directory
/file add name=/usb1/docker/pull type=directory

# ============================================================
# 3. ПЕРЕМЕННЫЕ ОКРУЖЕНИЯ
# ============================================================

# --- Основные ---
/container/envs add list=awg-easy key=WG_PORT value=51820
/container/envs add list=awg-easy key=PORT value=51821
/container/envs add list=awg-easy key=WG_PATH value=/etc/amnezia/amneziawg
/container/envs add list=awg-easy key=WG_DEVICE value=eth0

# --- Пароль (замените на свой bcrypt-хеш) ---
/container/envs add list=awg-easy key=PASSWORD_HASH value='ВАШ_BCRYPT_ХЕШ'

# --- Внешний адрес для клиентских конфигов ---
/container/envs add list=awg-easy key=WG_HOST value=ВАШ_ПУБЛИЧНЫЙ_IP

# --- Форвардинг внутри контейнера (интернет для VPN-клиентов) ---
/container/envs add list=awg-easy key=WG_POST_UP value="iptables -A FORWARD -i eth0 -o wg0 -j ACCEPT; iptables -A FORWARD -i wg0 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE"

# --- Параметры обфускации AmneziaWG (должны совпадать с клиентами) ---
/container/envs add list=awg-easy key=WG_JC value=4
/container/envs add list=awg-easy key=WG_JMIN value=8
/container/envs add list=awg-easy key=WG_JMAX value=80
/container/envs add list=awg-easy key=WG_S1 value=29
/container/envs add list=awg-easy key=WG_S2 value=15
container/envs add
list=awg-easy key=ENABLE_PROMETHEUS_METRICS value=true

# ============================================================
# 4. МОНТИРОВАНИЕ
# ============================================================

/container/mounts add list=awg-easy src=/usb1/docker/awg-easy-data dst=/etc/amnezia/amneziawg

# ============================================================
# 5. КОНФИГ КОНТЕЙНЕРА
# ============================================================

/container/config set registry-url=https://ghcr.io tmpdir=/usb1/docker/pull

# ============================================================
# 6. СОЗДАНИЕ И ЗАПУСК КОНТЕЙНЕРА
# ============================================================

/container/add remote-image=ghcr.io/wowly/amnezia-wg-easy:latest \
    interface=veth-awg-easy \
    envlist=awg-easy \
    mountlists=awg-easy \
    root-dir=/usb1/docker/awg-easy \
    logging=yes \
    start-on-boot=yes \
    dns=1.1.1.1,8.8.8.8

/container/start [find where remote-image~"wowly"]

# ============================================================
# 7. ИНТЕРНЕТ ДЛЯ VPN-КЛИЕНТОВ
# ============================================================

# Проброс порта 51820/udp (замените ether1 на ваш WAN)
/ip/firewall/nat add chain=dstnat protocol=udp dst-port=51820 in-interface=ether1 action=dst-nat to-addresses=172.54.0.2 to-ports=51820


# Маршрут до подсети VPN-клиентов (критично!)
/ip/route add dst-address=10.8.0.0/24 gateway=172.54.0.2

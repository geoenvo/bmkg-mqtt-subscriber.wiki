`last updated 20180130`

# configuring mqtt subscriber client on raspberry pi raspbian stretch 9.3

# upgrade packages
    sudo apt-get update
    sudo apt-get upgrade -y

# initial configuration (set static IP address)
    sudo nano /etc/network/interfaces

    #iface enp0s3 inet dhcp
    iface enp0s3 inet static
    address 192.168.1.200
    netmask 255.255.255.0
    gateway 192.168.1.1
    dns-nameservers 8.8.8.8 8.8.4.4

# test internet connection
    ifconfig
    ping google.com

# prefer IPv4 over IPv6
    sudo nano /etc/gai.conf
        # remove comment on line: precedence ::ffff:0:0/96  100

# enable SSH
    sudo apt-get install -y openssh-server

# don't allow root user to login over SSH
    sudo nano /etc/ssh/sshd_config
        PermitRootLogin no

    sudo service ssh restart

# now reconnect to server with SSH client

# basic fail2ban security configuration
    sudo apt-get install -y fail2ban

    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
    sudo nano /etc/fail2ban/jail.local
        ignoreip = 127.0.0.1/8
        bantime  = 1200
        findtime = 1200
        maxretry = 3

    sudo service fail2ban restart

# install software dependencies
    sudo apt-get install -y build-essential python-pip python-dev software-properties-common unzip sqlite3 libsqlite3-dev npm

# install virtualenvwrapper
    sudo pip install virtualenv virtualenvwrapper
    echo 'export WORKON_HOME=$HOME/.virtualenvs' | tee --append ~/.bashrc
    echo 'source /usr/local/bin/virtualenvwrapper.sh' | tee --append ~/.bashrc
    source ~/.bashrc

# create bmkgmqtt virtualenv
    mkvirtualenv bmkgmqtt

# clone source
    cd ~
    git clone https://gitlab.com/geoenvo/bmkgmqtt.git
    cd bmkgmqtt
    chmod u+x ./*.sh

# install package dependencies
    workon bmkgmqtt
    pip install -r requirements.txt
    sudo npm install -g bower@1.7.9

# create and initialize bmkg_mqtt sqlite database
    sqlite3 bmkg_mqtt.db
        .quit
    sqlite3 bmkg_mqtt.db < bmkg_mqtt_tables_sqlite.sql
    # check tables
    sqlite3 bmkg_mqtt.db
        .tables
        .quit
    # or you can rename included bmkg_mqtt.db.orig to bmkg_mqtt.db

# configure settings
    cp settings.py.example settings.py
    nano settings.py
    # configure BROKER_ADDRESS
    # configure CLIENT_ID_SUB (give unique ID for subscriber)
    # configure MOSQUITTO_USER
    # configure MOSQUITTO_PASSWORD
    # configure topics to subscribe (comment out - add # before irrelevant topics) in following sections:
        # digital_forecast_topic_list
        # maritim_cuaca_pelayanan_topic_list
        # maritim_cuaca_pelabuhan_topic_list
        # maritim_cuaca_penyebrangan_topic_list
        # maritim_wisata_bahari_topic_list
    # configure BPS_ID_PROV (get iklim info for all kabkot in provinsi BPS_ID_PROV)
    # configure BPS_ID_KAB (get iklim info for all kecamatan in kabkot BPS_ID_KAB)
    # configure BPS_ID_KEC (get iklim info for all desa in kecamatan BPS_ID_KEC)

# configure supervisor settings
    cp supervisord.conf.example supervisord.conf
    # check settings, default should work
    nano supervisord.conf

# configure django web server
    cd web
    # check settings
    cp web/settings.py.example web/settings.py
    nano web/settings.py
    # configure TIME_ZONE according to https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
    # to filter showing info for specific kabkot in /iklim/kabupaten, set value for SHOW_BPS_ID_KAB
    # to filter showing info for specific kecamatan in /iklim/kecamatan, set value for SHOW_BPS_ID_KEC
    # to filter showing info for specific desa in /iklim/desa, set value for SHOW_BPS_ID_DES
    # to filter showing info for specific kabkot in /cuaca/digitalforecast, set value for SHOW_AREA_ID
    # to change default site name on the navbar, set value for SITE_NAME
    # to change default page refresh time, set value for REFRESH_TIME
    python manage.py bower install
    python manage.py collectstatic

# test run web server
    ../run_web.sh
    # access web server at http://192.168.1.200:8000
    # press ctrl-c to kill web server process

# configure supervisor and web server to autorun on reboot
    crontab -e
        @reboot /home/pi/bmkgmqtt/run_bmkg_mqtt_subscriber.sh
        @reboot /home/pi/bmkgmqtt/run_web.sh
    sudo reboot
    
# access web server at http://192.168.1.200:8000

# done!


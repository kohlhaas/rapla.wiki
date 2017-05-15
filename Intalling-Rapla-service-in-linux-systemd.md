### 1. Install Rapla 
    install rapla in /opt/rapla
### 2. Add rapla user
    sudo useradd --user-group --shell /bin/false --home-dir /opt/rapla rapla
### 3. Secure rapla files
    sudo chown -R root:rapla /opt/rapla;sudo chmod -R 750 /opt/rapla;sudo chmod -R 771 /opt/rapla/logs/;sudo chmod -R 770 /opt/rapla/data/;sudo chmod 755 /opt/rapla
### 4. Create service
    sudo vi /etc/systemd/system/rapla.service

    [Unit]
    Description=Rapla Service
    After=network.target
    
    [Service]
    WorkingDirectory=/opt/rapla/
    User=rapla
    ExecStart=/usr/bin/java -cp /opt/rapla/raplabootstrap.jar -Xmx2048M -Duser.language=de -Duser.country=DE -Djava.awt.headless=true -Djetty.home=/opt/rapla org.rapla.bootstrap.RaplaServerLoader
    SuccessExitStatus=143
    
    [Install]
    WantedBy=multi-user.target

### 5. Install the service 
    sudo systemctl daemon-reload;sudo systemctl enable rapla.service
### 6. Start/Stop/Status:
    sudo systemctl start rapla
    sudo systemctl stop rapla
    sudo systemctl restart rapla
    sudo systemctl status rapla
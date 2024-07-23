## Prerequisites
Ensure you have the following dependencies installed:
- net-tools
- jq
- nginx
- docker (with docker-compose-plugin)

The script also has a functionality to check for these dependencies and install them if they are not installed.

## Steps to Install DevOpsFetch
1. **Clone the repository**:
```sh
git clone https://github.com/laraadeboye/devopsfetch.git
```
2. **Change to the script directory**:
```sh
cd devopsfetch/
```
3. **Run the installation script as root or with elevated privileges (sudo)**:
```sh
sudo ./devopsfetch.sh
```
If you prefer an automatic installation without prompts, use the -y flag:
```sh
sudo ./devopsfetch.sh -y
```
4. **Post-Installation**:
- The main script `devopsmainfetch.sh` will be copied to /`usr/local/bin/devopsfetch`.
- A systemd service will be created and started to ensure continuous monitoring.
- Log files will be managed with log rotation, located at `/var/log/devopsfetch.log`.

### Configuration
After installation, DevOpsFetch is configured to run as a systemd service. You can manage the service using standard systemd commands:

- Start the service: `sudo systemctl start devopsfetch`
- Stop the service: `sudo systemctl stop devopsfetch`
- Enable the service to start on boot: `sudo systemctl enable devopsfetch`
- Check status: `sudo systemctl status devopsfetch`
- View logs: `sudo journalctl -u devopsfetch.service -b`

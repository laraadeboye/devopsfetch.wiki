### Command-Line Flags
1. **Display Help**: Displays detailed usage instructions.
```sh
sudo devopsfetch --help
```
```sh
sudo devopsfetch -h
```
2. **Show Active Ports and Services**: Lists all active ports and services or details for a specific port.
```sh
sudo devopsfetch --port
sudo devopsfetch --port 80
sudo devopsfetch -p
```
3. **List Docker Images and Containers**: Shows all Docker images and containers or details for a specific container.
```sh
sudo devopsfetch --docker
sudo devopsfetch --docker container_name
sudo devopsfetch -d
```
4. **Display Nginx Domains and Configurations**:Lists all Nginx domains and their ports or details for a specific domain.
```sh
sudo devopsfetch --nginx
sudo devopsfetch --nginx example.com
sudo devopsfetch -n
```
5. **List Users and Last Login Times**: Displays all users and their last login times or details for a specific user.
```sh
sudo devopsfetch --users
sudo devopsfetch --users username
sudo devopsfetch -u
```
6. Display Activities Within a Time Range: Shows activities within a specified time range. If only one date is provided, it displays activities for that day.
```sh
sudo devopsfetch --time 2023-07-01
sudo devopsfetch --time 2023-07-01 2023-07-15
sudo devopsfetch --time "2024-07-18 00:00:00" "2024-07-22 23:59:59" 
```
7. You can use terminal commands like |less and |more to streamline outputs
```sh
sudo devopsfetch --time 2024-07-22 00:00:00 2024-07-22 23:59:59 | less   #(same day within specified times)
```
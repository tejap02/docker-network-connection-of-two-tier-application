# docker-network-connection-of-two-tier-application
two container connection using docker network 
1.Clone this repository
 git clone https://github.com/your-username/your-repo-name.git
 # To run this two-tier application using without docker-compose
 
2. Build Docker Image for Flask App
docker build -t two-tier-backend .

🌐 3. Create a Docker Network
docker network create twotier
docker network ls

🗄️ 4. Run MySQL Container (Tier 1)
docker run -d \
 --name mysql \
 --network twotier \
 -e MYSQL_ROOT_PASSWORD=root \
 -e MYSQL_DATABASE=devops \
 mysql:5.7

🔥 5. Run Flask Container (Tier 2)
docker run -d -p 5000:5000 \
 --name flask \
 --network twotier \
 -e MYSQL_HOST=mysql \
 -e MYSQL_USER=root \
 -e MYSQL_PASSWORD=root \
 -e MYSQL_DB=devops \
 two-tier-backend:latest


👉 Important:
MYSQL_HOST=mysql means Flask container will connect to MySQL using the container name.

📦 Optional: Run MySQL With Volume (Data Persistence)
docker run -d \
 --name mysql \
 -v mysql-data:/var/lib/mysql \
 --network=twotier \
 -e MYSQL_DATABASE=mydb \
 -e MYSQL_ROOT_PASSWORD=admin \
 -p 3306:3306 \
 mysql:5.7


This ensures MySQL data will be saved even after restarting containers.
    
    

We are using AWS Lightsail to deploy.

# Prepare Lightsail instance:

1. First, create a new Linux server instance using the latest Debian (11), you can start with the small one and see if it is enough.
2. Attach a static IP to the instance by going to the Networking tab of the AWS Lightsail console
3. You also probably need to restart the service after attaching the new static IP for it to take full effect
4. Download the default SSH credentials with which you can access the service:

![image](https://user-images.githubusercontent.com/88732823/232837168-36dc0939-4850-4545-ad7d-3ae79af5a727.png)

5. Store and change permissions of the `pem` file you downloaded, so you can use it to connect to your new service.

```
mv ~/Downloads/LightsailKey.pem ~/.ssh/
chmod 400 ~/.ssh/LightsailKey.pem
ssh -i ~/.ssh/LightsailKey.pem admin@<static-ip> # test your SSH key
exit
```
## Setup the Lightsail instance
1. Now you can SSH into your server and do the initial setup:
```
echo "*** Step: *** prepare to add new deb sources for postgres and node"
sudo apt update
sudo apt -y install gnupg2

echo "*** Step: *** Install postgresql client"
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get update
sudo apt-get -y install postgresql

echo "***Once the installation is complete, to verify the installation, use the psql tool to print the [server version]
sudo -u postgres psql -c "SELECT version();"

echo "The output should look something like the following:"
PostgreSQL 15.2 (Debian 15.2-1.pgdg110+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 10.2.1-6) 10.2.1 202101
10, 64-bit
echo" q to exit"

echo "Step: Install node"
curl -fsSL https://deb.nodesource.com/setup_19.x | sudo bash -
sudo apt-get install -y nodejs

```

# Dev configuration
Run on terminal

```
sudo apt-get update
echo "Install git" 
sudo apt-get install git
echo "Clone repo"
git clone https://github.com/wizelineacademy/itesm-socioformador-ene-feb-2023-equipo-3.git 
npm install
echo "Create .env file"
echo "add credentials into .env"
echo "Initialize database"
npx prisma generate
npx prisma db push
npx prisma db seed
echo "Validate prisma"
prisma validate 
echo "Run project"
npm run dev

```
To run tests do
```
npm run test
```



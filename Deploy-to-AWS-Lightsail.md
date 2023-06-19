For deploy, we created a Lightsail container.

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



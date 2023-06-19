For deploy, we created a Lightsail container.
To configure container, run these commands.
```
# Installs Node.js image
FROM --platform=linux/amd64 node:20-alpine

# Install FFmpeg and other dependencies
RUN apk update && apk add ffmpeg

# Skip env validation to prevent crash on build
# (Docker image should not contain .env in prod)
ARG SKIP_ENV_VALIDATION
ENV SKIP_ENV_VALIDATION=${SKIP_ENV_VALIDATION}
ENV SKIP_ENV_VALIDATION="true"

# sets the working directory for any RUN, CMD, COPY command
# all files we put in the Docker container running the server will be in /usr/src/app (e.g. /usr/src/app/package.json)
WORKDIR /usr/src/app

# Copies everything in the local root directory to WORKDIR
COPY / .

# Installs all packages
RUN npm ci

# Build the Next.js app
RUN npm run build

# Expose port 3000
EXPOSE 3000

# Runs the production npm script to start the server
CMD ["npm", "start"]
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



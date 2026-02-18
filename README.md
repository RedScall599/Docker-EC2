# Docker-EC2
Part 1 – Launch & SSH Into EC2
Step 1: Launch EC2 Instance

OS:

Ubuntu (EC2)

Inbound Security Group Rules:

SSH (22)

HTTP (80)

Custom TCP (3000) for development testing

Step 2: SSH Into Instance
ssh -i your-key.pem ubuntu@<PUBLIC-IP>


Verify connection:

whoami
hostname
pwd

Verification Notes

User: ubuntu

Machine: Remote EC2 instance (not local machine)

Part 2 – Install Docker (Ubuntu)

Update packages:

sudo apt update


Install Docker:

sudo apt install docker.io -y


Start and enable Docker:

sudo systemctl start docker
sudo systemctl enable docker


Add user to Docker group:

sudo usermod -aG docker $USER


Log out and SSH back in.

Verify installation:

docker --version

If Docker Fails

Check service:

sudo systemctl status docker


Check permissions

Read error messages carefully

Part 3 – Install Node.js

Install Node.js (required for Next.js):

curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install nodejs -y


Verify:

node -v
npm -v

Part 4 – Create Next.js App

Create project:

npx create-next-app@latest myapp


Selections:

No TypeScript

Yes to ESLint

App Router (default)

Move into project:

cd myapp


Run development server:

npm run dev


Open browser:

http://<EC2-PUBLIC-IP>:3000

If It Fails

Check security group rules

Confirm port 3000 is open

Ensure app runs on 0.0.0.0

Check logs

Stop server:

CTRL + C

Part 5 – Create Dockerfile

Inside myapp:

touch Dockerfile


Add:

FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

EXPOSE 3000

CMD ["npm", "start"]

Part 6 – Build Docker Image

Build image:

sudo docker build -t nextjs-app .


Important:

The . at the end specifies the current build context.

If it fails:

Read first error

Identify failing layer

Fix issue

Rebuild

Verify:

docker images

Part 7 – Run Container

Run container:

sudo docker run -p 3000:3000 nextjs-app


Open:

http://<EC2-PUBLIC-IP>:3000

If It Fails

Check running containers:

docker ps


Check logs:

docker logs <container_id>


Verify port mapping

✅ Final Verification Checklist

☐ EC2 running
☐ SSH verified
☐ Docker installed
☐ Node.js installed
☐ Next.js app created
☐ Dockerfile written
☐ Image built
☐ Container running
☐ App accessible publicly

Reflection Questions
What was the hardest part?

The hardest part was debugging Docker errors and realizing the Dockerfile must exist in the correct directory before building.

What was the first error you saw?

The first error occurred when Docker tried pulling an image that had not been built locally.

How did you verify you were on the correct machine?

I used:

whoami
hostname
pwd


This confirmed I was connected to the remote EC2 instance.

What layer caused the issue?

Most issues occurred at the Docker layer and networking layer (security groups and port exposure).

Why is containerizing safer than running npm run dev directly?

Containerization:

Isolates dependencies

Prevents system conflicts

Provides reproducible environments

Makes deployment consistent across machines

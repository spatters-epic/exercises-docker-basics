# Install container with Ubuntu as the base image per instructions.
FROM ubuntu:24.04

# Expose the port the README suggests.
EXPOSE 5001

WORKDIR /usr/src/app

# Install node (prerequisite).
RUN apt-get update
RUN apt-get install -y curl
# Okay, so you really have to be careful here and run this setup script.
# A node version that is too early or too late either break 'serve' or break
# building the image.
RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get install -y nodejs

COPY . .

RUN npm install
RUN npm run build
RUN npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build"]

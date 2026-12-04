FROM ubuntu:24.04

# https://stackoverflow.com/questions/73111467/unable-to-locate-package-curl-while-building-dockerfile-in-gitlab-pipeline
RUN apt-get update

RUN apt-get install curl -y

WORKDIR /usr/src/app

COPY script.sh .

CMD ["./script.sh"]

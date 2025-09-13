FROM openjdk:alpine

LABEL version="1.0.1"

WORKDIR "/Progs and Site/game-java"

COPY . .

RUN javac game.java

CMD ["java", "game"]
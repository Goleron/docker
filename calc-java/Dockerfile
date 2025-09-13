FROM openjdk:alpine

LABEL version="1.0.1"

WORKDIR "/Progs and Site/calc-java"

COPY . .

RUN javac calc.java

CMD ["java", "calc"]
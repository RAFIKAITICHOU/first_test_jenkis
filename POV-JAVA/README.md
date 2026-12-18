# TP 30 – Pipeline CI/CD avec Jenkins

**Réalisé par : AIT ICHOU Rafik**

## Objectif

Mettre en place un pipeline CI/CD pour automatiser la compilation, les tests et le déploiement d’une application Spring Boot avec Jenkins, Maven et Docker.

## Technologies utilisées

- Spring Boot et Java
- Maven
- Git et GitHub
- Jenkins
- Docker
- ngrok et Webhook GitHub

## Fonctionnement du pipeline

`Git Push → GitHub → Webhook → ngrok → Jenkins → Maven → Docker`

Le pipeline récupère le code source, compile le projet, exécute les tests, construit l’image Docker `rafik/pos` et lance le conteneur `test-pos`.

## Résultats

- Build manuel #3 : réussi.
- Build automatique #4 : réussi après un push GitHub.
- Adresse prévue de l’application : http://localhost:8585

## Captures d’écran de réalisation

### Capture 1

![Capture 1](./1.png)

### Capture 2

![Capture 2](./2.png)

### Capture 3

![Capture 3](./3.png)

### Capture 4

![Capture 4](./4.png)

### Capture 5

![Capture 5](./5.png)

### Capture 6

![Capture 6](./6.png)

### Capture 7

![Capture 7](./7.png)

### Capture 8

![Capture 8](./8.png)

### Capture 9

![Capture 9](./9.png)

### Capture 10

![Capture 10](./10.png)

### Capture 11

![Capture 11](./11.png)

### Capture 12

![Capture 12](./12.png)

### Capture 13

![Capture 13](./13.png)

### Capture 14

![Capture 14](./14.png)

### Capture 15

![Capture 15](./15.png)

### Capture 16

![Capture 16](./16.png)

### Capture 17

![Capture 17](./17.png)

### Capture 18

![Capture 18](./18.png)

### Capture 19

![Capture 19](./19.png)

### Capture 20

![Capture 20](./20.png)

### Capture 21

![Capture 21](./21.png)

### Capture 22

![Capture 22](./22.png)

### Capture 23

![Capture 23](./23.png)

### Capture 24

![Capture 24](./24.png)

### Capture 25

![Capture 25](./25.png)

## Conclusion

Ce TP a permis de mettre en place une chaîne CI/CD fonctionnelle avec déclenchement automatique du pipeline après une modification du code sur GitHub.

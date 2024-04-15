Dans cette page, vous trouverez la procédure pour héberger votre serveur et votre base de données en ligne

## Matériel requis

- Un ordinateur avec Windows 10 ou plus
- Un accès internet
- Un compte sur [SmarterASP.NET](https://www.smarterasp.net/)
- Visual Studio 2019 ou plus

## Hébergement du serveur
Dans ce projet, nous hébergeons le serveur et la base de données sur https://www.smarterasp.net , pour les principales raisons suivantes:

- Essai gratuit de 60 jours
- SSL gratuit
- Pas de carte de crédit nécessaire
---
### Étapes

1. Créer un compte sur https://www.smarterasp.net. Après vous être connecté au site, clique sur button Try now:
![Activation](./Documentation/images/1.activation.png)

2. Vous serez diirrigé vers la page Hostings info, après avoir rempli le formulaire, cliquez **Next**
![Hostings info](./Documentation/images/2.hostingInfo.png)

3. et puis cliquez **Soumettre**
![Soumettre](./Documentation/images/3.soumettre.png)

4. Vous devez attendre du 1 à 3 miniutes avant que votre hébergement soit prêt.
![Attente](./Documentation/images/4.HosingStart.png)

5. Lorsque l'hébergement sera prêt vous verrez la page ci-dessous, vous cliquerez sur la boutton **connection CP**
![Connection CP](./Documentation/images/5.ConnectionCP.png)

6. Nous allons maintenant devoir récupérer les paramètres du site Web qui seront utilisés pour que Visual Studio publie le serveur sur l'hébergement. Vous devrez cliquer sur la petite flèche (étape 1) puis cliquer sur le bouton « Get Publish Setting »
![Get Publish Setting](./Documentation/images/6.GetPublishSetting.png)

7. Vous devez saugarchez ce fichier .Publish Settings dans votre ordinateur.
![Save Publish Setting](./Documentation/images/7.SavePublishSetting.png)

8. Parce que notre site Web a besoin d'une base de données. SmarterASP.net nous propose deux options: MySQL et SQLServer. Dans ce projet nous choisissons MySQL. Donc, vous suivez ces étapes
![MySQL](./Documentation/images/8.MySQL.png)

9. Puis vous cliquez Ajouter une base de données:
![Add Database](./Documentation/images/9.AddDatabase.png)

10. Choisissez nom de la base de données et mot de passe et cliquez soumettre:
![Set name Database](./Documentation/images/10.setNameDatabase.png)

11. Vous allez voir la page suivante qui vous dire ce que la base de données a été créée avec succès.
![Database created](./Documentation/images/11.DatabaseCreated.png)

12. Vous retrouverez les chaînes de connexion en cliquant sur le petit bouton (bouton 1).
![Connection String](./Documentation/images/12.ConnectionString.png)

13. Prenez une note de la chaîne de connexion et mettez à jour : connectionStrings dans fichier appsettings.json dans Visual Studio. Oubliez pas de mettre à jour **YOUR_DB_PASSWORD** par votre mot de passe de la base de données que vous avez créé dans étape 10.


14. Ouvrez votre solution avec Visual studio, et la publier avec option Import Profile et sélectionez le fichier .publishSettings que vous avez saugardez dans étape 7.
![Import Profile](./Documentation/images/14.ImportProfile.png)
 
15. Vous pouvez maintenant publier votre serveur sur l'hébergement.

16. Lorsque vous aurez installé l'application mobile, vous pourrez 
la mettre à jour avec l'url de votre serveur (procédure [ici](https://github.com/dodo-12-37/TrackSense_AppMobile/wiki/User-Manual#modifier-le-lien-de-lapi)).

## La suite !

Vous pouvez passer à la suite [ici](https://github.com/dodo-12-37/TrackSense/wiki/Home#4-application-mobile).

## Description de l'ensemble des URLs, verbes et données attendues/retournées par l'API.

Les éléments en <span style="background:yellow">____</span> sont en cours en priorité 1.

Les éléments en <span style="background:orange">____</span> sont en cours en priorité 2.

Les éléments en <span style="background:grey">____</span> sont terminés.


**Application**| **ViewModel** | **Action** | **URL** | **Type attendues** | **Données attendues** | **Type retour** | **Données retour** |
|---|---|---|---|---|---|---|---|
| Application mobile | User | POST | /user | JSON | ApplicationToken | N/A |  |
|  |  | GET | /users/{login} | String | Tokens | JSON |  |
|  |  | PUT | /users/{login} | string + JSON | Tokens | N/A |  |
|  |  | DELETE | /users/{login} | string | Tokens | N/A |  |
|  |  | GET | /users/availabilitylogin | JSON | ApplicationToken + Login | JSON | `"isAvailable":bool` |
|  |  | POST | /users/login | JSON | Login + Password + ApplicationToken | JSON | `UserToken` |
|  |  | POST | /users/logout | JSON | Tokens + ApplicationToken | N/A |  |
|  |  | POST | /users/logoutAll | JSON | Tokens + ApplicationToken | N/A |  |
| Application mobile | PlannedRide | POST | /plannedRides | JSON | Tokens + Données PlannedRide | N/A |  |
|  |  | GET | /plannedrides/{id} | GUID | Tokens | JSON |  |
|  |  | PUT | /plannedrides/{id} | GUID + JSON | Tokens + Données PlannedRide | N/A |  |
|  |  | DELETE | /plannedrides/{id} | GUID | Tokens + Id | N/A |  |
| <span style="background:yellow"> Application mobile </span> | CompletedRide |<span style="background:yellow">  POST </span> | /completedrides | JSON (voir CompletedRideModel ci-dessous) | Tokens + CompletedRideModel | N/A |  |
|  |  | <span style="background:yellow"> GET </span> | /completedrides/{id} | GUID | Tokens | JSON | (voir CompletedRideModel ci-dessous) |
|  |  | PUT | /completedrides/{id} | GUID + JSON | Tokens + Données PlannedRide | N/A |  |
| Application mobile | UserRidesStatistics | GET | /users/{login}/statistics | GUID | Tokens | JSON | `"UserRidesStats":UserRidesStats` |
| Application mobile | PlannedRideStatistics | GET | /plannedrides/{id}/statistics | GUID | Tokens | JSON | `"PlannedRideStats":PlannedRideStats, "AverageCompletedRideStats":AverageCompletedRideStats` |
| <span style="background:yellow"> Application mobile </span> | <span style="background:yellow"> UserCompletedRides </span> |  <span style="background:yellow"> GET </span> | /users/{login}/completedrides | String | Tokens | JSON | Voir UserCompletedRideModel ci-dessous |
| <span style="background:orange"> Application embarquée </span> | TrackSense | PATCH  | /tracksenses/{id} | String + CSV | Tokens + Location + Date + chute + vol | N/A  |  |
|  |  | POST| /tracksenses| JSON | Tokens + Tout| N/A|  |
| <span style="background:orange"> Application mobile </span> |  | GET | /tracksenses/{id}| string | Tokens| JSON | `"LastState":` |


## Models

1. CompletedRideModel :
```json
{
	"UserLogin": "Admin",					                # Login du user
	"CompletedRideId": "00000000-0000-0000-0000-000000000000", 	        # Guid généré par l'application embarquée
	"PlannedRideId": "00000000-0000-0000-0000-000000000000",		# Guid d'un trajet planifié. null si le trajet complété n'a pas de trajet planifié
	"CompletedRidePoints": 					                # Liste des points du trajet
	[
		{
			"Location": 
			{
				"LocationId": 0,		               # Incrément fait par la BD
				"Latitude":	0.0,		               # Issu de l'application embarquée
				"Longitude": 0.0,		               # Issu de l'application embarquée
				"Altitude": 0.0,		               # Issu de l'application embarquée
				"Speed": 0.0,			               # Issu de l'application embarquée
			},
			"RideStep": 0,				               # Position du point dans le trajet
			"Temperature": 0.0,			               # Issu de l'application embarquée
			"DateTime": 23-12-2022T12:00:12		               # Date d'acquisition du point. Issu de l'application embarquée
		}, ...
	],
	"Statistics":						               # Statistiques du trajet complété
	{
		"AverageSpeed": 0.0,				               # Vitesse moyenne
		"MaximumSpeed": 0.0,				               # Vitesse max
		"Distance": 0.0,				               # Distance totale
		"Calories": 0,					               # Calories dépensées
		"Duration": 12:00:12,				               # Temps total
		"Falls": 0					               # Nombre de chutes
	}
}
```
2. UserCompletedRideModel :
```json
{
    [
        {
             "CompletedRideId": "00000000-0000-0000-0000-000000000000", 
             "PlannedRideName": "xxxxxx"   OU   null,
             "StartedAt": 23-12-2022T12:00:12,
             "Duration": 12:00:12,
             "Distance": 0.0
        }, ...
    ]
}
```

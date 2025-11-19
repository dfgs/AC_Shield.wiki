# Introduction

AC_Shield est une solution de protection des utilisateurs contre les appels non solicités.
Les SBC audiocodes proposent des protections internes contre un certain nombre de menaces, mais n'apporte pas de mécanisme automatique lorsque les appels non solicités proviennent d'un partenaire de confiance (ex opérateur).

AC_Shield propose les fonctionalités ci dessous:
1.	Réception des CDR du SBC et maintien d’une table interne des numéros appelants à bloquer (avec un délai configurable de déblocage automatique)
2.	Génération périodique d’un fichier csv contenant les numéros bloqués, que l’on peut importer dans un dial plan
3.	Envoi d’un rapport email (une fois par jour) avec la liste des numéros bloqués
4. Exposition d’une API REST qui permet au SBC de demander si le numéro est bloqué. Via une call setup rule, le SBC peut alors rejeter l’appel. 
5. Redondance applicative

>NB : Si AC_Shield est indisponible, cela ne bloque pas les traitements d’appel par le SBC.

**Limitations**

La version actuelle ne permet pas de synchroniser les bases entres les deux serveurs AC_Shield (redondance).
Si l'un des serveur est down pendant une longue période, l'état des numéros bloqué peut différencier de l'autre serveur. Les états des deux machines se resynchronise naturellement au fil du temps.

# Prérequis

Pour utiliser AC_Shield il faut les pérequis ci dessous:
- Une machine sous windows (11 pro ou supérieur, windows 2019 server ou supérieur)
- 1 GB d'espace disque libre
- 8 GB de RAM
- .net 8.0
- Un compte admin local pour l'installation

Il est nécessaire d'ouvrir les flux réseau ci dessous:
- Source: IP du SBC
- Destination: IP de la machine AC_Shield
- Port: 515 UDP (réception des CDR/configurable)
- Port: 8080 TCP (Web service/configurable)

# Installation

Copier les fichiers binaires dans le dossier *C:\Programmes\AC_Shield*.
Ouvrir une commande ms-dos en mode administrateur. Lancer la commande ci dessous pour créer le service windows:

>sc.exe create "AC_Shield Service" binpath= "C:\Programmes\AC_Shield\AC_Shield.Service.exe"

Ouvrir les services Windows et paramétrer le service *AC_Shield Service* en démarrage automatique

[[/Images/1.png|Configuration du service]]

# Configuration AC_Shield

Pour configurer le service, il faut éditer le fichier *AC_Shield.Service.dll.config* présent dans le dossier *C:\Programmes\AC_Shield\\*
>NB: Il faut relancer le service pour que les modifications soient prises en compte

Les paramètres ci dessous sont disponibles:
- LogPath: L'emplacement des fichiers log. Ne pas modifier
- DatabasePath: L'emplacement de la base de données. Ne pas modifier
- CDRPort (515 par défaut): Défini le port utilisé pour recevoir les CDR
- RESTPort (8080 par défaut): Défini le port utilisé par les services REST
- IPGroup: Défini  l'IP group à analyser
- DBCleanIntervalSeconds: La période de purge des données présentes en base (en secondes)
- CDRRetentionSeconds: La période de rétention des CDR dans la base (en secondes). Cette valeur ne doit pas être trop grande afin de limitter la taille des fichiers. Elle doit être supérieur à RulesCheckIntervalSeconds et à CDRHistoryPeriodSeconds
- BlackListRetentionSeconds: La période de rétention des statistiques des appelants (en secondes). NB: Les appelants en cours de blocage ne sont pas purgés 
- RulesCheckIntervalSeconds: La période de vérification des appellants à bloquer (en secondes)
- CDRHistoryPeriodSeconds: La période (en secondes) prise en compte dans le calcul des statistiques des appelants
- MaxCallsThreshold: Le seuil d'appels au delà duquel l'appelant sera bloqué
- BlackListDurationSeconds: La durée (en secondes) de blocage d'un appelant
- DialPlanGenerateIntervalSeconds: La période (en secondes) de génération du fichiers dialplan. Attention, les fichiers générés ne sont pas purgés automatiquement (pour désactiver la génération, positionner la valeur -1)
- DialPlanName: Le nom du dialplan à utiliser dans l'export
- BlackListTag: Le tag à utiliser dans l'export du dialplan
- LogRotationIntervalSeconds: La période (en secondes) de rotation des fichiers de log
- LogFileRetention: Le nombre de fichiers de à conserver
- ReportGenerationTime: L'heure d'envoi du rapport email
- SMTPServer: L'adresse du serveur SMTP pour l'envoi du rapport mail (pour désactiver les rapports, laisser une valeur vide "")
- SMTPLogin: Le compte à utiliser sur le serveur SMTP. Si aucun compte n'est nécessaire, laisser une valeur vide ""
- SMTPPassword: Le mot de passe à utiliser sur le serveur SMTP. Si aucun mot de passe n'est nécessaire, laisser une valeur vide ""
- ReportFrom: Indique l'expéditeur du rapport mail
- ReportTo: Indique le destinataire du rapport mail
- ReportSubject: Indique le sujet du rapport mail


> Toutes les *RulesCheckIntervalSeconds* secondes, AC_Shield compte le nombre d'appels réalisés durant les *CDRHistoryPeriodSeconds* dernières secondes. Si le nombre d'appel dépasse *MaxCallsThreshold*, l'appelant sera bloqué durant au minimum *BlackListDurationSeconds*. /!\ En fonction de la configuration et des appels, la période de blocage peut être allongée de *CDRHistoryPeriodSeconds*.

# Configuration du SBC
## Configuration de l'envoi des CDR
Cette configuration est nécessaire pour n'envoyer que les informations pertinentes au serveur AC_Shield. Pour éviter toute surcharge, il ne faut pas rediriger tous les syslogs vers le serveur AC_Shield.

Naviguer dans le menu *Troubleshooting*, puis dans la section *CALL DETAIL RECORD->Call Detail Record Settings*

[[/Images/2.png|Configuration du SBC]]

Appliquer la configuration ci dessous

[[/Images/3.png|Configuration du SBC]]

>NB: Vous pouvez utiliser (en option) le champ *CDR Syslog Server IP Address* pour recevoir les CDR dans le syslog viewer

Naviguer dans le menu *Troubleshooting*, puis dans la section *LOGGING->Syslog Servers*

[[/Images/4.png|Configuration du SBC]]

Ajouter un nouvel élément et renseigner les valeurs ci dessous:
- Address: L'adresse IP du serveur AC_Shield
- Kafka Topic: *Vide*
- Kafka Connection String: *Vide*
- Port: Le port utilisé dans la configuration AC_Shield (CDRPort). Par défaut c'est le port 515
- Protocol: UDP
- Interface: L'interface utilisée pour envoyer les CDR (en général l'interface Admin)
- Information Type: CDR
- Severity Level: Notice
- Mode: Enable

Voici un exemple de configuration:

[[/Images/5.png|Configuration du SBC]]

> Répéter l'opération pour le second serveur en cas de redondance

## Configuration du Web Server (optionel)
Cette configuration est nécessaire si vous désirez bloquer les appelants identifiés par des appels REST vers AC_Shield (call setup rule)

Naviguer dans le menu *SETUP->IP NETWORK*, puis dans la section *WEB SERVICES->Remote Web Services*

[[/Images/6.png|Configuration du SBC]]

Ajouter un nouvel élément et renseigner les valeurs ci dessous:
- Section General->Name: AC_Shield
- Section General->Type: General
- Section General->Path: CallerPermission
- Section General->Number of Connections: 1
- Section Security: *Laisser par défaut*
- Section Authentication: *Laisser par défaut*
- Section Timeouts: *Laisser par défaut*
- Section Policy->Login Needed: Disable
- Section Policy->autres paramètres: *Laisser par défaut*

Voici un exemple de configuration:

[[/Images/7.png|Configuration du SBC]]

Dans l'élement nouvellement crée, cliquer sur *HTTP Remote Hosts*

Ajouter un nouvel élément et renseigner les valeurs ci dessous:
- Section General->Name: AC_Shield
- Section Transport->Address: L'adresse IP du serveur AC_Shield
- Section Transport->Port: Le port utilisé dans la configuration AC_Shield (RESTPort). Par défaut c'est le port 8080
- Section Transport->Interface: L'interface utilisée pour se connecter au service REST (en général l'interface Admin)
- Section Transport->Transport Type: HTTP
- Section Grouping: *Laisser par défaut*

Voici un exemple de configuration:

[[/Images/8.png|Configuration du SBC]]

> Répéter l'opération (remote host) pour le second serveur en cas de redondance

## Configuration d'une Call Setup Rule (optionel)
Cette configuration est nécessaire si vous désirez bloquer les appelants identifiés par des appels REST vers AC_Shield. Il faut avoir au préalable configuré le Web Server dans le SBC

Naviguer dans le menu *SETUP->SIGNALING & MEDIA*, puis dans la section *SIP DEFINITIONS->Call Setup Rules*

[[/Images/9.png|Configuration du SBC]]

Ajouter un nouvel élément et renseigner les valeurs ci dessous:
- Section General->Name: *Laisser vide*
- Section General->Rule Set ID: Choisir un ID disponible
- Section General->Request Type: HTTP GET
- Section General->Request Target: AC_Shield
- Section General->Request Key: param.call.src.user
- Section General->Attributes to Get: *Laisser vide*
- Section General->Row Role: Use Current Condition
- Section Action->Action Subject: SrcTags
- Section Action->Action Type: Add
- Section Action->Action Value: 'BlackList'

Voici un exemple de configuration:

[[/Images/10.png|Configuration du SBC]]

A la fin, appliquer le Rule Set ID sur l'IP group que vous désirez analyser (ex opérateur)

## Import du dial plan (optionel)
Cette configuration est nécessaire si vous désirez bloquer les appelants identifiés dans le dial plan

Naviguer dans le menu *SETUP->SIGNALING & MEDIA*, puis dans la section *SIP DEFINITIONS->Dial Plan*

[[/Images/13.png|Configuration du SBC]]

Ajouter un nouvel élément et renseigner les valeurs ci dessous:
- Section General->Name: Le nom du dialplan configuré dans AC_Shield (DialPlanName)
- Section General->Prefix Case Sensitivity: Enable

Une fois le nouvel élément sélectionné, cliquer le lien *Action->Import*

Choisir le fichier csv généré par AC_Shield et valider.

## Configuration d'un règle de routage pour bloquer les appels (optionel)
Vous pouvez maintenant créer une règle de routage en fonction du source tag (qui est positionné par le dial plan ou la call setup rule)

Naviguer dans le menu *SETUP->SIGNALING & MEDIA*, puis dans la section *SBC->Routing->IP-to-IP Routing*

[[/Images/11.png|Configuration du SBC]]

Insérer un nouvel élément en haut de liste, et renseigner les valeurs ci dessous (laisser les autres valeurs par défaut):
- Section General->Name: Terminate black list
- Section Match->Source IP Group: Any
- Section Match->Source Tag: BlackList
- Section Action->Destination Type: Internal
- Section Action->Internal Action Tag: Reply(Response='404')

Voici un exemple de configuration:

[[/Images/12.png|Configuration du SBC]]


# Troubleshooting

**Tests manuels**

Les services REST peuvent être testés manuellement depuis un navigateur:

Pour vérifier manuellement l'état de blocage d'un numéro (ex 1001)

http://localhost:8080/CallerPermission/1001

La page doit affichier soit allow soit block

Pour vérifier manuellement les 10 premiers CDR présents en base

http://localhost:8080/CDR/First/10

Pour vérifier manuellement les 10 derniers CDR présents en base

http://localhost:8080/CDR/Last/10

Pour vérifier manuellement les statistiques par appelant

http://localhost:8080/CallerReport


**Ouverture de ticket**

En cas d'incident, il faut collecter les fichiers ci dessous:
- Les fichiers présents dans le dossier *C:\ProgramData\AC_Shield* (.log et .db)
- Le fichier *AC_Shield.Service.dll.config* présent dans le dossier *C:\Programmes\AC_Shield\\*

**Problèmes connus:**
___
 Si AC_Shield est lancé avec différents comptes utilisateurs (ex en mode console et/ou en mode service), les fichiers présents dans *ProgramData* ne seront pas accessibles en écriture par chaque utilisateur (notemment les logs). Cela peut conduire à un plantage du service. Pour éviter cela, il faut attribuer les droits en lecture/écriture au dossier et fichiers présents dans *C:\ProgramData\AC_Shield\\* à tous les utilisateurs succeptibles d'executer le programme.

**FAQ**
- AC_Shield ne reçoit pas les CDR: Vérifier la bonne réception des CDR à l'aide de wireshark sur le port configuré. A défault, vérifier la configuration SBC et l'ouverture des flux
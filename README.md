# MediQueue

**Gestion répartie d’une file d’attente en clinique**  
Faculté des Sciences de Sfax · LSI 3 · Développement d’applications réparties

MediQueue suit le passage d’un patient depuis l’accueil jusqu’à la fin de sa consultation. Chaque service possède sa file prioritaire. Quand un médecin appelle le prochain patient, le numéro du ticket apparaît en salle d’attente. Lorsqu’une analyse est demandée, un laboratoire Python transmet son résultat au poste du médecin.

> **Simulation pédagogique, données fictives.** Les priorités, délais et résultats servent à démontrer le fonctionnement informatique de l’application.

![Écran public MediQueue affichant le ticket 12 appelé au service 1 et les files des trois services](docs/images/salle-attente.png)

[Installation](#installation) · [Lancement](#lancement) · [Comptes de démonstration](#comptes-de-démonstration) · [Architecture](#architecture) · [Tests](#tests)

## Parcours utilisateur

| Poste | Opérations disponibles |
| --- | --- |
| Accueil | Enregistrer un patient, consulter la liste et réserver un créneau. Le serveur détecte les chevauchements pour un même médecin. |
| Infirmier | Choisir un service, saisir le motif et attribuer une priorité de 1 à 5. Un triage de niveau 1 déclenche un code rouge. |
| Médecin | Consulter la file de son service, appeler le suivant, saisir les notes et la prescription, demander une analyse et recevoir les notifications. |
| Administration | Consulter l’attente moyenne et le nombre de consultations terminées par médecin pour la journée. |
| Salle d’attente | Suivre les numéros de tickets et le service appelé sur un écran public distinct. |

### Interface Swing

Les captures présentent les composants Swing de l’application avec des données de démonstration.

![Fenêtre de connexion du personnel avec les champs adresse e-mail et mot de passe](docs/images/connexion.png)

![Poste d’accueil avec la liste des patients fictifs et les actions d’enregistrement et de rendez-vous](docs/images/accueil.png)

## Installation

Prévoir un **JDK 8 complet**, Maven 3.9 et un bureau graphique pour Swing. Le JDK 8 fournit les API et les outils CORBA utilisés par le serveur. H2 et ActiveMQ sont téléchargés par Maven au premier build. Python et omniORBpy sont nécessaires pour le parcours laboratoire.

Depuis la racine du projet, vérifier le JDK utilisé par Maven puis compiler les quatre modules. Exemple PowerShell pour une installation Temurin dans le profil utilisateur :

```powershell
$env:JAVA_HOME = "$env:USERPROFILE\.jdks\temurin-8"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
mvn -version
mvn verify
```

Adapter `JAVA_HOME` au chemin local. Maven doit afficher Java `1.8`, puis `BUILD SUCCESS`. Sous Linux ou macOS, définir `JAVA_HOME` vers le JDK 8 et ajouter `$JAVA_HOME/bin` au `PATH` avant les mêmes commandes Maven.

**Laboratoire sous Windows 64 bits.** Avec Python 3.10 installé, préparer une fois l’environnement depuis la racine :

```powershell
py -3.10 -m venv .venv-lab
.\.venv-lab\Scripts\python.exe -m pip install omniorb-py==4.3.0.post5
```

Sous Linux, un environnement Conda peut réunir Python et omniORBpy :

```sh
conda create -n mediqueue-lab -c conda-forge python=3.12 omniorb omniorbpy
conda activate mediqueue-lab
```

## Lancement

Ouvrir **un terminal par composant**, chacun à la racine du projet. Vérifier que les terminaux Maven utilisent le JDK 8.

1. **Serveur clinique** — attendre le message « MediQueue prêt ». Ce processus ouvre H2, le registre RMI et le broker ActiveMQ.

   ```sh
   mvn -pl clinic-server -am compile exec:exec "-Dexec.mainClass=tn.fss.mediqueue.server.Main"
   ```

2. **Laboratoire** — sous Windows, attendre « Laboratoire prêt » avant la première demande d’analyse.

   ```powershell
   .\.venv-lab\Scripts\python.exe .\lab-python\lab_server.py
   ```

   Sous Linux ou macOS, depuis l’environnement omniORBpy actif, utiliser `python lab-python/lab_server.py`.

3. **Salle d’attente** — la fenêtre publique s’abonne aux mises à jour de la file.

   ```sh
   mvn -pl clinic-display -am compile exec:exec "-Dexec.mainClass=tn.fss.mediqueue.display.Main"
   ```

4. **Poste clinique** — se connecter avec l’un des comptes ci-dessous. **Ouvrir un autre poste** permet de travailler avec deux rôles en parallèle.

   ```sh
   mvn -pl clinic-client -am compile exec:exec "-Dexec.mainClass=tn.fss.mediqueue.client.Main"
   ```

Pour arrêter la démonstration, fermer les fenêtres Swing puis utiliser **Ctrl+C** dans les terminaux du laboratoire et du serveur. La base fichier H2 conserve les données entre deux lancements.

## Comptes de démonstration

Mot de passe commun : **`MediQueue-demo8`**. Une base neuve contient trois services, trois médecins et dix patients fictifs.

| Adresse | Poste ou service |
| --- | --- |
| `accueil@mediqueue.test` | Réception |
| `triage@mediqueue.test` | Triage infirmier |
| `medecin@mediqueue.test` | Médecine générale |
| `pediatre@mediqueue.test` | Pédiatrie |
| `cardiologue@mediqueue.test` | Cardiologie |
| `admin@mediqueue.test` | Administration |

### Démonstration en deux postes

1. Connecter le médecin de médecine générale et attendre la confirmation de son abonnement aux notifications.
2. Ouvrir un autre poste, connecter l’infirmier et trier un patient disponible en **médecine générale, priorité 1**. Repérer son numéro de ticket et l’alerte reçue par le médecin.
3. Sur le poste médecin, choisir **Appeler le suivant**. Comparer le ticket attribué avec celui affiché en salle d’attente.
4. Choisir **Demander une analyse**, saisir « Hémogramme fictif » et attendre le résultat dans **Alertes et notifications**. Pour clôturer la consultation, saisir une note puis valider.

## Architecture

```mermaid
flowchart LR
    C[Poste clinique Swing] -->|RMI| S[Serveur Java]
    S -->|JDBC| D[(H2 fichier)]
    S -->|Publication JMS| B[ActiveMQ embarqué]
    B -->|Appels et files| E[Salle d’attente Swing]
    B -->|Alertes et résultats| C
    S -->|CORBA via IOR| L[Laboratoire Python]
```

- **RMI** porte les opérations qui attendent une réponse immédiate, comme l’authentification ou l’attribution d’un ticket. Le client retrouve `ClinicService` dans le registre local sur le port **1099**.
- **JMS / ActiveMQ 5.15.16** diffuse les événements sur le port **61616**. L’écran écoute `clinic.queue.display`. Les alertes urgentes et les escalades utilisent `serviceId` pour cibler le service. Les résultats de laboratoire et rappels de rendez-vous utilisent `doctorId`.
- **JNDI** résout le service RMI, la fabrique de connexions JMS et les destinations. Pour utiliser un broker externe, définir `mediqueue.broker.embedded=false` et renseigner `java.naming.provider.url` dans la [configuration JNDI](clinic-common/src/main/resources/jndi.properties), puis relancer les composants Java.
- **CORBA / IIOP** relie Java et Python grâce au [contrat IDL](lab-python/lab.idl). Le laboratoire écrit sa référence dans `lab-python/lab.ior`. Java appelle `submit`, récupère le résultat avec `getResult`, puis avertit le médecin par JMS.
- **H2 / JDBC** conserve les patients, utilisateurs, tickets et rendez-vous dans `data/mediqueue.mv.db`. Les mots de passe sont hachés avec BCrypt. Au démarrage, le serveur recharge les passages en attente et les consultations en cours.

### Ordre de passage et concurrence

La file de chaque service est ordonnée par priorité, puis par heure d’arrivée et enfin par identifiant en cas d’égalité. Un verrou couvre le choix du ticket, son attribution en base et sa sortie de file. Deux médecins qui appellent simultanément ne peuvent donc pas recevoir le même ticket dans cette architecture à serveur unique.

Toutes les 15 secondes, le planificateur vérifie les délais. Par exemple, après 30 minutes au niveau 3, un ticket passe au niveau 2 et un événement d’escalade est diffusé. L’estimation affichée s’appuie sur les durées des dix dernières consultations terminées du service.

## Structure du projet

| Répertoire | Contenu |
| --- | --- |
| [clinic-common](clinic-common/) | Contrat RMI, modèles sérialisables, exceptions, configuration JNDI et composants partagés. |
| [clinic-server](clinic-server/) | Service RMI, accès JDBC, files prioritaires, planification, broker JMS et client CORBA. |
| [clinic-client](clinic-client/) | Interface du personnel, abonnements aux notifications et démonstration console. |
| [clinic-display](clinic-display/) | Interface publique de salle d’attente abonnée à JMS. |
| [lab-python](lab-python/) | Contrat IDL, liaisons Python et servant omniORBpy. |
| [docs/images](docs/images/) | Captures de l’interface utilisées dans ce document. |

## Tests

```sh
mvn test
```

Les six tests couvrent l’ordre de la file, l’escalade au seuil, l’appel concurrent de deux médecins, les conflits de rendez-vous, les statistiques et le filtrage JMS par service et par médecin. Ils utilisent une base et un broker de test isolés de la démonstration. [Tests JUnit](clinic-server/src/test/java/tn/fss/mediqueue/server/)

Pour observer les événements JMS en console, lancer la première commande dans un terminal, puis la seconde dans un autre. Le scénario ajoute deux patients fictifs et suppose la file de médecine générale vide et son médecin disponible.

```sh
mvn -pl clinic-client -am compile exec:exec "-Dexec.mainClass=tn.fss.mediqueue.client.console.QueueWatchMain"
mvn -pl clinic-client -am compile exec:exec "-Dexec.mainClass=tn.fss.mediqueue.client.console.ConsoleMain"
```

## Limites et pistes d’évolution

Les abonnements JMS sont non durables. Un poste fermé pendant une annonce peut manquer cet événement. L’écran public retrouve néanmoins l’état des files à la prochaine publication périodique. Un historique des notifications permettrait de retrouver les appels et les résultats après une déconnexion.

Le serveur clinique coordonne les attributions avec un verrou local. Une évolution vers plusieurs serveurs demanderait une attribution transactionnelle partagée en base. Le chiffrement des communications et la gestion individuelle des comptes seraient également nécessaires pour dépasser le cadre de la démonstration.

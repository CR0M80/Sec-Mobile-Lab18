# Sec-Mobile-Lab18 - By SAAD
depuis jadx-gui mainactivity.java

<img width="1177" height="921" alt="image" src="https://github.com/user-attachments/assets/7d36e1a7-f2aa-4071-aa11-3aa096850c5d" />
Analyse de l’application Une fonction appelée Password() existe mais elle n’est jamais appelée Elle récupère des chaînes depuis le fichier strings.xml Elle utilise une fonction native generateRandomStrings provenant de la bibliothèque firestorm

Le mot de passe est donc généré mais non exploité directement par l’application.

La solution consiste à forcer l’exécution de cette fonction avec Frida.

<img width="1055" height="557" alt="image" src="https://github.com/user-attachments/assets/53f8e9c0-61c5-4b41-bac3-3d1011b206ed" />
<img width="1919" height="529" alt="image" src="https://github.com/user-attachments/assets/f457e048-650c-49bd-abf7-376d4ead05d8" />
Résultat
Le mot de passe Firebase est extrait grâce à l’exécution forcée de la fonction.

Étape suivante : exploitation de Firebase

Dans le fichier strings.xml, on trouve :

La configuration Firebase Une adresse email

On dispose donc des informations nécessaires pour s’authentifier.

<img width="1025" height="584" alt="image" src="https://github.com/user-attachments/assets/0b833048-440c-4a9a-b6bc-366c9fd22cc2" />

FLAG: PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!0R!5_!t???}


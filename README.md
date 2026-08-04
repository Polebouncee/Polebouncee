# Portfolio Automatisme — TIA Portal / S7-1200

> Reconversion vers le métier d'**automaticien** (démarche VAE en cours). Projets complets développés sur **Siemens TIA Portal V21** (CPU S7-1200 1214C), programmés en **SCL**, supervisés sous **WinCC Basic**, testés sous **PLCSIM**.

📹 **Démo vidéo (60 s) :** *à venir* — cycle complet piloté depuis le pupitre HMI. En attendant : captures d'écran dans chaque dossier projet.

## Le projet en 30 secondes

Une **station de remplissage de bouteilles** complète, conçue de zéro comme en bureau d'études :

1. **Cahier des charges** → analyse fonctionnelle et GRAFCET sur papier
2. **Architecture PLC** : modes de marche (GEMMA simplifié), séquenceur, mode manuel sécurisé, arbitrage des sorties
3. **Supervision HMI** : pupitre KTP700 — synoptique animé, alarmes, réglages opérateur
4. **Tests systématiques** sous PLCSIM : cycle nominal, défauts, reprises, cas vicieux

## Projets

| Projet | Contenu | Concepts clés |
|---|---|---|
| [TIA Portal — Station de remplissage + supervision HMI](https://github.com/Polebouncee/tia-portal/tree/main/01-station-remplissage) | Machine complète + pupitre WinCC | Architecture DB global, modes de marche, GRAFCET→CASE, anti-blocage, contrat DB_HMI, alarmes, synoptique animé |

## Méthode de travail

- **Architecture d'abord** : DB global central (état machine), FB de modes, FB séquenceur, FB manuel, FC d'arbitrage — un seul bloc écrit les sorties physiques.
- **Sécurité d'abord** : arrêt d'urgence câblé NF (sécurité positive), repli sûr sur défaut, reprise volontaire et progressive (Défaut → Init → Manuel → Auto), jamais de reprise en cours de cycle.
- **Contrat d'interface HMI** : tout échange pupitre ↔ PLC passe par un DB dédié (`DB_HMI`) — frontière claire, maintenance simple.
- **Tests comme preuve** : chaque fonctionnalité a un scénario de test documenté ; chaque bug trouvé en test est consigné dans le README du projet.

## Compétences démontrées

| Domaine | Mise en œuvre concrète |
|---|---|
| Programmation SCL (IEC 61131-3 ST) | FB avec instances, multi-instance, UDT, fronts R_TRIG, temporisations IEC |
| Modes de marche | GEMMA simplifié, sécurité positive, reprise progressive |
| Séquencement | GRAFCET → séquenceur CASE, anti-blocage temporisé, arrêt fin de cycle |
| Supervision WinCC Basic | Vues, listes de textes, animations (visibilité, apparence), alarmes de bit, réglages opérateur |
| Mise en service & dépannage | Watch/force tables, PLCSIM, diagnostic méthodique de la chaîne capteur→programme→actionneur |
| Bonnes pratiques | Architecture en blocs, contrat DB_HMI, code documenté, cas vicieux (watchdog HMI) |

## Environnement

- TIA Portal V21 — SCL
- CPU 1214C DC/DC/DC — PLCSIM (simulation complète, aucun matériel requis)
- WinCC Basic — KTP700 Basic PN (Runtime simulé)

*Prochaines étapes : régulation PID (TD8 en cours), projet convoyeur multi-postes.*

<div align="center">

<img src="assets/koa-logo.svg" width="96" alt="Logo KoA : trois barres coiffées d'une couronne, l'or sur la plus haute" />

# KoA — Kingdom of Agents

**Le royaume, c'est votre poste de travail. Les agents, ce sont vos sessions Claude Code.<br/>KoA, c'est la salle du trône d'où vous les voyez tous.**

[![Version](https://img.shields.io/github/v/release/Happykiller/koa-releases?label=version&color=F6B12A&style=flat-square)](../../releases/latest)
[![Téléchargements](https://img.shields.io/github/downloads/Happykiller/koa-releases/total?label=t%C3%A9l%C3%A9chargements&color=45BCC2&style=flat-square)](../../releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20·%20x64-86A2D6?style=flat-square)
![WSL2](https://img.shields.io/badge/WSL2%20%2B%20Claude%20Code-requis-6FA98C?style=flat-square)

**[⬇ &nbsp;Télécharger la dernière version](../../releases/latest)** &nbsp;·&nbsp; **[▶ &nbsp;Essayer dans le navigateur](https://happykiller.github.io/koa-releases/)** &nbsp;·&nbsp; **[◆ &nbsp;Le framework agentique](https://happykiller.github.io/koa-releases/architecture.html)**

<img src="assets/vue-sessions.png" width="850" alt="KoA : en haut, un onglet par cluster, celui qui attend une autorisation le dit d'un losange or ; à gauche, les sessions de l'onglet ouvert — une attend une autorisation, une travaille, deux sont au repos — et à droite le terminal de la session ouverte, où l'agent rend son rapport" />

</div>

## Pourquoi KoA

Plusieurs sessions **Claude Code** tournent en parallèle, dans plusieurs projets, sous
plusieurs utilisateurs WSL. Sans outil : des terminaux ouverts à la main, des `su`, des `cd`,
des `claude` enchaînés — et plus aucune vue d'ensemble. Impossible de savoir d'un coup d'œil
laquelle attend une autorisation, laquelle a fini, laquelle tourne encore.

KoA est une application **Windows native** (WinUI 3) qui réunit tout ça dans une fenêtre :

| | |
|---|---|
| **Supervision** | l'état de toutes les sessions en un coup d'œil, même fenêtre réduite |
| **Sollicitation** | parler à une session précise sans aller la chercher |
| **Orchestration** | coordonner le travail entre agents, éviter les conflits |

## Organiser ses agents : le framework agentique

Une équipe d'agents pour tous vos projets, ou une par projet ? Où ranger le contexte, les skills
génériques, les skills de déploiement ? KoA répond par un framework : **une équipe définie une fois,
instanciée par frontière de confiance**, et cloisonnée par les accès plutôt que par la consigne.
Vos agents le lisent dans la librairie (`koa/architecture`) ; vous, en schémas sur
**[sa page dédiée](https://happykiller.github.io/koa-releases/architecture.html)**.

Vos agents et vos clusters s'appuient sur des éléments que KoA tient pour eux, sans qu'aucun projet
ne les porte :

- **la librairie** — les profils de l'équipe (PO, lead tech, QA, DevOps, SecOps, orchestrateur), leurs
  contrats et la méthode de chantier, lus par vos agents au lieu d'être recopiés ;
- **les skills** — la marketplace [`koa-skills`](https://github.com/Happykiller/koa-skills), épinglée par
  version : les gestes de chaque rôle, et ceux de l'orchestrateur, du tour de table à la livraison ;
- **le coffre de chaque cluster** — `kubeconfig`, comptes, clés, jetons : ce qu'aucun dépôt ne doit tracker,
  chiffré sur le poste, qu'un agent dépose dans sa distro sans en voir la valeur ;
- **la Cantina et son audit** — les tables où une équipe se parle, cluster par cluster, et la rétrospective
  de ce qui s'y est dit et fait.

## Le langage d'état

Toute l'identité de KoA tient dans six états, lisibles par **couleur + forme + libellé** —
jamais par la couleur seule :

<div align="center">
<img src="assets/etats.svg" width="712" alt="Les six états : Autorisation (losange or), Erreur (triangle rouge), En cours (disque cyan), Démarrage (anneau bleu), Inactif (anneau gris), Terminé (coche verte)" />
</div>

L'or est **réservé** à la session qui vous attend : seule à pulser, et lisible jusque sur l'onglet
d'un autre espace. Une session bloquée sur une permission ne peut pas se noyer dans le flux.

## Ce que KoA sait faire

- **Toutes vos sessions dans une barre latérale** — pastille d'état, activité en clair, durée,
  branche et statut git. Quatre largeurs, du rail de 64 px qui garde la supervision en vision
  périphérique à la vue large où toutes les actions sont visibles.
- **Un espace par cluster** — un onglet par portefeuille de projets, et la barre ne montre que le sien,
  sans jamais cacher ce qui attend ailleurs : l'onglet d'à côté porte le losange or. Chaque cluster a sa
  **fiche** : son équipe entière, rôle par rôle, et « Ouvrir l'équipe » d'un geste. Le catalogue, la
  Cantina et la Librairie s'ouvrent sur l'espace de l'onglet.
- **Une équipe qui travaille par chantier** — l'orchestrateur fait le tour de la table avant de rien
  déléguer, vous soumet un plan en vagues une seule fois, puis délègue par fiches ; la recette et la
  sécurité interviennent quand une feature se finalise et quand vous livrez.
- **Auditer une table** — « Auditer… » sur une table de la Cantina, puis « Arrêter l'audit… » : KoA écrit
  la rétrospective — ce qui s'est dit, ce que chaque agent a fait outil par outil, et les constats mesurés :

  « Inviter… » y fait asseoir un agent que KoA n'a pas lancé, à cette seule table, jusqu'à ce que vous révoquiez l'invitation.

  <img src="assets/cantina.png" width="850" alt="La Cantina : la table d'un chantier, son mode de portage, les boutons Exporter et Auditer, et le compte rendu de l'orchestrateur — livré en 0.1.0, ce qui a été fait, ce qui ne l'a pas été, et ce qui n'a pas pu être vérifié" />

- **Un coffre par cluster** — des éléments à champs libres, gérés depuis la carte du cluster : révéler,
  copier, historique, corbeille, journal des accès. Les agents y déposent et y publient, les seeds y puisent :

  <img src="assets/coffre.png" width="850" alt="Le coffre d'un cluster : une note des environnements, un jeton et le compte d'une base de recette, chacun avec sa description pour les agents ; les valeurs secrètes masquées, à révéler ou copier à la demande" />
- **Autoriser ou refuser sans ouvrir la session** — la demande de l'agent s'affiche sur la
  vignette, deux boutons suffisent. Et quand la fenêtre est réduite, le **dock** garde la
  session la plus urgente à portée de clic :

  <img src="assets/dock.png" width="689" alt="Le dock : compteurs d'état, la session la plus urgente, et les boutons Autoriser / Refuser" />

- **Répondre à un agent depuis sa vignette** — sans quitter ce que vous étiez en train de faire.
- **Un vrai terminal** — chaque session vit dans un terminal complet, au thème assorti à
  l'application, pas dans un aperçu.
- **Un catalogue de raccourcis** — distro, utilisateur, répertoire, commande de pré-lancement ;
  groupes réordonnables, couleur et icône par projet, recherche, lancement rapide sans rien
  enregistrer. Et **plusieurs façons d'ouvrir chaque contexte** : avec Claude (ou Codex, ou
  Claude isolé dans un worktree git), en shell nu, dans VS Code, ou dans l'Explorateur Windows.

  <img src="assets/catalogue.png" width="850" alt="Le catalogue en cartes, ouvert sur l'espace de l'onglet — « Tous les espaces » rend le reste du poste : des raccourcis rangés en groupes repliables, colorés, iconés et décrits, chacun portant son bouton Claude scindé, puis terminal, VS Code et Explorateur" />

- **Une adresse par session** — chaque agent Claude porte son `@contexte-label`, copiable d'un
  clic : le nom sous lequel les autres sessions du poste peuvent lui parler.
- **Claude, Codex ou terminal, d'un coup d'œil** — chaque vignette porte son étiquette, et
  **Codex** s'ouvre dans vos contextes comme Claude (sans supervision d'état : il n'émet pas les
  signaux qu'elle exige).
- **Un catalogue qui se range** — raccourcis et groupes déplaçables, groupes repliables,
  renommables, fusionnables ; une description par raccourci ; les sessions récentes en première
  section, et une seule recherche pour tout.
- **Un raccourci se règle en le regardant** — sa carte se dessine pendant la saisie : couleur,
  icône, cluster, ce qu'il impose à ses agents. Une centaine d'icônes cherchables, une couleur
  libre si la palette ne suffit pas — à condition qu'elle reste mate, pour ne jamais se lire comme
  un état :

  <img src="assets/formulaire.png" width="850" alt="Le formulaire d'un raccourci : l'aperçu de sa carte en tête, les rangées de couleurs et d'icônes, puis deux colonnes — contexte d'un côté, rangement et agent de l'autre — et la section Avancé repliée" />

- **Mises à jour sans couper vos agents** — le démon qui tient les sessions survit à
  l'installation : seule la fenêtre se ferme.
- **Reprendre une conversation** — repartir où l'agent s'était arrêté, depuis les sessions
  récentes du catalogue. Au redémarrage, KoA propose de rouvrir les sessions restées ouvertes :

  <img src="assets/accueil.png" width="850" alt="La page d'accueil de KoA : le bandeau de reprise propose de rouvrir les quatre sessions ouvertes à la dernière fermeture" />
- **Multi-utilisateurs, multi-distros** — chaque session tourne sous l'utilisateur et la
  distribution WSL de son projet, sans se marcher dessus.
- **Chaque front à son adresse** — `http://5173.debian.localhost/` ouvre le serveur de dev
  d'une distro, sans DNS ni droits d'administrateur. Une distro au réseau isolé a ses ports à
  elle : deux distros servent chacune leur port 80, ouvertes côte à côte.

## Sous le capot

KoA injecte un identifiant dans l'environnement de l'agent au lancement ; un hook déployé
automatiquement le renvoie avec le `session_id` de Claude Code. La corrélation est explicite
dès la première seconde — aucune heuristique. Les hooks sont la seule source de vérité du
statut temps réel ; le transcript ne sert qu'à la relecture.

## Installer

👉 **[Télécharger la dernière version](../../releases/latest)** — deux fichiers y sont joints :

| Fichier | Pour qui |
|---|---|
| `KoA-<version>-win-x64.msi` | **le plus simple** — double-clic, aucun droit d'administrateur, raccourci au menu Démarrer, désinstallation propre |
| `KoA-<version>-win-x64.zip` | qui préfère ne rien installer, ou dont l'entreprise bloque les `.msi` |

**Windows affichera « Windows a protégé votre ordinateur »** : le paquet n'est pas signé — ce
n'est pas une menace détectée, c'est l'absence de signature.

Plutôt que de cliquer *Exécuter quand même* sans rien vérifier, deux gestes dans PowerShell, une
fois pour toutes : `Get-FileHash` pour comparer l'empreinte à celle publiée dans la release, puis
`Unblock-File` pour retirer le marquage « téléchargé depuis Internet ». L'avertissement ne revient
plus pour ce fichier. Les deux commandes exactes et l'empreinte de la version sont **en bas de la
page de la release**.

<details>
<summary><strong>Si vous prenez le <code>.zip</code> — à lire avant de lancer</strong></summary>

**Extrayez-le avant de lancer KoA** — clic droit sur l'archive → *Extraire tout*.

Double-cliquer `Koa.App.exe` depuis l'aperçu du zip fait apparaître un message réclamant
l'installation du **.NET Desktop Runtime**. Ce message est trompeur : le runtime est bien dans
l'archive, mais Windows n'aura extrait qu'un fichier sur 599. **Ne l'installez pas**, cela ne
débloquerait rien.

</details>

### Prérequis

Deux choses qu'aucun paquet ne peut embarquer :

- **WSL2**, avec au moins une distribution et **Claude Code** installé dedans ;
- le **runtime WebView2** — déjà présent sur un Windows à jour.

Windows 10 version 2004 ou plus récent, 64 bits.

### Au premier lancement

KoA dépose son hook dans `~/.koa/` et fusionne les entrées nécessaires dans le
`~/.claude/settings.json` de la distribution, après sauvegarde en `settings.json.koa-backup`.
Sans ce hook, les sessions s'ouvrent mais leur état n'est pas suivi.

Vos données — catalogue, sessions, journaux — vivent dans `%LOCALAPPDATA%\Koa`. **La
désinstallation ne les touche pas.**

## Remonter un défaut

Indiquez la version affichée en haut à gauche de la fenêtre, et joignez le journal du jour :

```
%LOCALAPPDATA%\Koa\logs\koa-AAAAMMJJ.log
```

Pour un journal détaillé, lancez KoA avec `KOA_LOG_LEVEL=Verbose`.

---

<div align="center">

<img src="assets/koa-logo.svg" width="28" alt="" />

Ce dépôt ne contient **que les binaires** et leurs notes de version. Les sources sont privées.

</div>

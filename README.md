# OTA Blocker Profile

Profil de configuration pour empêcher un iPhone de proposer / télécharger les mises à jour iOS (OTA), par exemple pour rester sur iOS 27.0 en attendant un jailbreak.

## ⚠️ À lire avant

Il existe deux méthodes, et elles n'ont pas la même fiabilité :

1. **Méthode prouvée (recommandée) : le profil bêta tvOS signé par Apple.**
   C'est la méthode utilisée depuis des années par la communauté jailbreak : le profil pointe le catalogue de mises à jour vers tvOS, l'iPhone ne trouve aucune mise à jour iOS compatible et affiche « iOS est à jour ». La version actuelle est le **profil tvOS 26** (confirmé fonctionnel à nouveau en juin 2026, page mise à jour le 6 décembre 2026).
   - Lien d'installation (à ouvrir **dans Safari sur l'iPhone**) : https://betaprofiles.dev/install/block-ota/
   - Ce profil est **signé par Apple** : on ne peut pas le créer ni le re-signer soi-même, donc il n'est pas hébergé dans ce repo. Il **expire** (environ un an) : après expiration, iOS recommence à chercher des mises à jour, il faut installer le profil de l'année suivante.
   - Après installation et redémarrage, vérifie dans **Réglages → Général → Mise à jour logicielle** : ça doit afficher « iOS est à jour » même si une version plus récente existe.

2. **Profil DNS expérimental inclus dans ce repo : `OTA-Blocker.mobileconfig`**
   Profil DNS chiffré (comme celui de SideInstaller) qui ne concerne que les domaines de mise à jour Apple (`mesu.apple.com`, `gdmf.apple.com`, `swscan.apple.com`, `appldnld.apple.com`, `xp.apple.com`) et les envoie vers un endpoint DNS-over-HTTPS qui ne répond pas comme un serveur DNS, pour empêcher leur résolution. Le reste du trafic n'est pas touché.
   - **Non testé sur appareil réel.** iOS peut retomber sur le DNS normal si l'endpoint échoue. Ne compte pas dessus seul : vérifie le résultat dans Mise à jour logicielle, et préfère la méthode tvOS ci-dessus.
   - Il n'installe ni VPN, ni certificat, ni MDM. Il est non signé (iOS affichera « Non signé », c'est normal pour un profil fait maison).

## Avant d'installer (les deux méthodes)

1. **Réglages → Général → Mise à jour logicielle → Mises à jour automatiques** : désactive le téléchargement et l'installation automatiques.
2. Si une mise à jour est déjà téléchargée : **Réglages → Général → Stockage iPhone**, sélectionne la mise à jour iOS en attente et supprime-la.
3. Si tu es inscrit aux bêtas : **Mise à jour logicielle → Mises à jour bêta → Désactivé**.
4. Supprime tout ancien profil tvOS / OTA déjà installé (**Réglages → Général → VPN et gestion de l'appareil**) : un seul profil de ce type à la fois.

## Installer le profil DNS de ce repo

1. Sur l'iPhone, ouvre le fichier brut dans Safari :
   `https://raw.githubusercontent.com/Mr3242-Scripter/OTA-Blocker-Profile/main/OTA-Blocker.mobileconfig`
   (si Safari l'affiche en texte, télécharge-le puis ouvre-le depuis l'app Fichiers / iCloud Drive)
2. Autorise le téléchargement du profil.
3. **Réglages → Profil téléchargé → Installer**, entre ton code, confirme.
4. Redémarre l'iPhone.
5. Vérifie dans **Réglages → Général → Mise à jour logicielle**. Si une mise à jour plus récente s'affiche encore, ce profil ne suffit pas sur ton appareil : installe le profil tvOS de la méthode 1.

## Retirer le profil

1. **Réglages → Général → VPN et gestion de l'appareil**
2. Sélectionne le profil (OTA Blocker ou OTA Update Blocker), **Supprimer le profil**, entre ton code.
3. Redémarre. Les mises à jour redeviennent normales immédiatement — attention, l'iPhone peut alors proposer la dernière version d'iOS.

## Notes

- Rester sur une vieille version d'iOS = pas de correctifs de sécurité. C'est un choix, par exemple en attendant un jailbreak (iOS 27.0–27.2.1 pour l'exploit Terminus / démo Slopamine A12/A13). Ne mets pas à jour vers iOS 27.3 si tu vises cette plage.
- Aucun secret, aucun compte, aucun serveur tiers dans le profil de ce repo : juste les 5 domaines ci-dessus.

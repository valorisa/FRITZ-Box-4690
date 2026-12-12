# FRITZ!Box 4690 — Analyse technique et documentation

Étude technique du routeur FRITZ!Box 4690 : matériel, Wi-Fi 7, réseau
multi-gigabit, FRITZ!OS, sécurité, Mesh et domotique.

---

## Sommaire

- [1. Présentation](#1-présentation)
- [2. Caractéristiques techniques](#2-caractéristiques-techniques)
- [3. Connectique réseau](#3-connectique-réseau)
- [4. Wi-Fi 7 et performances](#4-wi-fi-7-et-performances)
- [5. FRITZ!OS et administration](#5-fritzos-et-administration)
- [6. Sécurité et VPN](#6-sécurité-et-vpn)
- [7. Réseau Mesh](#7-réseau-mesh)
- [8. Domotique et téléphonie](#8-domotique-et-téléphonie)
- [9. Stockage et fonctions multimédias](#9-stockage-et-fonctions-multimédias)
- [10. Limites et points de vigilance](#10-limites-et-points-de-vigilance)
- [11. Analyse du test de Korben](#11-analyse-du-test-de-korben)
- [12. Usages concernés](#12-usages-concernés)
- [13. Sources](#13-sources)

---

## 1. Présentation

La **FRITZ!Box 4690**, commercialisée par FRITZ! (anciennement AVM), est un
routeur réseau domestique conçu pour les connexions Internet haut débit,
notamment les accès fibre optique multi-gigabit.

Elle intègre le Wi-Fi 7, plusieurs interfaces Ethernet multi-gigabit et le
système d'exploitation FRITZ!OS.

Il ne s'agit pas d'un modem fibre optique, DSL ou câble intégré : le routeur
utilise une connexion Internet existante, généralement fournie par un modem ou
un équipement opérateur.

Ses principales fonctions sont :

- le routage et le partage de la connexion Internet ;
- le réseau local Ethernet multi-gigabit ;
- le réseau sans fil Wi-Fi 7 ;
- la gestion des appareils connectés ;
- le contrôle parental et le filtrage ;
- les connexions VPN ;
- le réseau Mesh avec les équipements FRITZ! compatibles ;
- certaines fonctions de téléphonie et de domotique DECT.

## 2. Caractéristiques techniques

| Caractéristique | Spécification |
| --- | --- |
| Fabricant | FRITZ! (anciennement AVM) |
| Modèle | FRITZ!Box 4690 |
| Référence produit | 20003098 |
| Type | Routeur sans modem intégré |
| Normes Wi-Fi | Wi-Fi 7 en 5 GHz ; Wi-Fi 6 en 2,4 GHz |
| Bande 2,4 GHz | Jusqu'à 1 200 Mbit/s |
| Bande 5 GHz | Jusqu'à 5 760 Mbit/s |
| Débit Wi-Fi cumulé annoncé | Environ 6,9 Gbit/s |
| WAN | 1 port 10 Gbit/s |
| LAN | 1 port 10 Gbit/s |
| Autres ports LAN | 3 ports 2,5 Gbit/s |
| USB | 1 port USB 3.0 |
| Domotique | DECT ULE |
| VPN | WireGuard et IPSec |
| Garantie fabricant | Jusqu'à 5 ans, selon les conditions applicables |

Les spécifications doivent être vérifiées dans la documentation officielle
correspondant à la version et au marché concernés. Les débits radio indiqués
sont des débits théoriques maximaux, pas des débits applicatifs garantis.

## 3. Connectique réseau

La FRITZ!Box 4690 dispose de cinq interfaces Ethernet :

- 1 port WAN/LAN 10 Gbit/s ;
- 1 port LAN 10 Gbit/s ;
- 3 ports LAN 2,5 Gbit/s.

Cette configuration permet notamment de raccorder :

- un modem ou un terminal fibre (ONT) compatible ;
- un ordinateur équipé d'une carte réseau 10 GbE ;
- un NAS disposant d'une interface 2,5 ou 10 GbE ;
- un commutateur Ethernet multi-gigabit ;
- plusieurs équipements réseau filaires.

### Exemple d'architecture

```text
              INTERNET
                  |
            Modem / ONT
                  |
             WAN 10 Gb/s
                  |
          FRITZ!Box 4690
                  |
       +----------+----------+
       |          |          |
    LAN 10G    LAN 2,5G   LAN 2,5G
       |          |          |
      NAS       PC fixe    Switch
                             |
                       Autres appareils
```

**Attention :** la présence d'un port 10 Gbit/s ne garantit pas que la
connexion Internet atteindra ce débit. L'abonnement, le modem ou ONT, le
câblage et les équipements terminaux doivent également être compatibles.

## 4. Wi-Fi 7 et performances

La FRITZ!Box 4690 utilise le Wi-Fi 7 (IEEE 802.11be) sur la bande 5 GHz et le
Wi-Fi 6 (IEEE 802.11ax) sur la bande 2,4 GHz.

Les débits maximaux annoncés sont :

| Bande | Norme | Débit théorique annoncé |
| --- | --- | ---: |
| 2,4 GHz | Wi-Fi 6 | 1 200 Mbit/s |
| 5 GHz | Wi-Fi 7 | 5 760 Mbit/s |
| Total annoncé | Wi-Fi 6 / Wi-Fi 7 | Environ 6,9 Gbit/s |

La configuration radio annoncée est de type 4 × 4 MIMO. Les performances
réellement obtenues dépendent notamment :

- du nombre de flux spatiaux pris en charge par le client ;
- de la largeur du canal radio ;
- de la distance entre le routeur et l'appareil ;
- des obstacles et des interférences ;
- des capacités de l'interface réseau ;
- des conditions d'utilisation du réseau.

Un appareil Wi-Fi 2 × 2 ne bénéficie pas de la totalité des capacités radio
d'un routeur 4 × 4. Il faut donc distinguer le débit physique théorique de la
liaison Wi-Fi du débit réellement disponible pour les applications.

## 5. FRITZ!OS et administration

FRITZ!OS est le système logiciel qui centralise la configuration et
l'administration du réseau.

L'interface d'administration est accessible depuis un navigateur Web sur le
réseau local.

Parmi les fonctionnalités proposées figurent :

- la gestion des appareils connectés ;
- la configuration du réseau local ;
- la gestion des réseaux Wi-Fi ;
- le réseau invité ;
- le contrôle parental ;
- le filtrage des accès ;
- la priorisation du trafic ;
- la configuration VPN ;
- la gestion des appareils domotiques ;
- les mises à jour logicielles.

L'administration locale ne nécessite pas, pour les opérations courantes, de
créer obligatoirement un compte auprès du constructeur.

## 6. Sécurité et VPN

La FRITZ!Box 4690 intègre plusieurs mécanismes de protection, dont :

- pare-feu et NAT ;
- chiffrement Wi-Fi selon les modes pris en charge ;
- contrôle parental ;
- filtrage des accès ;
- gestion des redirections de ports ;
- mises à jour de FRITZ!OS ;
- VPN WireGuard et IPSec.

### WireGuard

WireGuard permet de créer un tunnel VPN entre le réseau domestique et un
appareil distant.

Cela peut notamment servir à accéder à un NAS, à des ressources locales ou à
certains services du réseau domestique depuis l'extérieur.

La sécurité effective dépend toutefois de la configuration, de la gestion des
clés, de la protection des appareils clients et de la maintenance du routeur.

## 7. Réseau Mesh

La FRITZ!Box 4690 peut servir de centrale à un réseau Mesh composé
d'équipements FRITZ! compatibles.

Le Mesh permet d'étendre la couverture sans fil à plusieurs pièces ou étages.
Les appareils compatibles peuvent être intégrés au réseau afin de faciliter la
gestion centralisée et l'itinérance entre les points d'accès.

Le raccordement filaire des répéteurs, lorsqu'il est possible, peut
améliorer la capacité disponible et éviter de consacrer une partie du temps
d'antenne à la liaison de retour sans fil.

## 8. Domotique et téléphonie

### Domotique

La FRITZ!Box 4690 prend en charge des équipements domotiques compatibles DECT
ULE.

Selon les équipements et les fonctions prises en charge par FRITZ!OS, cela
peut inclure :

- la programmation horaire ;
- des automatisations ;
- la gestion de prises connectées ;
- le suivi de la consommation électrique ;
- le contrôle depuis l'interface FRITZ!OS.

**Limite importante :** la prise en charge de DECT ULE ne signifie pas une
compatibilité universelle avec les équipements Zigbee ou Matter. Il faut
vérifier les protocoles explicitement pris en charge avant tout achat.

### Téléphonie

Les fonctions de téléphonie et les interfaces disponibles doivent être
vérifiées dans la fiche technique officielle du modèle et selon la
configuration opérateur. Ne pas présumer que toutes les fonctions d'autres
modèles FRITZ!Box sont présentes sur la 4690.

## 9. Stockage et fonctions multimédias

Le port USB 3.0 permet de raccorder certains périphériques compatibles,
notamment un support de stockage ou une imprimante.

FRITZ!OS propose des fonctions réseau telles que FRITZ!NAS et, selon les
versions et les formats pris en charge, des fonctions de serveur multimédia.

Un routeur ne remplace toutefois pas nécessairement un NAS dédié : les
performances, les possibilités de sauvegarde, la capacité et la redondance
sont différentes.

## 10. Limites et points de vigilance

### Absence de modem intégré

La FRITZ!Box 4690 nécessite un équipement assurant la terminaison de la
connexion Internet. La compatibilité avec l'installation de l'opérateur doit
être vérifiée avant l'achat.

### Débits Wi-Fi théoriques

Les débits maximaux annoncés ne correspondent pas aux débits applicatifs
réellement obtenus. Les capacités des appareils clients jouent un rôle
déterminant.

### Compatibilité domotique

La compatibilité DECT ULE ne garantit pas la prise en charge directe de Zigbee
ou Matter. Les besoins domotiques doivent être comparés aux protocoles
effectivement supportés.

### Prix

Le prix varie selon le pays, le revendeur et les promotions. Il convient de
consulter le tarif actuel plutôt que de reprendre un prix ancien comme une
valeur permanente.

### Compatibilité opérateur

Avant l'installation, vérifier notamment :

- la possibilité de placer l'équipement opérateur en mode bridge, si
  nécessaire ;
- la présence d'un ONT ou d'un modem externe ;
- les éventuelles contraintes VLAN ;
- les paramètres d'authentification ;
- la compatibilité avec les services de téléphonie et de télévision ;
- les conditions imposées par le fournisseur d'accès.

## 11. Analyse du test de Korben

Korben a publié un test de la FRITZ!Box 4690 :

[Lire le test de Korben](https://korben.info/fritz-box-4690-test.html)

L'article présente notamment les fonctions réseau, le Wi-Fi, l'écosystème
FRITZ! et les possibilités de domotique.

### Précaution méthodologique

L'article indique un partenariat avec FRITZ! et la mise à disposition du
matériel pour le test. Cette information doit être prise en compte dans
l'évaluation de l'indépendance éditoriale ; elle ne suffit cependant pas à
invalider les observations techniques.

Pour évaluer rigoureusement les conclusions du test, il faut distinguer :

1. les caractéristiques confirmées par la documentation du constructeur ;
2. les mesures effectivement réalisées et leurs conditions ;
3. les observations d'utilisation ;
4. les appréciations subjectives ;
5. les limites qui n'ont pas été testées.

Le présent dépôt ne prétend pas constituer un essai matériel personnel ni
reproduire des mesures indépendantes.

## 12. Usages concernés

La FRITZ!Box 4690 peut être pertinente pour :

- les connexions fibre multi-gigabit ;
- les réseaux domestiques équipés en 2,5 ou 10 GbE ;
- les utilisateurs souhaitant centraliser l'administration de leur réseau ;
- les installations nécessitant plusieurs points d'accès Wi-Fi ;
- les utilisateurs intéressés par les fonctions VPN et le contrôle parental ;
- les environnements domotiques compatibles avec les protocoles
  effectivement pris en charge.

Elle sera potentiellement surdimensionnée pour une installation limitée à une
connexion Internet 1 Gbit/s et ne nécessitant aucune fonctionnalité réseau
avancée.

## 13. Sources

### Documentation officielle

- [Fiche produit officielle FRITZ!Box 4690][fritz-product]
- [FRITZ! — site officiel](https://fritz.com/fr-fr)
- [FRITZ! — assistance](https://fritz.com/fr-fr/service)

### Tests et analyses

- [Test de la FRITZ!Box 4690 par Korben][korben-test]

---

## Licence et attribution

Ce dépôt constitue une documentation technique et une analyse documentaire du
produit. Il n'est ni affilié à FRITZ!, ni sponsorisé par le constructeur.

FRITZ! et FRITZ!Box sont des marques appartenant à leurs détenteurs
respectifs. Les caractéristiques techniques sont rapportées à partir des
sources citées. Les marques, noms de produits et contenus tiers restent la
propriété de leurs titulaires.

**Auteur :** [valorisa](https://github.com/valorisa)

[fritz-product]: https://fritz.com/fr-fr/products/fritz-box-4690-20003098
[korben-test]: https://korben.info/fritz-box-4690-test.html

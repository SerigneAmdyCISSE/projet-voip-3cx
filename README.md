# projet-voip-3cx
# 📞 Déploiement d'une infrastructure de téléphonie IP (3CX)

![3CX](https://img.shields.io/badge/3CX-IPBX-0D9E51?style=for-the-badge)
![SIP](https://img.shields.io/badge/Protocol-SIP%20/%20RTP-1a56e8?style=for-the-badge)
![Stormshield](https://img.shields.io/badge/Stormshield-Firewall-E30613?style=for-the-badge)

## 📝 Description du projet
Ce projet d'ingénierie réseaux (SAÉ 3.ROM.04) valide mes compétences en déploiement et sécurisation de flux temps réel (Voix/Vidéo sur IP). 
Il consiste en l'installation d'un autocommutateur téléphonique IP (IPBX 3CX) sur environnement Debian, la configuration d'un plan de numérotation avancé (Groupes et SVA) pour une entreprise multi-sites, et l'intégration sécurisée de cette architecture derrière un pare-feu matériel de type Stormshield.

## 📄 Accès au compte rendu
🚧 *Le compte rendu technique détaillé incluant la configuration du Trunk SIP, l'analyse des trames RTP et les règles de filtrage Stormshield est actuellement en cours de finalisation et sera déposé ici prochainement.*

## 🛠️ Solutions Techniques Déployées

1. **Configuration Avancée de l'IPBX (3CX) :**
   * Création et gestion de **Groupes d'appels (Ring Groups)** pour distribuer la charge.
   * Mise en œuvre d'un **Serveur Vocal Automatisé (SVA / SVI)** avec gestion des horaires et routage par saisie DTMF.
2. **Interconnexion Télécom (Trunking) :**
   * Configuration d'un Trunk SIP vers un opérateur simulant le réseau public (PSTN).
   * Établissement d'un pont (Bridge) pour connecter l'IPBX principal à une succursale distante.
3. **Sécurisation Périmétrique (Firewall Stormshield) :**
   * Création des règles NAT/PAT pour la signalisation (Port 5060).
   * Gestion complexe des flux dynamiques : ouverture et surveillance des plages de ports RTP pour le transport de la voix (gestion des connexions filles).

## 💡 Compétences acquises
* **Télécommunications d'Entreprise :** Maîtrise de l'architecture logique d'un IPBX et scénarisation des flux d'appels entrants.
* **Troubleshooting Réseau (NAT Traversal) :** Résolution des problèmes inhérents à la VoIP (ex: *One-Way Audio*, problèmes de détection DTMF) par l'analyse des paquets et l'ajustement du comportement du pare-feu.

---
🔗 *Ce projet fait partie de mon [Portfolio en ligne](LIEN_VERS_VOTRE_PORTFOLIO_EN_LIGNE).*

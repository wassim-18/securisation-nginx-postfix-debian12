# Debian 12 : durcir NGINX et Postfix

**Un laboratoire pour protéger deux services différents sans mélanger leurs contrôles :** NGINX sert le Web, Postfix traite la messagerie et Fail2Ban lit les journaux associés.

```mermaid
flowchart LR
    W["Trafic Web"] --> N["NGINX"]
    M["Trafic SMTP"] --> P["Postfix"]
    N --> J["Journaux de service"]
    P --> J
    J --> F["Fail2Ban"]
```

## Ce que montrent les fichiers

| Contrôle | Présence dans le dépôt | Point à confirmer au déploiement |
|---|---|---|
| NGINX | [Configuration principale](configs/nginx.conf) avec masquage de version et journaux | Configurer et valider HTTPS dans le site virtuel |
| Limitation de débit | [Déclaration d’une zone](configs/limit.conf) | La zone ne limite rien seule : la référencer dans le site ou l’emplacement à protéger |
| Relais SMTP | [Configuration Postfix](configs/postfix-main.cf) avec restrictions de destination | Vérifier le périmètre des réseaux autorisés et les destinations réellement acceptées |
| TLS et SASL | Chemins de certificat de laboratoire, TLS opportuniste (`may`) et option SASL | TLS n’est pas imposé par cet exemple; l’activation SASL ne remplace pas le paramétrage du mécanisme d’authentification |
| Fail2Ban | [Deux profils](configs/jail.local) pour NGINX et Postfix | Adapter les chemins de journaux et confirmer que les profils démarrent |

## Vérifications sur une machine de laboratoire

Adapter les exemples plutôt que d’écraser une configuration active. Sauvegarder les fichiers en place, vérifier les chemins et les commentaires des extraits, et confirmer que le certificat de test et les services attendus sont présents.

```bash
sudo nginx -t
sudo postfix check
sudo fail2ban-client status
```

Ensuite, contrôler que le site répond, que la session SMTP de test annonce les fonctions attendues et que les journaux de service sont lisibles. L’installation en production, l’émission d’un certificat public et l’intégration complète de l’authentification ne sont pas fournies par ces fichiers seuls.

**Périmètre :** exemples issus d’un laboratoire pédagogique, relus sans redéploiement.

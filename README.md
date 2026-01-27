📌 Projet : Sécurisation NGINX \& Postfix sous Debian 12

🔐 Description



Ce projet présente la mise en place et la sécurisation d’un serveur Web (NGINX) et Mail (Postfix) sous Debian 12, dans un contexte pédagogique orienté cybersécurité.



L’objectif est de déployer des services fiables, chiffrés et protégés contre les attaques courantes (DoS, brute-force, spam, open relay, etc.).



🎯 Objectifs



Installer et sécuriser un serveur web NGINX



Configurer HTTPS avec Certbot



Sécuriser un serveur de messagerie Postfix



Activer TLS et l’authentification SMTP



Configurer un pare-feu restrictif (UFW)



Mettre en place Fail2Ban



Vérifier la conformité et la sécurité des services



🛠️ Technologies utilisées



OS : Debian 12



Serveur Web : NGINX



Serveur Mail : Postfix



Sécurité :



TLS / SSL



UFW



Fail2Ban



SASL



Certificats : Certbot / OpenSSL



📂 Structure du projet

securisation-nginx-postfix/

│

├── docs/

│   └── laboratoire.pdf / docx

│

├── configs/

│   ├── nginx.conf

│   ├── postfix-main.cf

│   └── jail.local

│

└── README.md



🚀 Fonctionnalités mises en place

✅ NGINX



Masquage de version



HTTPS (Let’s Encrypt)



En-têtes de sécurité



Anti-DoS (rate limiting)



Pare-feu UFW



✅ Postfix



Désactivation Open Relay



Chiffrement TLS



Authentification SASL



Ports sécurisés



Protection Fail2Ban



🔍 Sécurité appliquée

Composant	Protection

Web	HTTPS + Headers + Rate limit

Mail	TLS + SASL + Anti-relay

Réseau	UFW restrictif

Intrusion	Fail2Ban

📊 Vérifications



Commandes utilisées :



systemctl status nginx

systemctl status postfix

fail2ban-client status

ufw status





Analyse des logs :



tail -f /var/log/nginx/access.log

tail -f /var/log/mail.log



📚 Documentation



Le rapport complet du laboratoire est disponible dans :



/docs/Laboratoire-Securisation\_Nginx\_et\_POSTFIX\_sous\_Debian\_12.docx



👨‍💻 Auteur



Wassim Ben Younes

Étudiant — Infrastructure informatique \& Cybersécurité

📍 Québec, Canada



GitHub : https://github.com/wassim-18


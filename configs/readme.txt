🚀 Comment l’utiliser sur ton serveur (si tu veux tester)

Quand tu veux le déployer :

1️⃣ Copier les fichiers
sudo cp nginx.conf /etc/nginx/
sudo cp limit.conf /etc/nginx/conf.d/
sudo cp postfix-main.cf /etc/postfix/main.cf
sudo cp jail.local /etc/fail2ban/

2️⃣ Vérifier NGINX
sudo nginx -t
sudo systemctl restart nginx

3️⃣ Redémarrer Postfix + Fail2Ban
sudo systemctl restart postfix
sudo systemctl restart fail2ban
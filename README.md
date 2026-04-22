# TEK-IT-IZY — Aide-mémoire

## URLs des 3 sites

| Site | URL | Accès |
|------|-----|-------|
| Site par défaut | http://raspb215.univ-lr.fr | Public |
| Site public | http://www.tek-it-izy.org | Public |
| Site Intranet | http://intranet.tek-it-izy.org:2025 | `intranet` / `T&k!t!zY` |

---

## Configurer /etc/hosts

### Sur Linux (VM View-Linux)
```bash
echo "10.192.51.215   raspb215.univ-lr.fr" | sudo tee -a /etc/hosts
echo "10.192.51.215   www.tek-it-izy.org" | sudo tee -a /etc/hosts
echo "10.192.51.215   intranet.tek-it-izy.org" | sudo tee -a /etc/hosts
```

### Sur Windows (Notepad en administrateur)
Fichier : `C:\Windows\System32\drivers\etc\hosts`

Ajouter à la fin :
```
10.192.51.215   raspb215.univ-lr.fr
10.192.51.215   www.tek-it-izy.org
10.192.51.215   intranet.tek-it-izy.org
```

---

## Authentification

| Accès | Login | Mot de passe |
|-------|-------|--------------|
| Intranet (site entier) | `intranet` | `T&k!t!zY` |
| Pages perso intranet (`/~login/`) | `<login_utilisateur>` | `<login_utilisateur>` |
| User de test (pages perso) | `toto` | `toto` |

---

## Logs

| Site | Accès | Erreurs |
|------|-------|---------|
| Site public | `/www/log/acces/access.log` | `/www/log/erreur/error.log` |
| Intranet | `/www/intranet/log/acces/access.log` | `/www/intranet/log/erreur/error.log` |

Consulter en temps réel :
```bash
sudo tail -f /www/intranet/log/acces/access.log
sudo tail -f /www/intranet/log/erreur/error.log
```

# README.md - Résumé : Boot & Services

## Démarrage de la machine
1. **BIOS/UEFI** → Test matériel (POST)  
2. Cherche le **bootloader** sur disque/clé USB  
3. Charge le **système d’exploitation**

> **À faire** : Accéder au BIOS (`F2`, `DEL`, etc.) → Vérifier l’ordre de boot.

---

## Processus en cours
Un **processus** = programme en exécution.

| OS      | Commande                     |
|---------|------------------------------|
| Linux   | `ps aux` ou `top` / `htop`   |
| Windows | Gestionnaire des tâches (`Ctrl + Maj + Échap`) |

---

## Services (démarrent automatiquement)
Ex : Apache, MySQL, SSH

### Linux
```bash
systemctl status apache2    # Voir l’état
systemctl start apache2     # Démarrer
systemctl enable apache2    # Au démarrage

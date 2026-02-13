# ALanWaker Guide de l'Utilisateur

Bienvenue sur ALanWaker ! Une application minimaliste Wake-on-LAN avec support des Raccourcis et du contrôle vocal Siri.

## 📱 Utilisation de Base

### Ajouter un Appareil

1. Ouvrez l'application ALanWaker
2. Appuyez sur le bouton "+" en bas à droite
3. Remplissez les informations de l'appareil :
   - **Nom de l'Appareil** : Donnez un nom mémorable à votre appareil (ex. "Mon PC")
   - **Adresse MAC** : L'adresse MAC de l'adaptateur réseau (format : AA:BB:CC:DD:EE:FF)
   - **Adresse IP** (optionnel) : L'adresse IP du réseau local de l'appareil
   - **Mode d'Envoi** :
     - Mode Broadcast (recommandé) : Envoie le paquet de réveil à tout le réseau local
     - Mode Direct : Envoie le paquet de réveil directement à l'IP spécifiée
4. Appuyez sur "Enregistrer"

### Réveiller un Appareil

Sur l'écran principal, appuyez sur une carte d'appareil pour envoyer le signal de réveil.

## 🎯 Utiliser les Raccourcis

### Configuration iOS

1. **Ajouter des Appareils dans ALanWaker**
   - Assurez-vous d'avoir ajouté les appareils que vous souhaitez réveiller

2. **Appui Long sur l'Icône de l'App**
   - Appuyez longuement sur l'icône ALanWaker sur votre écran d'accueil
   - Jusqu'à 4 appareils fréquemment utilisés apparaîtront comme actions rapides
   - Appuyez pour réveiller rapidement l'appareil correspondant

3. **Créer des Raccourcis Siri**
   
   Méthode 1 : Via l'App Raccourcis
   - Ouvrez l'app "Raccourcis" intégrée
   - Appuyez sur "+" en haut à droite pour créer un nouveau raccourci
   - Appuyez sur "Ajouter une Action"
   - Recherchez "ALanWaker" ou "Ouvrir l'App"
   - Sélectionnez "Ouvrir l'App" → Choisissez ALanWaker
   - Appuyez sur le nom du raccourci et renommez-le en "Réveiller Mon PC"
   - Appuyez sur "Terminé"

   Méthode 2 : Via les Suggestions Siri
   - Ouvrez "Réglages" → "Siri et Recherche"
   - Trouvez ALanWaker
   - Ajoutez depuis "Raccourcis Suggérés"

4. **Utiliser le Contrôle Vocal Siri**
   - Dites : "Dis Siri, réveille mon PC"
   - Ou : "Dis Siri, exécute réveiller mon PC"

### Configuration Android

1. **Appui Long sur l'Icône de l'App**
   - Appuyez longuement sur l'icône ALanWaker sur votre écran d'accueil
   - Jusqu'à 4 appareils fréquemment utilisés apparaîtront comme actions rapides
   - Appuyez pour réveiller rapidement l'appareil correspondant

2. **Ajouter des Raccourcis à l'Écran d'Accueil**
   - Appuyez longuement sur l'icône de l'app
   - Faites glisser l'action rapide vers votre écran d'accueil
   - Créez des icônes de réveil en un seul appui sur votre bureau

3. **Utiliser Google Assistant**
   - Dites : "OK Google, ouvre ALanWaker"
   - Puis appuyez sur l'appareil que vous souhaitez réveiller

## 💡 Astuces et Conseils

### Assurez-vous que l'Appareil Supporte Wake-on-LAN

Avant utilisation, assurez-vous que votre appareil cible a Wake-on-LAN activé :

**PC Windows :**
1. Ouvrez le "Gestionnaire de Périphériques"
2. Trouvez votre adaptateur réseau, clic droit et sélectionnez "Propriétés"
3. Allez dans l'onglet "Gestion de l'Alimentation"
4. Cochez "Autoriser cet appareil à sortir l'ordinateur du mode veille"
5. Allez dans l'onglet "Avancé"
6. Trouvez "Wake on Magic Packet" ou "Wake on LAN" et réglez sur "Activé"

**Paramètres BIOS :**
1. Redémarrez votre ordinateur et entrez dans le BIOS (généralement Del ou F2)
2. Trouvez les options de gestion de l'alimentation
3. Activez "Wake on LAN" ou "PME Event Wake Up"
4. Enregistrez et quittez

### Obtenir l'Adresse MAC

**Windows :**
```
Ouvrez l'Invite de Commandes et tapez : ipconfig /all
Cherchez "Adresse Physique"
```

**macOS :**
```
Ouvrez le Terminal et tapez : ifconfig
Cherchez l'adresse "ether"
```

**Linux :**
```
Ouvrez le Terminal et tapez : ip link show
ou : ifconfig
```

### Exigences Réseau

- Les appareils doivent être sur le même réseau local
- Le routeur doit supporter le transfert de paquets broadcast
- Pour le mode direct, vous devez connaître l'adresse IP de l'appareil
- Certains routeurs peuvent nécessiter une configuration de redirection de port (port UDP 9)

## ❓ FAQ

**Q : Pourquoi le réveil échoue-t-il ?**
- Vérifiez si l'appareil a Wake-on-LAN activé
- Confirmez que l'adresse MAC est correctement saisie
- Assurez-vous que l'appareil et le téléphone sont sur le même réseau local
- Essayez de changer le mode d'envoi (broadcast/direct)

**Q : Impossible de trouver ALanWaker dans Raccourcis ?**
- Assurez-vous d'avoir ouvert l'app au moins une fois
- Essayez de redémarrer votre téléphone
- Vérifiez si votre version iOS supporte les Raccourcis

**Q : Siri ne reconnaît pas le raccourci ?**
- Assurez-vous que le nom du raccourci est clair et facile à comprendre
- Essayez de réenregistrer la phrase Siri
- Vérifiez les paramètres de langue de Siri

**Q : Puis-je réveiller des appareils à distance ?**
- Cette app ne supporte que le réveil sur réseau local
- Le réveil à distance nécessite une redirection de port du routeur et un support DNS dynamique

## 📞 Support et Retours

Si vous rencontrez des problèmes ou avez des suggestions, veuillez soumettre un Issue sur GitHub.

---

Profitez-en ! 🚀

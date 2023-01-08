# Frontend


# Backend

Au niveau du backend, plusieurs choix étaient disponible :

Parmis le larges choix, ces derniers ressortaient du lots, proposant chacun des avantages.

### 1) Serverless : 

Qu'est ce que le serverless?

L'informatique [sans serveur](https://www.cloudflare.com/fr-fr/learning/serverless/what-is-serverless/) est une méthode qui fournit des services backend facturés sur la base de leur utilisation. Les serveurs sont toujours utilisés, mais une entreprise qui obtient des services backend d'un fournisseur sans serveur est facturée en fonction de l'utilisation, et non d'une quantité fixe de bande passante ou du nombre de serveurs.

---

**Avantages du serverless** :

1) Auto-scaling : 
Application autant fonctionnelle pour n'importe quel nombre d'utilisateur. 

Très utile si l'application deviens rapidement fort utilisée, car aucun travail à fournir pour l'adapter.


2) Pas d'`over / under provisioning` :  

Pas de serveur sous/sur utilisé. Le serverless d'adapte à la demande de ressource nécessaire

3) Intégration continune via Git : 

Permet de gérer le développement continu

4) Toute les contraintes sont prises en charge par le fournisseur cloud

---

**Inconvéniants du serverless** :

1) Prédication des coûts : 

Prix concret "inconnu" avant la facture. Vu que mon projet pars de 0, je n'ai aucune idée du prix moyen du serverless

2) Attaque DDOS dangereuses : 

Vu que je paye le prix des microtraitements, une grosse attaque DDOS me coutera cher en traitement

3) La sécuritée : 

Cette dernière ne dépend pas de nous. Nous devons donc faire attention à ne pas négliger ces aspects sécurité. Nous devons avoir des garanties sur la sécurité des données et sur la gestion des serveurs


**CONCLUSION** : le serverless permet de ne payer que pour ce que l'on utilise réellement, sans avoir à se soucier de la gestion et des maintenances des serveurs

### 2) NodeJS : 




# Base de données